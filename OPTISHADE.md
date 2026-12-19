# Installing FS24 Native Tonemapper from OptiShade

Notes for the developer of OptiShade. The license ([LICENSE.md](LICENSE.md), "Additional permission:
installation through OptiShade") allows OptiShade to download the official release from this
repository's releases and to install, update and remove it on a user's computer at the user's
request. In short:

- Install the files exactly as released. Do not change them and do not add files of your own to the
  add-on.
- Always download from this repository's releases. Do not host copies elsewhere or include the add-on
  in OptiShade's own downloads. Keeping the downloaded ZIP on the user's computer to install it there
  is fine.
- Free of charge for the user, not tied to a payment, donation or subscription.
- Before installing, name it "FS24 Native Tonemapper by Sandro Vitalini" and show a link to
  [LICENSE.md](LICENSE.md).

The steps below describe what the official installer (`Install FS24 Native Tonemapper.cmd`) does, so
OptiShade can do the same.

## 1. Find the release

- Latest release: `GET https://api.github.com/repos/SVitalini/FS24-Native-Tonemapper/releases/latest`.
  `tag_name` is `v<version>` (for example `v1.1.3`).
- Assets of every release:
  - `FS24_Native_Tonemapper_<version>.zip`: the package.
  - `SHA256SUMS.txt`: the SHA-256 of the ZIP. Check it before unpacking.
- The ZIP has one top folder, `FS24_Native_Tonemapper_<version>/`, with:
  - `Game folder/`: goes into the add-on folder (see 2).
  - `Community folder/fs24-native-tonemapper/`: the EFB tablet app.
  - `Install FS24 Native Tonemapper.cmd`, `README.txt`, `LICENSE.txt`.

## 2. Where the files go

- **Add-on folder:** the folder ReShade loads `*.addon64` files from. With a standard ReShade install
  that is the FS24 game folder (beside `FlightSimulator2024.exe`). If OptiShade's ReShade loads add-ons
  from another folder (`AddonPath`), use that folder: the add-on keeps everything next to its
  `.addon64` file, namely `FS24NativeTonemapper.ini`, the `FS24NativeTonemapper\` folder (tools,
  presets), the shader cache `FS24NativeTonemapper-cache\`, the diagnostics file and the HDR captures.
- **Community folder:** the active one, `InstalledPackagesPath` from `UserCfg.opt` plus `\Community`.
  - Steam: `%APPDATA%\Microsoft Flight Simulator 2024\UserCfg.opt`
  - Microsoft Store: `%LOCALAPPDATA%\Packages\Microsoft.Limitless_8wekyb3d8bbwe\LocalCache\UserCfg.opt`

## 3. Check before installing

- FS24 (`FlightSimulator2024.exe`) is not running.
- The ReShade build supports add-ons fully, with add-on API version 20 or newer (ReShade 6.8). The
  add-on registers with API version 20; an older or "limited add-on" build will not load it.
- Visual C++ Redistributable x64: `vcruntime140_1.dll` and `msvcp140.dll` in System32.
- No conflicting add-on in the add-on folder: `msfs2024-camera-fx-off.addon64` (Camera FX Off) or
  `renodx-msfs2024.addon64` (RenoDX). The official installer stops if it finds one.
- The add-on folder and the Community folder are writable.

## 4. Install or update

1. Keep the user's settings: leave `FS24NativeTonemapper.ini` in the add-on folder as it is. (The
   official installer also copies it to `FS24NativeTonemapper-backup\`.)
2. Remove what the previous version leaves behind, in the add-on folder:
   - `FS24NativeTonemapper-diagnostics.txt`
   - the folders `FS24NativeTonemapper-cache\`, `FS24NativeTonemapper\Tools\` and
     `FS24NativeTonemapper\licenses\`

   and in the Community folder, the folder `fs24-native-tonemapper\`. Keep
   `FS24NativeTonemapper\Presets\` (the user's preset files).
3. Copy the contents of `Game folder/` into the add-on folder and `Community folder/fs24-native-tonemapper/`
   into the Community folder.
4. If there is no `FS24NativeTonemapper.ini` yet, copy `FS24NativeTonemapper\defaults.ini` to
   `FS24NativeTonemapper.ini` in the add-on folder.
5. Write `FS24NativeTonemapper\install.ini` (the uninstaller reads the Community folder from it):

   ```ini
   [Installation]
   Version=1.1.3
   Community=D:\Path\To\Community
   ```
6. Prepare the shaders, with FS24 closed:

   ```
   "<add-on folder>\FS24NativeTonemapper\Tools\PrepareShaders.exe" "<FS24 game folder>" "<add-on folder>"
   ```

   - The first argument is the FS24 game folder (it reads FS24's shader packages there), the second
     the add-on folder (it writes the cache there). With a standard install both are the game folder.
   - It takes one to three minutes and ends with a line like
     `COMPLETE shard=0 tone=768 capture=768 local=1 camera=399 unsupported=2 failures=0`.
     Two unsupported tone shaders are normal.
   - Exit code 0: done. 1: failed, and the output says why (for example an outdated `dxil.dll` on the
     PC). 2: wrong arguments.

## 5. After an FS24 update

Close FS24, then run step 6 again. The tablet app tells the user when this is needed.

## 6. Uninstall

With FS24 closed, delete from the add-on folder:

- `FS24NativeTonemapper.addon64`, `FS24NativeTonemapper-diagnostics.txt`,
  `Prepare FS24 Native Tonemapper.cmd`, `Uninstall FS24 Native Tonemapper.cmd`
- the folder `FS24NativeTonemapper-cache\`
- the folder `FS24NativeTonemapper\`, except `FS24NativeTonemapper\Presets\`

and from the Community folder, the folder `fs24-native-tonemapper\`. Ask the user whether to keep
`FS24NativeTonemapper.ini`. Keep `FS24NativeTonemapper-backup\` and `FS24NativeTonemapper-captures\`.

## 7. Check that it runs

- `ReShade.log` contains
  `Registered add-on "FS24 Native Tonemapper" v1.1.3.67 using ReShade API version 20.`
- `FS24NativeTonemapper-diagnostics.txt` appears in the add-on folder when FS24 starts.
- In the EFB tablet, the app "FS24 Native Tonemapper" shows a status instead of
  "No answer from the add-on".

Questions: [Discord](https://discord.gg/c2h2G5yMQ7).
