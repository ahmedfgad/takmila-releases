# Takmila — تَكْمِلة

A listen-and-fill-the-gap Qurʾan memorization (ḥifẓ) aid.

An authentic per-ayah recitation plays while the ayah is shown with certain words
masked as gaps. For the active gap you are shown the correct word plus two decoys,
and you must pick before that word is recited. When the audio reaches the word your
choice locks and the gap reveals the correct word from the canonical text.

The audio is always the complete, authentic recitation — **a wrong pick is never
recited and never alters the text.** This is a reverent practice aid, not a game.

This repository hosts the **downloads only**. See [Releases](../../releases/latest).

## Download

| Platform | File | Notes |
|---|---|---|
| **Windows** | `Takmila-<version>-windows-x64.zip` | 64-bit. Extract, run `Takmila.exe` |
| **Linux** | `Takmila-<version>-linux-x86_64` | 64-bit. `chmod +x`, then run |
| **macOS** | `Takmila-<version>-macos-arm64.zip` | **Apple Silicon only** (M1/M2/M3/M4) |
| **Android** | `Takmila-<version>-android.apk` | arm64-v8a / armeabi-v7a |
| **iOS** | `Takmila-<version>-ios-unsigned.ipa` | Unsigned — advanced users only, see below |

**First run needs an internet connection.** Takmila downloads its gap content on
first launch. After that it works offline.

## Installing

### Windows

Extract the zip and run `Takmila.exe` from inside the `Takmila` folder. Keep the
`_internal` folder next to the executable.

Windows SmartScreen will show *"Windows protected your PC — unknown publisher"*
because the app is not code-signed. Click **More info → Run anyway**.

### Linux

```bash
chmod +x Takmila-<version>-linux-x86_64
./Takmila-<version>-linux-x86_64
```

Built on Ubuntu; a reasonably recent glibc is required. If it fails to start on an
older distribution, that is why.

### macOS

Unzip and drag `Takmila.app` to Applications. The app is not notarized, so Gatekeeper
will refuse it on first launch. Either right-click the app and choose **Open**, or
clear the quarantine flag:

```bash
xattr -dr com.apple.quarantine /Applications/Takmila.app
```

This build runs on **Apple Silicon only**. It will not run on Intel Macs.

### Android

Enable *Install unknown apps* for your browser or file manager, then open the `.apk`.

### iOS

The `.ipa` is **unsigned**. There is no way to install an unsigned app on a stock
iPhone by tapping a link. You must sign it yourself with your own Apple ID using a
sideloading tool such as AltStore or Sideloadly, and with a free Apple ID the app
stops working after **7 days** and must be re-signed.

This file is provided for developers and for people who already sideload. Most users
should wait for the App Store release.

## Reciters and content

Recitation audio and gap content are fetched at runtime. Nothing in this repository
contains Qurʾanic audio or text.

## Issues

Please report problems at <https://github.com/ahmedfgad/takmila-releases/issues>.

## License

Copyright (c) 2026 Ahmed Gad. All rights reserved.

The application binaries are distributed for personal use. The source code is not
public.
