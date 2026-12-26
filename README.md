# Kustos Desktop

Kustos is a keyboard-driven tool for comparing and culling photos. The desktop app works on folders of photos and RAW files on your computer, and it pairs with the Kustos phone app to pull originals off the phone.

This repository holds the installers. The website is [kustos.one](https://kustos.one).

## Download

| System | File | Notes |
|---|---|---|
| macOS 12 or later, Apple Silicon | [kustos-macos-arm64.dmg](https://github.com/rocketbase-io/kustos-releases/releases/latest/download/kustos-macos-arm64.dmg) | Signed and notarized |
| Windows 10 or later, 64-bit | [kustos-windows-x64-setup.exe](https://github.com/rocketbase-io/kustos-releases/releases/latest/download/kustos-windows-x64-setup.exe) | Installs for the current user, no admin rights |
| Linux, 64-bit | [kustos-linux-x64.AppImage](https://github.com/rocketbase-io/kustos-releases/releases/latest/download/kustos-linux-x64.AppImage) | Needs GTK 3; Ubuntu 22.04, Debian 12 or newer |
| Debian, Ubuntu | [kustos-linux-x64.deb](https://github.com/rocketbase-io/kustos-releases/releases/latest/download/kustos-linux-x64.deb) | `sudo apt install ./kustos-linux-x64.deb` |

The links point at the latest release. Builds made between releases are under [desktop-preview](https://github.com/rocketbase-io/kustos-releases/releases/tag/desktop-preview), and every release lists a `SHA256SUMS.txt` for its files.

The Windows installer is not code-signed yet, so SmartScreen shows "Windows protected your PC" on first start. Choose "More info", then "Run anyway".

## Beta

Kustos Desktop is in beta and free while the beta runs. The app tells you when a newer version is out and links back here; it does not update itself.

## What it does

- **Culls where the files are.** Add one or more folders. Kustos indexes them and leaves every original untouched.
- **Finds series.** Near-identical shots are grouped, so you compare them side by side and keep the best.
- **Writes ratings other tools read.** Stars go into XMP sidecars next to the files, which darktable and Lightroom pick up. Ratings Lightroom wrote into a JPEG or DNG are read on first import.
- **Handles RAW.** A RAW file and the camera JPEG of the same name count as one photo.
- **Deletes safely.** Photos marked for deletion go to the system Trash together with their camera JPEG and sidecar.
- **Copies keepers.** Everything rated at or above a chosen star count can be copied to another folder.
- **Works with the phone.** Pair with Kustos on [iPhone](https://apps.apple.com/app/kustos/id6782679202) or [Android](https://play.google.com/store/apps/details?id=io.rocketbase.kustos) over Wi-Fi to browse the phone's library on the big screen or download rated originals.

On macOS the photos show inside the app window. On Windows and Linux the window holds folders, phone and Trash, and the photos open in your default browser.

## Privacy

Your photos stay on your computer. The app sends anonymous usage statistics (counts, operating system, app version, language, a short identifier for errors) and never file names, folders or images. You can switch this off under "Beta" in the toolbar. Details are in the [privacy policy](https://kustos.one/privacy).

## Feedback

Found a bug or missing something? [Open an issue](https://github.com/rocketbase-io/kustos-releases/issues). The operating system and the Kustos version from the "Beta" panel help a lot.

Kustos is made by [rocketbase](https://rocketbase.io). The source code is not public.
