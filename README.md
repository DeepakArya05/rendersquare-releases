# RenderSquare downloads

Installers for RenderSquare, which runs Unreal Engine Movie Render Queue jobs on a Windows PC
without opening the editor and lets you control them from an Android phone.

Get the latest version from [Releases](https://github.com/DeepakArya05/rendersquare-releases/releases/latest).

| File | For |
|---|---|
| `RenderSquare-Setup-<version>.exe` | Windows 10 or 11, 64-bit, with Unreal Engine 5.7 or 5.8 installed |
| `RenderSquare-<version>.apk` | Android 8.0 or newer |

Each release lists the SHA-256 of both files. The Windows installer is not code-signed yet, so
SmartScreen may warn you. Compare the hash before running it:

```powershell
Get-FileHash .\RenderSquare-Setup-0.1.0.exe
```

Phone control needs a relay invitation for now. Rendering on the PC works without it.

This repository holds downloads only, not the source code. Unreal Engine is a trademark of Epic
Games. RenderSquare is not affiliated with Epic Games.
