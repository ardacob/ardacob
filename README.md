<p align="center"><a href="#turkce">🇹🇷 Türkçe</a> · <a href="#english">🇬🇧 English</a></p>

<a id="turkce"></a>

# Merhaba, ben Arda 👋

Pratik uygulamalar, yaratıcı araçlar ve kişisel bulut sistemleri geliştiriyorum. Çalışmalarım Apple ve Windows uygulamalarını, platformlar arası bulut geliştirmeyi, kendi sunucumda çalışan sistemleri ve donanım denemelerini kapsıyor.

Bu projeleri **Codex** desteğiyle geliştiriyor; kaynak kodunu, arayüzleri, derlemeleri, testleri ve dokümantasyonu adım adım iyileştiriyorum.

## Projelerime genel bakış

| Proje | Odak | Mevcut durum |
| --- | --- | --- |
| 🎧 [Air5 Control](https://github.com/ardacob/air5-control) | SOUNDPEATS Air5 Pro için Windows kulaklık kontrolü | v2.2.1 · Ayarlar ve güncelleme bildirimleri |
| 🌙 [Lunoud Remote](https://lunoud.com/remote) | Mac’ler arasında ekran paylaşımı ve uzaktan kontrol | Apple Silicon · macOS 14+ |
| 🎨 [Lunoud Studio](https://lunoud.com/studio) | Video, görsel, ses, PDF ve dosya dönüştürme | Windows 10/11 x64 · 5 günlük deneme |
| 🐲 [HyperDrive · Beast Core](https://github.com/ardacob/hyperdrive-beast-core) | Windows için dahili ve harici depolama hız testi | 1 GiB test; Windows geliştirme sürümü |
| ☁️ [Mac mini Personal Cloud](https://github.com/ardacob/mac-mini-personal-cloud) | Kendi sunucumda depolama ve uzaktan dosya erişimi | Herkese açık kurulum rehberi ve betikler |
| 💾 [Harici macOS ve NVMe araştırması](#donanim-arastirmasi) | Depolama, disk kutuları ve Mac uyumluluğu | Donanım araştırması |

## 🎧 [Air5 Control](https://github.com/ardacob/air5-control) — Windows kulaklık kontrolü

**Air5 Control**, **SOUNDPEATS Air5 Pro** için geliştirdiğim taşınabilir bir **Windows sistem tepsisi uygulamasıdır**. **C#, WPF, Windows Forms ve WinRT BLE** kullanır.

### Özellikler

- ANC, şeffaflık ve Normal modunu pencereden veya sistem tepsisinden değiştirme.
- Oyun modunu açma/kapatma ve değişikliği cihazdan tekrar sorgulayarak doğrulama.
- Sol/sağ kulaklık ve cihaz bildiriyorsa şarj kutusu pil seviyeleri.
- Windows ile otomatik başlatma ve doğrudan sistem tepsisinde açılma.
- Kulaklık kapatılıp açıldığında önce Windows ses çıkışını bekleyen otomatik yeniden bağlantı.
- Ses ve kontrol bağlantısını ayrı gösterme; yerel tanılama kayıtları.
- EQ, adaptif EQ ve ana kazanç ayarlarına komut göndermeme.

### Mevcut durum

**v2.2.1 yayımlandı.** Tepsi simgesinin üzerine geldiğinde pil değerlerinin yanında bekleyen sürümü de görebilirsin. Ayarlar ekranında yüklü sürümün notlarını okuyabilirsin. Yeni bir sürüm çıktığında bildirim gelir. Notları inceleyip **Şimdi güncelle** düğmesiyle kurulumu başlatabilir, istersen otomatik kurulumu açabilirsin.

**1.0–2.2.1 arasındaki sürümlerin** ayrıntıları ve kaynakları depoda korunuyor. Yalnızca son sürüm için Windows paketi sunuluyor. Başka kulaklık modelleri için uyumluluk veya oyun modu için belirli bir gecikme değeri vaat edilmiyor.

[Kaynak kodu](https://github.com/ardacob/air5-control) · [Son sürümü indir](https://github.com/ardacob/air5-control/releases/latest) · [Tüm sürümlerin ayrıntıları](https://github.com/ardacob/air5-control/blob/main/docs/RELEASE-HISTORY.md)

## 🌙 [Lunoud Remote](https://lunoud.com/remote) — Mac’e uzaktan erişim

Lunoud Remote, bir Mac’in ekranını başka bir Mac’ten görüntülemek ve izin verildiğinde kontrol etmek için geliştirdiğim macOS uygulamasıdır.

- **Şifreli ekran paylaşımı.** Aynı yerel ağdaki eşleştirilmiş Mac’ler arasında ekranı görüntüleyebilirsiniz.
- **Klavye ve fareyle kontrol.** Paylaşımı başlatan Mac izin verdiğinde diğer Mac’ten etkileşim kurabilirsiniz.
- **Ekran seçimi.** Birden fazla monitör bağlıysa hangisinin paylaşılacağını belirleyebilirsiniz.
- **Bağlantı koduyla eşleştirme.** İlk bağlantıda kodu kullanabilir, sonraki bağlantılarda kayıtlı Mac’i seçebilirsiniz.

Uygulamanın iki Mac’te de kurulu olması gerekir. Her iki Mac için **Apple Silicon ve macOS 14 veya üzeri** gerekir. İnternet üzerinden bağlantı için hizmetin yapılandırılması ve Mac’in etkinleştirilmesi gerekir.

[Remote ürün sayfası](https://lunoud.com/remote)

## 🎨 [Lunoud Studio](https://lunoud.com/studio) — Windows üretim araçları

Lunoud Studio, medya düzenleme ve günlük iş araçlarını tek bir Windows uygulamasında bir araya getirir.

- **Video.** Zaman çizelgesinde klipleri kesip sıralayabilir, geçişler, anahtar kareler ve proxy önizlemeleri kullanabilirsiniz.
- **Görsel.** Katman ve maskelerle düzenleme yapabilir, arka planı cihazda kaldırabilir ve metin ile ayar katmanlarını içeren PSD dosyaları dışa aktarabilirsiniz.
- **Ses.** Birden fazla izi kesip birleştirebilir ve miksleyebilirsiniz. Mikrofon kaydı alabilir, videodan ses çıkarabilir, parazit ve uğultuyu azaltabilirsiniz.
- **Dosya dönüştürme ve PDF.** Dosyanıza uygun çıktı biçimlerini karşılaştırabilir, PDF’leri birleştirip bölebilir, sayfaları yeniden sıralayabilir ve görsellerden PDF oluşturabilirsiniz.
- **Günlük araçlar.** İşlemci, bellek, GPU ve depolama ölçümlerini izleyebilir, haber akışınızı seçtiğiniz yayıncılarla oluşturabilir ve takvime saatli notlar ekleyebilirsiniz.

**Windows 10 ve 11 x64** için taşınabilir EXE olarak sunulur. Ücretsiz deneme ilk açılışta başlar ve beş gün sürer. İlk doğrulama internet gerektirir. Deneme süresi içinde, son başarılı doğrulamadan sonra 24 saate kadar çevrimdışı kullanılabilir. Deneme sonrasında sistem takibi, haberler, notlar ve takvim erişilebilir kalır. Video, görsel ve ses editörleri ile dönüştürme ve PDF araçları için abonelik erişimi gerekir. Ürün sayfasında aboneliğin yakında açılacağı belirtiliyor.

[Studio ürün sayfası ve deneme sürümü](https://lunoud.com/studio)

## 🐲 [HyperDrive · Beast Core](https://github.com/ardacob/hyperdrive-beast-core) — depolama hız testi

**HyperDrive**, dahili disklerin, USB belleklerin ve harici disklerin sıralı okuma/yazma hızını ölçen **Windows** uygulamamdır. **C# ve WinForms** ile geliştirildi; CS2 Hyper Beast estetiğinden esinlenen özgün yaratık teması, nar çiçeği ve turkuaz vurgular kullanır.

### Mevcut özellikler

- Seçilen sürücüde **1 GiB** geçici veriyle sıralı yazma ve okuma testi.
- Ayrı **MB/sn** sonuçları, ilerleme göstergesi ve testi durdurma.
- Windows dosya önbelleğini atlayan erişim ve işlem sonunda geçici dosyanın temizlenmesi.
- C: üzerinde yazılabilir test klasörü seçimi; normal test için yönetici izni gerektirmez.
- Bahnschrift font ve özel çizilen, tamamen yuvarlak uçlu düğmeler.

### Mevcut durum

İlk Windows geliştirme sürümü **v0.1.0** hazır. Geliştirme sırasında C: üzerinde 1 GiB okuma/yazma ve dosya temizliği doğrulandı; düğmelerin hover, basılı ve devre dışı çizimleri kontrol edildi.

Bu sürüm sıralı dosya aktarımını ölçer; SMART sağlık kontrolü, rastgele I/O ve gerçek kapasite doğrulaması içermez.

[Kaynak kodu](https://github.com/ardacob/hyperdrive-beast-core) · [Windows indir](https://github.com/ardacob/hyperdrive-beast-core/releases/tag/v0.1.0) · [Değişiklikler](https://github.com/ardacob/hyperdrive-beast-core/blob/main/CHANGELOG.md)

## ☁️ Mac mini Personal Cloud — kendi sunucumda depolama

[Mac mini Personal Cloud](https://github.com/ardacob/mac-mini-personal-cloud), aşağıdaki bileşenlerle kurulmuş gerçek bir kişisel bulut ve medya depolama sistemini belgeler:

**Apple Silicon Mac mini + harici NVMe SSD + Docker + File Browser + Tailscale + NAStool**

### Projenin kapsamı

- iPhone/iPad'den uzaktan dosya erişimi ve yükleme.
- Router portlarını genel internete açmadan Tailscale ile erişim.
- Tek fiziksel SSD'yi dosya yönetimi ve medya servisleri arasında paylaşma.
- macOS'ta NTFS salt okunur davranışını teşhis etme ve APFS'e geçiş.
- Siyah, kısmi veya hatalı HEIC önizlemelerini araştırma.
- FFmpeg ve macOS `sips` dönüştürme sonuçlarını karşılaştırma.
- Önizleme/önbellek sorunlarını giderme.
- NAStool için DOM tabanlı Türkçe arayüz yaklaşımı.
- Yedekleme, geri dönüş ve sorun giderme dokümantasyonu.

### Hazırlanan kaynaklar

Depoda Docker yapılandırma örnekleri, kurulum rehberleri; depolama teşhisi, klasör oluşturma, HEIC önizleme yenileme, yedekleme ve servis doğrulama için yardımcı betikler bulunur.

NAStool'un kaynak projesi arşivlenmiştir; rehber bu bileşeni eski bir yazılım olarak ele alır.

[Depo ve Türkçe rehber](https://github.com/ardacob/mac-mini-personal-cloud) · [İngilizce rehber](https://github.com/ardacob/mac-mini-personal-cloud/blob/main/README_EN.md)

<a id="donanim-arastirmasi"></a>

## 💾 Harici macOS ve NVMe — donanım araştırması

Uygulamaların yanında **Mac mini** için pratik depolama kurulumlarını araştırıyorum. Buna **Crucial T500 NVMe SSD**, harici disk kutuları ve harici diskten macOS başlatma olasılığı da dahil.

### Araştırılan konular

- USB 3.1 Gen 2 ile USB4/Thunderbolt disk kutusu seçenekleri.
- NVMe boyut ve arayüz uyumluluğu.
- APFS biçimlendirme ve depolama düzeni.
- Disk kutusu soğutması ve fiyat/performans karşılaştırmaları.
- Uyku/uyanma davranışı; dosya depolama uyumluluğu ile güvenilir macOS başlangıç diski kullanımının farkı.

### Mevcut durum

Bu, bir donanım araştırması çalışmasıdır. Bir disk kutusunun kağıt üzerindeki uyumluluğunu, kararlı bir harici macOS kurulumunun kanıtı olarak kabul etmiyorum.

## Teknolojiler ve ilgi alanları

- 🪟 **Windows uygulamaları:** C#, WPF, WinForms, WinRT BLE, ses aygıtları, depolama performansı, özel çizilen arayüzler
- 🍎 **Apple uygulamaları:** Swift, SwiftUI, macOS, iOS, Apple Silicon
- ☁️ **Bulut ve kendi sunucumda barındırma:** Docker, Docker Compose, File Browser, Tailscale, uzaktan erişim mimarisi
- 🎞️ **Dosyalar ve medya:** HEIC, PDF, FFmpeg, görsel katmanları, ses oynatma, video zaman çizelgeleri
- 🐧 **Sistemler:** Linux derleme ortamları, Android/LineageOS, recovery imajları
- 🔧 **Donanım:** NVMe depolama, APFS, homelab, sorun giderme

## Çalışma biçimim

Kaynak değişiklikleri, arayüz iyileştirmeleri, derleme sorunlarını giderme, doğrulama ve proje dokümantasyonunda **Codex** ile birlikte çalışıyorum.

Amacım günlük ihtiyaçları kullanışlı araçlara dönüştürmek, proje durumlarını doğru aktarmak ve süreçte öğrendiklerimi kaydetmek.

Herkese açık depoların ve demoların bağlantıları ilgili bölümlerde bulunuyor. Diğer projeler üzerinde geliştirme ve paketleme çalışmaları sürüyor.

[English ↓](#english)

---

<a id="english"></a>

# Hi, I'm Arda 👋

I build practical apps, creative tools, and personal cloud systems. My work spans Apple and Windows applications, cross-platform cloud development, self-hosting, and hardware experiments.

I develop these projects with help from **Codex**, iterating on source code, interfaces, builds, testing, and documentation.

## My projects at a glance

| Project | Focus | Current stage |
| --- | --- | --- |
| 🎧 [Air5 Control](https://github.com/ardacob/air5-control) | Windows earbud control for SOUNDPEATS Air5 Pro | v2.2.1 · Settings and update notifications |
| 🌙 [Lunoud Remote](https://lunoud.com/remote) | Mac-to-Mac screen sharing and remote control | Apple Silicon · macOS 14+ |
| 🎨 [Lunoud Studio](https://lunoud.com/studio) | Video, image, audio, PDF, and file conversion tools | Windows 10/11 x64 · 5-day trial |
| 🐲 [HyperDrive · Beast Core](https://github.com/ardacob/hyperdrive-beast-core) | Windows internal/external storage benchmark | 1 GiB test; Windows development build |
| ☁️ [Mac mini Personal Cloud](https://github.com/ardacob/mac-mini-personal-cloud) | Self-hosted storage and remote file access | Public setup guide and scripts |
| 💾 [External macOS & NVMe research](#hardware-research) | Storage, enclosures, and Mac compatibility | Hardware research |

## 🎧 [Air5 Control](https://github.com/ardacob/air5-control) — Windows earbud control

**Air5 Control** is my portable **Windows notification-area app** for **SOUNDPEATS Air5 Pro**, built with **C#, WPF, Windows Forms, and WinRT BLE**.

### Features

- ANC, transparency, and normal mode from the window or tray.
- Game-mode switching, verified by querying the earbuds again.
- Left/right earbud and, when reported by the device, charging-case battery levels.
- Per-user Windows startup and hidden launch to the tray.
- Automatic reconnection that waits for Windows audio before opening BLE.
- Separate audio/control status and local diagnostic logs.
- No EQ, adaptive EQ, or master-gain commands.

### Current status

**v2.2.1 is available.** The tray tooltip shows pending updates alongside battery levels. Settings now shows installed release notes. When a new release is available, a notification lets you review the changes and install when ready. Automatic installation is optional.

Detailed notes and historical source snapshots cover **versions 1.0–2.2.1**. Only the latest release has a Windows package. Support for other earbud models or a specific game-mode latency is not promised.

[Source code](https://github.com/ardacob/air5-control) · [Download latest](https://github.com/ardacob/air5-control/releases/latest) · [All version details](https://github.com/ardacob/air5-control/blob/main/docs/RELEASE-HISTORY.md)

## 🌙 [Lunoud Remote](https://lunoud.com/remote) — remote access for Mac

Lunoud Remote is a macOS app I built for viewing one Mac’s screen from another Mac and controlling it with permission.

- **Encrypted screen sharing.** View the screen of a paired Mac on the same local network.
- **Keyboard and mouse control.** Interact with the host Mac when it grants control.
- **Display selection.** Choose the monitor to share when the host has more than one display connected.
- **Code pairing.** Connect with a code the first time, then select the saved Mac on later connections.

Both Macs need the app, **Apple Silicon, and macOS 14 or later**. Connecting over the internet requires service configuration and Mac activation.

[Remote product page](https://lunoud.com/remote)

## 🎨 [Lunoud Studio](https://lunoud.com/studio) — creative tools for Windows

Lunoud Studio combines media editors and everyday tools in a single Windows workspace.

- **Video.** Trim and arrange timeline clips, add transitions and keyframes, and use proxy previews.
- **Images.** Edit with layers and masks, remove backgrounds on the device, and export PSD files with editable text and adjustment layers.
- **Audio.** Cut, join, and mix multiple tracks. Record from a microphone, extract audio from video, and reduce noise and hum.
- **File conversion and PDFs.** Compare output formats for your files, merge or split PDFs, reorder pages, and make PDFs from images.
- **Everyday tools.** Track CPU, memory, GPU, and storage, build a news feed from selected publishers, and add notes and times to calendar dates.

Studio is distributed as a portable EXE for **Windows 10 and 11 x64**. The five-day free trial starts on first launch. Initial verification requires internet access. During the trial, the app can work offline for up to 24 hours after its last successful verification. System monitoring, news, notes, and the calendar remain available after the trial. Continued access to the video, image, and audio editors, file conversion, and PDF tools requires a subscription. The product page lists subscriptions as coming soon.

[Studio product page and trial download](https://lunoud.com/studio)

## 🐲 [HyperDrive · Beast Core](https://github.com/ardacob/hyperdrive-beast-core) — storage benchmark

**HyperDrive** is my **Windows** app for measuring sequential read/write speeds of internal drives, USB flash drives, and external storage. Built with **C# and WinForms**, it uses an original creature theme inspired by CS2 Hyper Beast, with coral red and turquoise accents.

### Current features

- A fixed **1 GiB** temporary-file sequential write/read test on the selected drive.
- Separate decimal **MB/s** results, progress, and cancellation.
- Windows file-cache bypass and temporary-file cleanup after the test.
- Writable test-directory selection on C:, allowing a standard test without administrator rights.
- Bahnschrift typography and fully rounded custom buttons.

### Current status

The first Windows development build, **v0.1.0**, is ready. A 1 GiB C: write/read test and file cleanup were verified during development; hover, pressed, and disabled button rendering was checked.

This version measures sequential file throughput. It does not include SMART health checks, random I/O, or genuine-capacity validation.

[Source code](https://github.com/ardacob/hyperdrive-beast-core) · [Windows download](https://github.com/ardacob/hyperdrive-beast-core/releases/tag/v0.1.0) · [Changelog](https://github.com/ardacob/hyperdrive-beast-core/blob/main/CHANGELOG.md)

## ☁️ Mac mini Personal Cloud — self-hosted storage

[Mac mini Personal Cloud](https://github.com/ardacob/mac-mini-personal-cloud) documents a real personal cloud and media-storage setup using:

**Apple Silicon Mac mini + external NVMe SSD + Docker + File Browser + Tailscale + NAStool**

### What the project covers

- Remote file access and uploads from iPhone/iPad.
- Tailscale access without opening router ports to the public internet.
- Sharing one physical SSD between file management and media services.
- Diagnosing macOS NTFS read-only behavior and moving to APFS.
- Investigating black, partial, or incorrect HEIC previews.
- Comparing FFmpeg and macOS `sips` conversion results.
- Preview/cache troubleshooting.
- A DOM-based Turkish interface approach for NAStool.
- Backup, rollback, and troubleshooting documentation.

### Practical deliverables

The repository includes Docker configuration examples, setup guides, and helper scripts for storage diagnosis, folder creation, HEIC preview refresh, backups, and stack verification.

NAStool is an archived upstream project, so the guide records it as a legacy component.

[Repository & Turkish guide](https://github.com/ardacob/mac-mini-personal-cloud) · [English guide](https://github.com/ardacob/mac-mini-personal-cloud/blob/main/README_EN.md)

<a id="hardware-research"></a>

## 💾 External macOS & NVMe — hardware research

Alongside the apps, I research practical storage setups for the **Mac mini**, including a **Crucial T500 NVMe SSD**, external enclosures, and possible external macOS boot use.

### Topics explored

- USB 3.1 Gen 2 versus USB4/Thunderbolt enclosure options.
- NVMe size and interface compatibility.
- APFS formatting and storage organization.
- Enclosure cooling and price/performance comparisons.
- Sleep/wake behavior and the distinction between file-storage compatibility and reliable macOS boot use.

### Current status

This is a hardware research track. A particular enclosure's compatibility on paper is not treated as proof of a stable external macOS installation.

## Technologies & interests

- 🪟 **Windows apps:** C#, WPF, WinForms, WinRT BLE, audio devices, storage performance, custom-drawn interfaces
- 🍎 **Apple apps:** Swift, SwiftUI, macOS, iOS, Apple Silicon
- ☁️ **Cloud & self-hosting:** Docker, Docker Compose, File Browser, Tailscale, remote-access architecture
- 🎞️ **Files & media:** HEIC, PDF, FFmpeg, image layers, audio playback, video timelines
- 🐧 **Systems:** Linux build environments, Android/LineageOS, recovery images
- 🔧 **Hardware:** NVMe storage, APFS, homelab, troubleshooting

## How I work

I use **Codex** as a development collaborator for source changes, interface iteration, build troubleshooting, verification, and project documentation.

My aim is to turn everyday needs into useful tools, keep project status honest, and record the practical lessons along the way.

Public repositories and demos are linked where available. Other projects are still being developed and packaged.


[Türkçe ↑](#turkce)
