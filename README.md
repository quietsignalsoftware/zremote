# ZRemote

A remote control for Zoom field recorders. Start, stop and monitor up to four recorders at once over a BTA-1 adapter, from Android or Windows.

**Download it from [quietsignalsoftware.com/apps/zremote](https://quietsignalsoftware.com/apps/zremote)**, or
from [Releases](https://github.com/quietsignalsoftware/zremote/releases) here.

## What this repository is

Release binaries only. The source is not published here. This repo exists so the download files
have a permanent address that does not change when the website does.

## Checking what you downloaded

Every release file is listed with its SHA-256 checksum, so you can confirm the file you got is the
file that was published.

| File | SHA-256 |
|---|---|
| `ZRemote-0.2-android.apk` | `d56f702f90b25fb3cd578016b14ce55ae82dbd9e143cfcec756abb39eb3c410d` |
| `ZRemote-0.2-windows.exe` | `bc596fca9b5e159f45f04a374b5c8e6ac2c51e934b1a197f572f52f8dabb6021` |

On Windows:

```powershell
Get-FileHash .\ZRemote-0.2-android.apk -Algorithm SHA256
```

On macOS or Linux:

```sh
shasum -a 256 ZRemote-0.2-android.apk
```

## Installing on Android

Android warns that it does not install apps from this source. That is normal for any app that did
not come from the Play Store, and it is not a judgement about this one. Tap Settings, turn on
"Allow from this source", go back, and tap Install.

## Reporting a problem

Open an issue here, or use the form at
[quietsignalsoftware.com/support](https://quietsignalsoftware.com/support). Support is best-effort.

---

Published by Quiet Signal Software. Provided as is, with no warranty of any kind.