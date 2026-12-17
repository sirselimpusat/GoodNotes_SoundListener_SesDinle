# NotSes

**Goodnotes dosyanı seç, dersini dinle.** A small, offline, native SwiftUI player for lecture recordings embedded in `.goodnotes` documents.



## What it does

- Opens an original `.goodnotes` document and plays the audio already inside it.
- Playback speeds: **1×, 1.25×, 1.5×, 1.75×, 2×**.
- Seek, skip 15 seconds, pause, and resume the last lesson.
- Keeps an app-local copy of the original document and playback positions.
- Plays extracted audio from memory; no separate M4A export is required.
- Supports multiple recordings, system media commands and an iPad background-audio configuration.

No ChatGPT login, account, server upload, analytics or speech-generation service is used by the native app. It does not generate audio from PDFs or transcribe handwriting.

## Status — early developer build

Mac universal (Apple Silicon + Intel), iPad simulator, and unsigned iPad device archive builds passed in GitHub's macOS environment. The Mac app was launched there; the screenshot above is from that actual run. Core tests: **7 passed, 1 optional private-document test skipped, 0 failures**.

**This is not an App Store or TestFlight release.** Mac test packages have an ad-hoc signature only; Developer ID signing and notarization remain unfinished. The iPad device archive is unsigned and cannot be installed as an ordinary IPA. Lock screen, Bluetooth, real documents and background behavior still need testing on physical user devices.

[Apple build workflow](https://github.com/sirselimpusat/NotSes/actions/workflows/apple-build.yml)

## Build

Download and extract **`NotSes_Apple_Projesi.zip`**, then open **`NotSesApple/NotSes.xcodeproj`** on a Mac in a compatible Xcode version:

- `NotSes-Mac`: macOS 13+.
- `NotSes-iPad`: iPadOS 16+, iPad device family.

The project uses Swift 5 mode and ZIPFoundation **0.9.19**. Initial dependency resolution needs internet; listening after installation does not. Use your own Apple team and bundle identifiers when signing a device build.

```sh
swift test
sh Scripts/KONTROL_ET.command
```

`Package.swift` builds the extraction core and its tests. Open the Xcode project to run the app.

Source files are currently distributed in the ZIP above; the paths below are inside `NotSesApple/`.

## Source layout

| Path | Purpose |
| --- | --- |
| `Sources/NotSesCore` | Archive inspection, audio signatures, limits, lesson metadata |
| `Sources/NotSesApp` | SwiftUI screen, local storage and AVAudioPlayer playback |
| `Config` | Platform metadata, iPad background audio, Mac sandbox entitlements |
| `Tests/NotSesCoreTests` | Small synthetic audio/archive fixtures and extraction tests |
| `Scripts` | Mac developer build and validation commands |

## Limits and privacy

ZIP-based Goodnotes exports are supported up to 256 MB, with additional expansion and entry limits. Unsupported or encrypted variants may fail. Recordings follow attachment order; deleted-recording metadata and chronological reordering are not implemented. Audio codecs must be supported by the OS.

Each device keeps its own library; there is no cloud synchronization. Removing the app may remove its stored document copies. Keep your originals. **No private lecture recordings or student notes are included in this repository**; fixture recordings are synthetic silence created for tests.

## Katkı / Contributions

Hata bildirebilir, projeyi fork ederek geliştirebilir ve pull request gönderebilirsiniz. Türkçe veya İngilizce katkılar kabul edilir. Ana akışı basit tutalım: dosya seç → oynat → hızını değiştir.

See [CONTRIBUTING.md](CONTRIBUTING.md). Native device testing, accessibility and additional Goodnotes variants are particularly welcome.

## License

[MIT](LICENSE). The third-party ZIPFoundation license is preserved in `NotSesApple/ZIPFoundation-LICENSE.txt` inside the source ZIP. Goodnotes is a trademark of its respective owner; this project is independent and is not affiliated with Goodnotes.
