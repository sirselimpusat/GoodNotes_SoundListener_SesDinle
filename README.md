# GoodNotes_SoundListener_SesDinle

**Goodnotes ders kayıtlarını dinlemek için ücretsiz Safari web uygulaması.**
**A free Safari web app for listening to lecture recordings inside Goodnotes documents.**

### Uygulamayı aç / Open the app

**https://goodnotes-soundlistener-sesdinle.memorableskylark3.chatgpt.site**

## Türkçe

GoodNotes_SoundListener_SesDinle, öğrencilerin ders kayıtlarını yolculukta veya tekrar yaparken kolayca dinleyebilmesi için hazırlanmıştır. Ses kaydını içeren özgün .goodnotes dosyanızı seçin; mevcut kaydı Goodnotes uygulamasını açmadan dinleyin.

- Safari’de bağlantıyı açın; Paylaş → Ana Ekrana Ekle → Ekle adımlarıyla ana ekranınıza ekleyin.
- TestFlight, davet kodu, Apple Developer üyeliği veya ChatGPT hesabı gerekmez.
- 1×, 1.25×, 1.5×, 1.75× ve 2× hızlarında dinleyin; ileri/geri alın ve kaldığınız konuma dönün.
- “Ses dosyasını kaydet” ile seçili kaydı dışa aktarın. Düğme doğrudan indirmeyi başlatır; ayrı bir indirme bağlantısı yoktur. Özgün M4A kayıt M4A olarak, diğer desteklenen biçimler kendi uzantılarıyla kaydedilir; ses dönüştürülmez.
- Çevrimdışı hazırlık tamamlandıktan ve ders cihazda saklandıktan sonra internet olmadan kullanım için tasarlanmıştır. İlk denemeyi uçak modunda yapın.
- Dosyalar tarayıcıda işlenir, sunucuya yüklenmez. Tarayıcı verileri silinirse dersleri tekrar seçmeniz gerekebilir.

PDF’den yeni ses üretmez. Ekran kilitliyken oynatma ve iPhone paylaşım davranışı cihaz/tarayıcıya bağlıdır; kendi cihazınızda deneyin. Bazı Goodnotes sürümleri veya ses biçimleri desteklenmeyebilir. Dosya sınırı 256 MB.

## English

GoodNotes_SoundListener_SesDinle helps students revisit their lectures while commuting or studying. Select an original .goodnotes document containing an audio recording and listen without opening the Goodnotes app.

- Open the link in Safari and choose Share → Add to Home Screen → Add.
- No ChatGPT account, TestFlight invitation or Apple Developer membership is needed to use the web app.
- Listen at 1×, 1.25×, 1.5×, 1.75× or 2×; seek, skip and return to saved positions.
- Export the selected original recording with “Ses dosyasını kaydet”. The button starts a direct browser download; there is no separate download link. M4A stays M4A; other supported formats keep their original extensions. No transcoding is performed.
- Designed for offline use after the app is cached and the lesson is saved on that device. Test in airplane mode before travelling.
- Documents are processed locally in the browser, not uploaded. Clearing browser data may remove saved lessons.

This does not generate speech from PDFs. Lock-screen playback and sharing depend on the device/browser and need testing on your device. Some Goodnotes variants or audio codecs may not work. Maximum input size: 256 MB.

## Otomatik dil / Automatic language

Safari veya tarayıcının birincil dili Türkçeyse arayüz Türkçe, diğer tüm dillerde İngilizce açılır. Düğmeler, kullanım açıklamaları, kayıt listeleri, erişilebilirlik etiketleri ve uygulama hata mesajları çevrilir. Ders sesi ve kullanıcının dosya adları çevrilmez. Çeviriler uygulamanın içindedir; harici çeviri servisi kullanılmaz.

The interface uses Turkish when the browser’s primary language is Turkish; all other language preferences use English. Buttons, guidance, recording labels, accessibility labels and app error messages are localized. Audio and user filenames are not translated. Translations are bundled locally, without an external translation service. Native OS file-picker text follows the device/browser language.

## Varsayılan dosya filtresi / Default file filter

“Dosya seç” düğmesi varsayılan olarak .goodnotes dosyalarını filtreler. Safari’nin Dosyalar ekranında filtre gösterimi cihaz ve tarayıcıya bağlı olabilir; gerekirse Dosyalar içinde .goodnotes dosyanızı seçin.

The file picker defaults to .goodnotes documents. The exact filter presentation depends on the browser and OS. Direct audio input and drag-and-drop handling remain available where supported.

## Kaynak kod ve katkı / Source and contributions

Current Safari source: [GoodNotes_SoundListener_SesDinle_Safari_Kaynak.zip](GoodNotes_SoundListener_SesDinle_Safari_Kaynak.zip). Extract it and serve it over HTTPS (localhost for development). Includes the PWA manifest, service worker and bundled fflate with its license.

The repository also contains an experimental native Apple source package. No private student notes or lecture audio are included.

Hata bildirimleri ve geliştirme önerileri Türkçe veya İngilizce olabilir. Students and developers are welcome to report issues, fork the project and contribute improvements. Please use synthetic test recordings and do not upload private lecture documents.

[MIT license](LICENSE). Independent project; not affiliated with Goodnotes. Native Apple project details below refer to a separate experimental source package, not the published Safari app.

---

## Native Apple source (experimental)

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

[Apple build workflow](https://github.com/sirselimpusat/GoodNotes_SoundListener_SesDinle/actions/workflows/apple-build.yml)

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
