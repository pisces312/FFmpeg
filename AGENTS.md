# AGENTS.md — FFmpeg fork（pisces312/FFmpeg）

> 本文件记录本 fork 的**本地修改、环境基线与构建信息**，供后续升级 FFmpeg 版本时复核。
> 创建日期：2026-12-11　当前分支：`pisces/8.1.3`（基于官方 tag `n8.1.3`）

---

## 1. 仓库定位

| 项 | 内容 |
|---|---|
| 本仓库 | `git@github.com:pisces312/FFmpeg.git`（fork） |
| upstream | `git@github.com:FFmpeg/FFmpeg.git`（官方） |
| 维护分支 | `pisces/8.1.3` = 官方 tag `n8.1.3`（annotated tag `23151b1` → commit `1041abd`）+ 本地补丁 |
| 用途 | 为 `pisces312/ffmpeg-kit`（JNI AAR）与 StreamClip 提供**带本地补丁的 FFmpeg 源码树**，作为补丁的唯一权威记录 |
| 消费方 | `D:\3rd-party-projects\ffmpeg-kit`（`build-ffmpeg-ndk-27d.sh` 通过 `FFMPEG_SRC` 读取源码树） |

**下游链路**：

```
本仓库（FFmpeg 源码 + binder 补丁）
  → ffmpeg-kit  build-ffmpeg-ndk-27d.sh   产出 libav*.so + 内部头
  → ffmpeg-kit  build-jni-ndk-r27d.sh     JNI 移植层 → libffmpegkit.so
  → ffmpeg-kit  build-aar-ndk-r27d.sh     ffmpeg-kit-8.1.3.aar
  → StreamClip  libs/ffmpeg-kit-8.1.3.aar
```

---

## 2. 本地修改清单（相对官方 n8.1.3）

**全仓库只有 1 处源码修改。** 核验方式（已实测，2026-12-11）：

```bash
git --work-tree=/path/to/ffmpeg-8.1.3 diff --name-status   # 与官方 tag 比对
# 结果：仅 compat/android/binder.c 为 M，其余 .gitignore/.gitattributes 的 D
#       是 tarball 不含 git 文件所致，非改动
```

| 文件 | 改动 | 原因 |
|---|---|---|
| `compat/android/binder.c` | **移除 `ABinderProcess_setThreadPoolMaxThreadCount(1)` 调用**，只保留幂等的 `ABinderProcess_startThreadPool()`；`#define THREAD_POOL_SIZE 1` 一并删除 | 上游这段代码面向 ffmpeg 独立可执行文件（进程内 binder 池尚未启动）。`libffmpegkit.so` 嵌入 App 后运行在 ART 进程里，binder 池已由框架启动且上限更高，传 `1` 构成"缩容" → `LOG_ALWAYS_FATAL_IF(mThreadPoolStarted && maxThreads < mMaxThreads, "Binder threadpool cannot be shrunk after starting")` → **每次执行必 SIGABRT**（Android 15+ 实测必崩，崩在 `ffmpeg_execute` 开头）。`startThreadPool()` 幂等，保留它即可保证池存在且不改上限。 |

### 补丁校验命令（升级后必跑）

```bash
# 1. 不得残留实际调用（只允许出现在注释里）
grep -n "setThreadPoolMaxThreadCount" compat/android/binder.c
grep -c "dlsym.*setThreadPoolMaxThreadCount" compat/android/binder.c      # 期望 0
# 2. 幂等的 startThreadPool 必须保留
grep -c "ABinderProcess_startThreadPool" compat/android/binder.c           # 期望 ≥ 1（当前 3）
```

### 与 ffmpeg-kit JNI 副本的关系

ffmpeg-kit 侧有一份镜像副本
`android/ffmpeg-kit-android-lib/src/main/cpp/compat/android/binder.c`，
**与本仓库版本只差一行**：

```c
#include <android/api-level.h>   /* JNI 层 -Werror 需要：上游靠隐式声明使用
                                    android_get_device_api_level() */
```

原因：FFmpeg 源码树构建不带 `-Werror`，而 JNI 层用 `-Wall -Werror` 编译，隐式声明会直接失败。
校验：`diff $FFMPEG_SRC/compat/android/binder.c <ffmpeg-kit>/.../cpp/compat/android/binder.c`
应只有上述一行差异。

---

## 3. 环境基线

| 项 | 值 | 说明 |
|---|---|---|
| 宿主 | Windows 11 + **WSL2 Ubuntu** | 必须 WSL：`configure`/`make`/`pkg-config` 是 Unix 工具链，Windows 原生 NDK 的 clang 是 `.exe` |
| NDK | `/home/pisces312/android-ndk-r27d`（27.3.13750724，Linux 版） | 两条构建轨道统一使用 |
| 工具链 | `$NDK/toolchains/llvm/prebuilt/linux-x86_64` | |
| 编译目标 | `aarch64-linux-android24`（API 24 / Android 7.0） | |
| ABI | **仅 `arm64-v8a`** | 32 位 ARM 与 x86 全部禁用 |
| FFmpeg 版本 | n8.1.3（`LIBAVUTIL 60.26.103`） | 注意：git 树不跟踪 `VERSION`（tarball 专有），版本以 tag 与 `libavutil/version.h` 为准 |
| JDK | Windows JBR 21（宿主 `JAVA_HOME=D:\dev\jdk-25`）→ **Gradle 必须用 JDK 17** | `android/gradle.properties` 已固定 `org.gradle.java.home=D:/dev/jdk-17.0.2` |
| Gradle | 8.10.2 | |
| 打包 | Android SDK 在 Windows 侧，Gradle 打包走 `cmd.exe /c gradlew.bat` | build-tools 是 Windows 二进制 |

### 外部库（源码在 `ffmpeg-kit/src/`，约 320 MB，不入库）

| 库 | 版本 | 关键参数 |
|---|---|---|
| x264 | stable @ `eaa68fa`（2023-01-28），`X264_BUILD 164`（来源 `arthenica/x264` fork） | `--enable-pic --enable-static --disable-cli`，`--cross-prefix=$TOOLCHAIN/bin/llvm-`（**不是** `aarch64-linux-android-`） |
| x265 | master @ `b81f650`（2026-06-23），`X265_BUILD 216` = **4.2** | `HIGH_BIT_DEPTH=1`、`ENABLE_ASSEMBLY=0`、`ENABLE_SHARED=0`、`STATIC_LINK_CRT=1`、`ENABLE_PIC=1` |
| lame | **4.0** | `--disable-shared --enable-static --disable-frontend` **`--disable-decoder`** |

> x265 的 `make install` 不产出 pkg-config，`x265.pc` 由构建脚本手写（`Version: 4.2`）。
> lame 4.0 生成的是 `lame.pc`，**不是** `mp3lame.pc`；跳过判据只看 `libmp3lame.a`。
> fdk-aac 3.0.0 **未引入**（评估后暂缓）；libopus **未编入**（StreamClip 侧改用 FFmpeg 内置 `opus -strict -2` + 强制 48 kHz）。

---

## 4. 构建流程

### 轨道 A：ffmpeg-kit AAR（主力）

| 步 | 脚本（ffmpeg-kit 仓库根） | 输出 | 耗时 |
|---|---|---|---|
| 1 | `build-ffmpeg-ndk-27d.sh` | `prebuilt/android-arm64/ffmpeg/{lib,include}` | 30–50 min |
| 2 | `build-jni-ndk-r27d.sh` | `libffmpegkit.so`、`libffmpegkit_abidetect.so` | 2–3 min |
| 3 | `build-aar-ndk-r27d.sh` | `ffmpeg-kit-release.aar`（strip 后重打包） | 3–5 min |

脚本约定：外部库与 FFmpeg 都有"存在即跳过"短路，`FORCE_FFMPEG=1` 强制重编 FFmpeg；步 2/3 的 `--debug` 保留符号表、跳过 strip。

**源码树由 `FFMPEG_SRC` 指定**：

```bash
export FFMPEG_SRC=/mnt/d/3rd-party-projects/FFmpeg      # 本仓库
cd /mnt/d/3rd-party-projects/ffmpeg-kit
FORCE_FFMPEG=1 ./build-ffmpeg-ndk-27d.sh
```

> ⚠️ 历史构建目录 `D:\3rd-party-projects\ffmpeg-8.1.3` 是**官方 tarball 解压目录（非 git）**，
> 其 `compat/android/binder.c` 已打过同一补丁。切换源码树前必须 `make distclean`
> （两棵树不能共用 `config.h` / `.o`）。`ffmpeg-kit/src/ffmpeg` 是指向 `../../ffmpeg-8.1.3` 的软链，
> 切换时需一并重建。

### FFmpeg configure 参数（发布版实际参数）

```bash
./configure \
  --prefix=$PREFIX --target-os=android --arch=aarch64 --cpu=armv8-a \
  --cc=$TOOLCHAIN/bin/aarch64-linux-android24-clang \
  --cxx=$TOOLCHAIN/bin/aarch64-linux-android24-clang++ \
  --ar=$TOOLCHAIN/bin/llvm-ar --ranlib=$TOOLCHAIN/bin/llvm-ranlib \
  --strip=$TOOLCHAIN/bin/llvm-strip \
  --enable-cross-compile --sysroot=$TOOLCHAIN/sysroot \
  --enable-gpl --enable-nonfree \
  --enable-libx264 --enable-libx265 --enable-libmp3lame \
  --enable-mediacodec --enable-jni \
  --enable-encoder=h264_mediacodec --enable-encoder=hevc_mediacodec \
  --enable-decoder=h264_mediacodec --enable-decoder=hevc_mediacodec \
  --enable-shared --disable-static --disable-doc --disable-programs \
  --extra-cflags="-march=armv8-a -std=c99 -Wno-unused-function -fstrict-aliasing \
      -DANDROID_NDK -fPIC -DANDROID -D__ANDROID__ -D__ANDROID_MIN_SDK_VERSION__=24 \
      -Os -ffunction-sections -fdata-sections -I$PREFIX/include" \
  --extra-ldflags="-L$PREFIX/lib -Wl,--gc-sections -Wl,-z,noexecstack -Wl,-z,relro \
      -Wl,-z,now -Wl,--hash-style=both" \
  --extra-libs="-lm -lc++"
```

关键项说明：

| 参数 | 为什么必须有 |
|---|---|
| `--sysroot=$TOOLCHAIN/sysroot` | 缺它会拿到错误系统头 |
| `--enable-gpl --enable-nonfree` | x264/x265 为 GPL；**决定 AAR 只能以 GPL 分发** |
| `--enable-jni` | MediaCodec 硬编解码必要条件（运行时经 `JavaVM` 拿 `AMediaCodec`） |
| `--enable-shared --disable-static` | AAR 内是多个独立 `.so`，JNI 层动态链接 |
| `--disable-programs` | 不产 `ffmpeg`/`ffprobe` 可执行，CLI 由 `fftools_*.c` 在 JNI 内以函数形式复用 |
| `-Os` + `--gc-sections` | 体积优先 + 死代码裁剪 |
| `--extra-libs="-lm -lc++"` | x265 是 C++ 库，缺 `-lc++` 时 configure 链接测试报 `undefined symbol: __cxa_guard_acquire` |

> **没有 `--disable-everything`**：除显式开启的外部库与 mediacodec 外，FFmpeg 默认编解码器/滤镜/协议全部编入。
> 这就是 `libavcodec.so` 约 16 MB、AAR 约 12.6 MB 的来源。

### 轨道 B：CLI 静态二进制（备用/对比）

```bash
cd /mnt/d/3rd-party-projects/ffmpeg-kit
./build-cli-binary-ndk-r27d.sh minimal   # 8.8 MB，按清单裁剪
./build-cli-binary-ndk-r27d.sh full      # 15.2 MB，全量组件
```

产出在 `out/cli/{minimal,full}/bin/`，不写 `prebuilt/`。该脚本开头 `make distclean`，**会清掉轨道 A 的 `config.h`**：推荐先 AAR 后 CLI；之后重建 AAR 需重跑 `build-ffmpeg-ndk-27d.sh`。

### 内部头回填（必做，否则 JNI 编不过）

`make install` 只装公开头。JNI 与 `fftools_*` 需要约 20 个内部头（`config.h`、`libavutil/thread.h`、`libavformat/network.h` 等）：

```bash
./build_scripts/backfill_ffmpeg_headers.sh            # 默认用 $FFMPEG_SRC
./build_scripts/backfill_ffmpeg_headers.sh /path/src  # 或显式指定
```

脚本带**同源断言**：`config.h` 必须含 `mediacodec`、不得含 `disable-everything`、与构建树 `cmp` 一致、`ffversion.h` 与源码版本一致。
（8.1.3 实测：上游已无 `libavutil/x86/emms.h`，实际回填 19 个，脚本自动跳过并告警。）

### 当前产物（2026-10-31 构建）

| 项 | 值 |
|---|---|
| AAR | `ffmpeg-kit-8.1.3.aar`，`12,605,249 B`（10 个 `.so`） |
| 版本号 | `versionName "8.1.3"` / `versionCode 240813` / `FFMPEG_KIT_VERSION "8.1.3"` |
| versionCode 规律 | `24` + major 两位 + minor 一位 + patch 一位（`8.1.3 → 240813`） |
| 真机验证 | 4K HDR `hevc_mediacodec` 硬编 1740 帧、ffprobe 元信息 JSON；binder 崩溃已修 |

---

## 5. 硬性约束（踩过的坑）

1. **binder 补丁是硬门槛**：只要 `setThreadPoolMaxThreadCount` 残留（源码或产物中），装到手机上压缩任何视频都会闪退，且崩在 `ffmpeg_execute` 里，看起来像"FFmpeg 本身的问题"。
   产物侧校验：`strings libffmpegkit.so | grep -c ABinderProcess_setThreadPoolMaxThreadCount` 期望 `0`。
2. **`compat_objs` 不进 `libav*.so`**：FFmpeg 的 `compat/android/binder.c` 只进可执行文件（我们 `--disable-programs`），因此必须在 JNI 层单独编译，`android/jni/Android.mk` 的 `MY_SRC_FILES` 必须包含 `compat/android/binder.c`。该目录**不受 `port_fftools.py` 管辖**，上游结构变化时手工同步。
3. **`config.h` 必须与 `.so` 同源**：历史上 `prebuilt/.../include/config.h` 内嵌的是精简版 configure（含 `--disable-everything`），导致 `CONFIG_MEDIACODEC` 恒为 0、`fftools_ffmpeg.c` 里的 binder 初始化从未被编译进来。修正 config.h 后 JNI 链接会立刻报 `android_binder_threadpool_init_if_required` 未定义，**属预期现象**。
4. **`make install` 不装内部头**：必须跑 `backfill_ffmpeg_headers.sh`（已踩两次）。
5. **`.pc` 的 `prefix=` 必须与真实路径一致**：残留废弃路径（如 `/mnt/d/nili/...`）会让 `pkg-config` 给出空 `-I/-L`，表现为 `x264 not found`。
6. **x265 必须 `ENABLE_ASSEMBLY=0`**：NDK 交叉编译汇编报 `unknown target CPU 'armv8-a'`。
7. **lame 4.0 必须 `--disable-decoder`**：4.0 把 mpg123 从可选改为强制依赖，缺则 `configure: error: no, libmpg123 not found`。
8. **x264 的 `--cross-prefix` 是 `$TOOLCHAIN/bin/llvm-`**。
9. **`APP_PLATFORM` 必须与 FFmpeg API 一致（`android-24`）**：原为 `android-21` 时 `binder.c` 的 `#if __ANDROID_API__ >= 24` 分支失效 → `-Werror,-Wunused-function`。同文件里误设的 `-DFFMPEG_KIT_LTS` 已删（它让 `AbiDetect.isNativeLTSBuild()` 错报 true）。
10. **Gradle 必须 JDK 17**：宿主 `JAVA_HOME` 是 JDK 25，Gradle 8.10.2 的 Groovy 解析不了 Java 25 字节码（`Unsupported class file major version 69`）。
11. **不升级到 FFmpeg 9.x**（当前决策）：9.0 对本项目零功能收益，且 movenc 时间基变更会改变裁剪/合并的时长与时间戳表现。
12. **x264 master 与 stable 是分叉关系**（非快进），切 master 需重新验证 arm64 NEON 汇编路径（`common/aarch64/` + `common/arm/` 47 文件、+7241/−2150 行）。

---

## 6. 升级 FFmpeg 版本时的必查清单

> 上游 `compat/android/binder.c` **每次升级都会被新文件覆盖，注释和删除都会丢**。

| # | 项 | 命令 | 期望 |
|---|---|---|---|
| 1 | binder 补丁已重打 | `grep -c "dlsym.*setThreadPoolMaxThreadCount" compat/android/binder.c` | `0` |
| 2 | `startThreadPool` 保留 | `grep -c ABinderProcess_startThreadPool compat/android/binder.c` | `≥ 1` |
| 3 | 产物中无残留 | `strings libffmpegkit.so \| grep -c ABinderProcess_setThreadPoolMaxThreadCount` | `0` |
| 4 | 与 JNI 副本只差一行 | `diff` 两份 `binder.c` | 唯一差异为 `#include <android/api-level.h>` |
| 5 | `MY_SRC_FILES` 含 compat | `grep -c compat/android/binder.c android/jni/Android.mk` | `1` |
| 6 | fftools 三方合并 | `python3 build_scripts/port_fftools.py --new <新>/fftools --base <旧>/fftools` | 0 冲突（n8.1→n8.1.3 实测：43 文件、14 需处理、0 冲突） |
| 7 | `ffmpeg_cleanup()` 计数器复位 | `grep -c "nb_.* = 0" .../fftools_ffmpeg.c` | `≥ 5`（同进程连续执行不崩的关键） |
| 8 | 输出通道仍是 `av_log` | `grep -cE "[^a-z]printf\(" .../fftools_opt_common.c` | `0` |
| 9 | `APP_PLATFORM` = 24 | `cat android/jni/Application.mk` | `android-24` |
| 10 | 版本号三处一致 | `ffmpegkit.h` / `build.gradle` 的 `versionName`、`versionCode` | 与目标版本一致 |
| 11 | AAR 内 `.so` 与源码同代 | `./check-aar-ffmpeg-version.sh <aar>` | 版本 + `LIBAVUTIL_60` |

---

## 7. 目录与 Git 约定

| 路径 | 内容 |
|---|---|
| `D:\3rd-party-projects\FFmpeg` | **本仓库**（git，补丁权威记录） |
| `D:\3rd-party-projects\ffmpeg-8.1.3` | 历史构建目录：官方 tarball 解压，**非 git**，已打同一 binder 补丁 |
| `D:\3rd-party-projects\ffmpeg-kit` | fork `pisces312/ffmpeg-kit`：构建脚本、JNI 移植层、外部库源码、AAR 打包 |
| `ffmpeg-kit/src/ffmpeg` | 指向 `../../ffmpeg-8.1.3` 的相对软链，**不是可编辑副本** |
| `ffmpeg-kit/src/{x264,x265,lame}` | 外部库源码，约 320 MB，不入库（`git status` 出现 `?? src/*` 属正常） |

Git 约定：

- 克隆**一律 SSH**（`git@github.com:...`），不用 HTTPS。
- 本仓库体积大，使用浅克隆：`git clone --depth 1 git@github.com:pisces312/FFmpeg.git`；
  跟进用 `git fetch --depth 1`，需要完整历史时 `git fetch --unshallow`。
- remotes：`origin` = 自己的 fork，`upstream` = `FFmpeg/FFmpeg`。
- **禁止向 `upstream` 推送**；push 前先确认分支与内容。
- 大文件（`.a` / `.so` / `src/`）不进库。
- 升级时基于官方 tag 建分支（`git fetch upstream --depth 1 tag nX.Y.Z` → `git checkout -b pisces/X.Y.Z nX.Y.Z`），
  再重打 binder 补丁，不要在旧分支上直接 merge 上游。
