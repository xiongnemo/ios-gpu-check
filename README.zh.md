[English](README.md) | 中文

# GPU Check

> 已并入 [System Check](https://github.com/xiongnemo/ios-system-check)（它的 GPU 页），以后在那边更新。
> 这个仓库不再更新；发布版留着，给还在用的人。

一个把 iOS 游戏可能用到的图形能力逐项测一遍的小应用：每一项单独测，各自给出 PASS / FAIL / SKIP，把应用带崩或卡住的那一项
记 CRASHED / HUNG，每项一行说明。打开就按顺序把 83 项全部跑完；“Run again” 从头再跑。为
[hakios-alioth](https://github.com/xiongnemo/hakios-alioth)（Redmi K40 / POCO F3 / 小米 Mi 11X 上的 iOS 16.5）写的：那里的
OpenGL ES 是 Mesa 的 freedreno（Adreno 650），外面套着移植自己的 EAGLContext。目前只在这个移植上试过。

- OpenGL ES 1、2、3 的上下文：厂商、渲染器、版本、各项上限、压缩格式、扩展，同一个 sharegroup 的第二个上下文
- 离屏绘制：清屏、三角形、深度、模板、混合，用 glReadPixels 读回
- 纹理格式，包括压缩格式（PVRTC、ETC1、ETC2/EAC、ASTC、S3TC），数据在程序里拼出来，画出来再读回；没有对应扩展的格式记
  SKIP，但照样上传一次，因为游戏就是这么做的
- GL 功能：渲染到纹理、VAO、映射缓冲区、实例化绘制、MRT、遮挡查询、fence、深度纹理、framebuffer fetch、导数、discard / invalidate
- 上屏：CAEAGLLayer（ES 1/2/3 各 30 帧、4x MSAA、丢弃附件）、GLKit、CADisplayLink 60 和 120 Hz
- Core Image、Metal、SceneKit、SpriteKit 排在最后：在没有 Metal 的系统上它们最可能把应用带崩

每一项开始前先往 `Documents/gpucheck.log` 写一行 “running”。下次打开时，上次停在 “running” 的那一项记 CRASHED（记下了信号）
或 HUNG，以后都跳过；看门狗在一项跑了 8 秒还没结束时记 HUNG。结果同时写到 `/dev/console`（以 `gpucheck: ` 开头）和 NSLog。

包名 `com.anzupop.ios.gpucheck`，版本 1.0；最低 iOS 15.0，iPhone，竖屏。Objective-C 和系统框架，一个 `main.m`。

## 安装

从 [Releases](https://github.com/xiongnemo/ios-gpu-check/releases) 下载 `GPUCheck-1.0.ipa`。它没有苹果签名。kit 的 `assemble`
组装时已经把它放进包里的 `apps` 文件夹，移植每次启动都会装上；在手机上也可以用「IPA 安装」（IPA Installer）App 填下载地址安装。
新装的话，[System Check](https://github.com/xiongnemo/ios-system-check) 里有这些，还有更多。没有在 iPhone 或 iPad 上试过。

## 编译

```sh
./build.sh                                                   # macOS，用 Xcode（GitHub Actions 就是这么编的）
CC=xnu-clang SDK=$THEOS/sdks/iPhoneOS16.5.sdk ./build.sh     # 一个面向 iOS、用 ld64 链接的 clang，加一份 iPhoneOS SDK
```

产物是 `build/GPUCheck.ipa`。链接 OpenGLES（移植只给链接了它的程序提供应用自己的 OpenGL ES）；Metal、SpriteKit、SceneKit
是弱链接。PATH 上有 `ldid` 时用空的 `Entitlements.plist` 做 ad hoc 签名。每次推送 GitHub Actions 都在 macOS 上编一次
（作为那次运行的产物保存），用的是 Homebrew 装的 ProcursusTeam 的 ldid（`ldid-procursus`）；打 `v<版本>` 标签时发布到 Releases。

## 许可

MIT（`LICENSE`）。
