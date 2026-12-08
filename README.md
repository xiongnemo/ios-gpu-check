English | [中文](README.zh.md)

# GPU Check

> Merged into [System Check](https://github.com/xiongnemo/ios-system-check) (its GPU tab), where it is updated now.
> This repository is no longer updated; its release stays for those who use it.

A small app that tests, one at a time, every graphics capability an iOS game may need: each test is PASS / FAIL /
SKIP, or CRASHED / HUNG for one that took the app down, with a line of detail. It runs all 83 in order when it opens;
"Run again" starts over. Written for [hakios-alioth](https://github.com/xiongnemo/hakios-alioth) -- iOS 16.5 on the
Redmi K40 / POCO F3 / Xiaomi Mi 11X -- whose OpenGL ES is Mesa's freedreno (Adreno 650) behind the port's own
EAGLContext. It has been tried on that port only.

- OpenGL ES 1, 2 and 3 contexts: vendor, renderer, version, limits, compressed formats, extensions, a second context
  in the same sharegroup
- Off-screen drawing: clears, triangles, depth, stencil, blending, read back with glReadPixels
- Texture formats, compressed ones too (PVRTC, ETC1, ETC2/EAC, ASTC, S3TC), built in the program, drawn and read back;
  a format without its extension is SKIP but still uploaded once, as games do
- GL features: render to texture, VAOs, buffer mapping, instancing, MRT, occlusion queries, fences, depth textures,
  framebuffer fetch, derivatives, discard / invalidate
- Presenting through CAEAGLLayer (ES 1/2/3, 30 frames each, 4x MSAA, discards), GLKit, CADisplayLink at 60 and 120 Hz
- Core Image, Metal, SceneKit and SpriteKit last: on a system without Metal they are the likeliest to crash the app

Each test writes "running" to `Documents/gpucheck.log` before it starts. At the next launch, a test left running is
marked CRASHED (a signal was logged) or HUNG, and skipped from then on; a watchdog marks a test HUNG after 8 seconds.
Results also go to `/dev/console` (lines starting `gpucheck: `) and NSLog.

Bundle ID `com.anzupop.ios.gpucheck`, version 1.0; iOS 15.0 or later, iPhone, portrait. Objective-C and the system's
frameworks, one `main.m`.

## Install

Download `GPUCheck-1.0.ipa` from [Releases](https://github.com/xiongnemo/ios-gpu-check/releases). It is not signed
by Apple. The kit's `assemble` already puts it into the package's `apps` folder, which is installed on the port at
every boot; on the phone the **IPA Installer** app installs an IPA from its download link too. For a new install,
[System Check](https://github.com/xiongnemo/ios-system-check) has this and more. It has not been tried on an iPhone or
iPad.

## Build

```sh
./build.sh                                                   # macOS with Xcode (what GitHub Actions runs)
CC=xnu-clang SDK=$THEOS/sdks/iPhoneOS16.5.sdk ./build.sh     # a clang that targets iOS and links with ld64, an iPhoneOS SDK
```

The IPA is `build/GPUCheck.ipa`. OpenGLES is linked (the port gives an app its own OpenGL ES only if the program links
it); Metal, SpriteKit and SceneKit are weak. With `ldid` on the PATH it is signed ad hoc with the empty
`Entitlements.plist`. GitHub Actions builds it on macOS on every push (the run's artifact), with ProcursusTeam's ldid
from Homebrew (`ldid-procursus`); a tag `v<version>` publishes it on Releases.

## Licence

MIT (`LICENSE`).
