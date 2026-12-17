# Contributing / Katkıda bulunma

NotSes is a small native SwiftUI player for the audio already embedded in a Goodnotes document. Keep the main flow simple: select a document, play, change speed.

## Development

Open `NotSes.xcodeproj` on a Mac with a compatible Xcode version. Select `NotSes-Mac` or `NotSes-iPad`. ZIPFoundation is pinned to 0.9.19 and resolved through Swift Package Manager.

Run `swift test` for the extraction core, or `sh Scripts/KONTROL_ET.command` for core tests plus the Mac and iPad simulator builds. Actual iPad installation requires your own signing configuration; never commit certificates or provisioning profiles.

## Changes

- Open an issue describing the problem before undertaking a major change.
- Send focused pull requests with a short explanation and relevant validation.
- Test archive handling with small, synthetic fixtures. Preserve CRC, file size, path and memory limits.
- Do not add accounts, remote uploads or analytics to the basic listening flow.
- Report the OS version, device and document format when reporting a bug. Describe the recording without uploading private lectures, student notes or personal data.

## Helpful areas

Real iPad/Safari-independent native playback tests, Bluetooth and lock screen behavior, accessibility, newer Goodnotes archive variants, and reliable recording order are useful contributions. Multiple recordings currently follow ZIP attachment order, and deleted-recording metadata is not interpreted.

## Türkçe

Hata bildirimleri ve geliştirme önerileri Türkçe veya İngilizce olabilir. Küçük, açıklaması net değişikliklerle katkı sağlayabilirsiniz. Gerçek ders kayıtlarını ve kişisel notları depoya eklemeyin; test için yapay örnekler kullanın. Ana ekranı sade tutalım.

Contributions are provided under the project's MIT license. Retain the separate ZIPFoundation notice.
