# Android porting assessment

**Status: investigation in progress. No Android build has been produced yet.**

## Confirmed from the supplied PC archive

The archive inspection workflow downloaded the user's Google Drive archive, inspected its ZIP central directory, and deleted the original archive before uploading the report artifact.

- Archive size: 980,047,895 bytes
- SHA-256: `ba30305ba0bca458603cef196ad7f7e568858d0e149c9cb931e06a7e2d124f52`
- ZIP entries: 487
- Cooked Unreal packages: 238 `.upk`
- Unreal configuration files: 15 `.ini`
- Windows executables: 2
- Windows DLLs: 6
- PC shader cache: `SwordGame/CookedPCConsole/GlobalShaderCache-PC-D3D-SM3.bin`

The inventory contains `Binaries/Win64/IB1.exe`, `SwordGame/CookedPCConsole/`, and no obvious engine/game source tree or project solution. No `.cpp`, `.h`, `.sln`, or `.uproject` source/project files appear in the inventory.

This is therefore a cooked Windows PC distribution, not an Android-ready project. The PC executable cannot be treated as an Android executable, and the PC shader cache is not evidence of an Android-compatible renderer.

## Next inspection pass

The updated GitHub Actions workflow now performs a deeper, static-only inspection. It is designed to publish:

- A complete CSV inventory with paths, sizes, and extensions.
- Copies of the small `.ini` configuration files.
- The first 32 bytes and version fields of each `.upk` package header.
- PE architecture and executable metadata for the EXE/DLL files.
- A summary report.

It does **not** publish the game packages or executable binaries, and it does not run the game. Run the updated workflow again to produce the `infinity-blade-deep-inspection` artifact.

## Engineering implications

A native Android port needs an Android-compatible engine/runtime, not just an APK wrapper around the Win64 executable. The work separates into four technical areas:

1. **Engine/runtime:** obtain a legally usable UE3 engine/game source tree or another runtime capable of loading this game's content, then make it build for Android ARM64.
2. **Content:** establish the actual UE3 package version and whether the PC-cooked packages can be consumed or must be converted/re-cooked. Android GPUs need a supported texture/compression path and compatible shaders.
3. **Platform layer:** implement Android lifecycle, EGL/Vulkan or GLES rendering integration, audio, storage, input, and touch controls.
4. **On-device build pipeline:** because the requirement is no PC and no cloud build, the eventual app must run the required compiler/build tools and content conversion locally on the Android device. A workflow that builds the game on GitHub Actions would violate that requirement.

## External reference research

A public third-party repository, [CHEYSOFF/ib1-android](https://github.com/CHEYSOFF/ib1-android), documents an Android porting effort for an iOS UE3 build. Its README claims an ARMv7 build boots, while its ARM64 build compiles but is not yet runnable because its content pipeline depends on a Win64 cooker. Its documented scripts also depend on a Windows host toolchain. These are the repository author's claims, not independently verified results, and the repository does not declare a license. It is useful as a list of engineering problems to investigate, but its code is not being copied into this project.

Epic's own historical announcement confirms that the original Infinity Blade used Unreal Engine 3. That confirms the engine family, but not the exact package/build version of this PC archive.

## Current decision gate

Do not start writing a pretend launcher or packaging an APK until the deep inspection answers:

- What exact UE3 package version/licensee version do the `.upk` files use?
- Is `IB1.exe` PE32 or PE32+ and what machine architecture does it target?
- Which UE3 renderer and platform settings are enabled in the shipped configs?
- Can the PC-cooked content be converted for an ARM64 Android runtime without the original Windows cooker?

Once those facts are available, choose between a source-based native port and a clean-room compatibility/runtime approach. The app's on-device build requirement remains mandatory.
