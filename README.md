<p align="center"><img src="media/son-duduk.png" width="100%" alt="TOUCHLINE 27: Son düdük. Geliştirme tamamlandı."></p>

# TOUCHLINE 27

> ### TOUCHLINE 27 · Son düdük
>
> TOUCHLINE 27, hep yapmak istediğim oyundu. Küçük bir hevesle başladı; 41 lige, 736 kulübe ve canlı bir 3D maç motoruna kadar büyüdü. Tek başıma yetişebileceğimden de büyük oldu.
>
> Bu yüzden burada duruyorum. **Oyun artık güncellenmeyecek ve geliştirilmeyecek.** Belki bir gün geri dönerim; şimdilik söz vermiyorum.
>
> Sitesi ve indirmeleri yerinde duruyor. Yeni sürüm ve hata düzeltmesi gelmeyecek.
>
> Oynayan, deneyen herkese teşekkürler. ⚽
>
> **Burak**

2026/27 sezonu için ücretsiz futbol menajerlik oyunu: 41 lig, 21 ülke, 736 kulüp ve canlı 3D maç motoru.<br>
A free football management game for the 2026/27 season: 41 leagues, 21 countries, 736 clubs and a live 3D match engine.

<p align="center">
  <img src="media/match.jpg" width="400" alt="3D maç motoru, gece maçı / 3D match engine, night match">
  <img src="media/squad.jpg" width="400" alt="Kadro ekranı, 4-2-3-1 diziliş / Squad screen, 4-2-3-1 formation">
</p>

[Türkçe](#türkçe) · [English](#english)

## Türkçe

Bu depo yalnızca hazır paketleri barındırır; kaynak kodu içermez. Kurulum istemeyen tarayıcı sürümü: **[touchline27.com/oyna](https://touchline27.com/oyna/)** · Tanıtım sitesi: **[touchline27.com](https://touchline27.com/)**

### İndir

En güncel sürüm ve sürüm notları (TR + EN): **[son sürüm sayfası](https://github.com/burakkayadev/touchline27-releases/releases/latest)**

| Platform | Dosya | Not |
|---|---|---|
| Windows 10/11, 64 bit | [`TOUCHLINE27-Setup.exe`](https://github.com/burakkayadev/touchline27-releases/releases/latest/download/TOUCHLINE27-Setup.exe) | Kurulum dosyası |
| Linux x64 | [`TOUCHLINE27-linux-x64.tar.gz`](https://github.com/burakkayadev/touchline27-releases/releases/latest/download/TOUCHLINE27-linux-x64.tar.gz) | Arşiv, kurulum gerekmez |
| Android | [`TOUCHLINE27-match-demo-android.apk`](https://github.com/burakkayadev/touchline27-releases/releases/latest/download/TOUCHLINE27-match-demo-android.apk) | Yalnız 3D maç demosu |

Android'de tam oyun tarayıcıda oynanır: [touchline27.com/oyna](https://touchline27.com/oyna/) adresini Chrome'da aç; istersen menüden *Uygulamayı yükle* ile ana ekrana ekle. Sürüm sayfasındaki `TOUCHLINE27-Setup.exe.blockmap` ve `latest.yml` oyunun güncelleyicisi içindir; bunları indirmen gerekmez.

### Kurulum

**Windows.** `TOUCHLINE27-Setup.exe` dosyasını çalıştır. Kurulum klasörünü seçebilirsin; masaüstüne ve Başlat menüsüne *TOUCHLINE 27* kısayolu eklenir. Uygulama kod imzalı değildir; Windows SmartScreen uyarı verirse **Ek bilgi › Yine de çalıştır**. Kariyer kayıtları Windows kullanıcı klasöründe (`%APPDATA%`) tutulur; güncelleme ve kaldırma onları silmez.

**Linux.** Arşivi aç ve oyunu başlat:

```sh
tar -xzf TOUCHLINE27-linux-x64.tar.gz
cd TOUCHLINE27-linux-x64
./bm27
```

Kariyer kayıtları ve ayarlar bu klasördeki `userdata/` klasöründe tutulur.

### Güncelleme

**Windows.** Oyun açıldıktan kısa süre sonra yeni sürümü kendisi denetler ve varsa ana menüde haber verir. **Ayarlar › Güncellemeler** bölümünde önce **İndir**, sonra **Yeniden başlat ve kur** düğmesine bas. İndirilen dosya kurulmadan önce doğrulanır; kariyerin kaydedilir ve oyun yeniden açılır.

**Linux.** Oyun açıldıktan kısa süre sonra yeni sürümü denetler ve varsa ana menüde haber verir. Sürüm sayfası kendiliğinden açılmaz: **Ayarlar › Güncellemeler** bölümündeki **İndirme sayfasını aç** düğmesine basınca tarayıcıda açılır. Yeni arşivi ayrı bir klasöre aç, eski klasördeki `userdata/` klasörünü yenisine kopyala; sonra eski klasörü silebilirsin.

### Dosyayı doğrula (SHA-256)

Sürüm sayfasında her dosyanın yanında `sha256:` ile başlayan bir değer ve kopyalama düğmesi bulunur. İndirdiğin dosyanın değerini hesaplayıp bununla karşılaştır; aynı değilse dosyayı açma, yeniden indir. Komutu dosyanın bulunduğu klasörde çalıştır.

Windows (PowerShell):

```powershell
Get-FileHash .\TOUCHLINE27-Setup.exe -Algorithm SHA256
```

Linux:

```sh
sha256sum TOUCHLINE27-linux-x64.tar.gz
```

Çıkan değer, `sha256:` sonrasındaki değerle aynı olmalı; büyük-küçük harf fark etmez. Diğer dosyalar için yalnız dosya adını değiştir.

### Notlar

TOUCHLINE 27 kişisel, ticari olmayan bir hayran projesidir; resmî lisanslı bir ürün değildir ve hiçbir kulüp, lig, federasyon ya da yayıncıyla bağlantısı yoktur. Oyuncu güç değerleri resmî değildir. Kulüp, lig ve yayıncı adları, armaları ve logoları sahiplerinin markalarıdır. 3D oyuncu modelleri: Microsoft Rocketbox Avatar Library (MIT). Forma çizimleri: Wikipedia ve Wikimedia Commons katkıcıları (CC BY-SA). Tüm krediler ve lisanslar: [touchline27.com/krediler](https://touchline27.com/krediler/)

## English

> ### TOUCHLINE 27 · Final whistle
>
> TOUCHLINE 27 was the game I always wanted to make. It started as a small spark and grew into 41 leagues, 736 clubs and a live 3D match engine. It became bigger than I can keep up with on my own.
>
> So I'm stopping here. **The game will no longer be updated or developed.** I may come back to it one day; for now I'm not promising anything.
>
> The website and downloads stay where they are. There will be no new releases or bug fixes.
>
> Thank you to everyone who played and tried it. ⚽
>
> **Burak**

This repository only hosts ready-made packages; it contains no source code. Browser version, nothing to install: **[touchline27.com/oyna](https://touchline27.com/oyna/)** · Website: **[touchline27.com](https://touchline27.com/)**

### Download

Latest version and release notes (TR + EN): **[latest release page](https://github.com/burakkayadev/touchline27-releases/releases/latest)**

| Platform | File | Note |
|---|---|---|
| Windows 10/11, 64-bit | [`TOUCHLINE27-Setup.exe`](https://github.com/burakkayadev/touchline27-releases/releases/latest/download/TOUCHLINE27-Setup.exe) | Installer |
| Linux x64 | [`TOUCHLINE27-linux-x64.tar.gz`](https://github.com/burakkayadev/touchline27-releases/releases/latest/download/TOUCHLINE27-linux-x64.tar.gz) | Archive, no installation needed |
| Android | [`TOUCHLINE27-match-demo-android.apk`](https://github.com/burakkayadev/touchline27-releases/releases/latest/download/TOUCHLINE27-match-demo-android.apk) | 3D match demo only |

On Android, the full game runs in the browser: open [touchline27.com/oyna](https://touchline27.com/oyna/) in Chrome and, if you like, add it to your home screen with *Install app* in the menu. `TOUCHLINE27-Setup.exe.blockmap` and `latest.yml` on the release page are for the game's updater; you don't need to download them.

### Install

**Windows.** Run `TOUCHLINE27-Setup.exe`. You can choose the install folder; a *TOUCHLINE 27* shortcut is added to the desktop and the Start menu. The app is not code-signed, so if Windows SmartScreen shows a warning, choose **More info › Run anyway**. Career saves are kept in your Windows user folder (`%APPDATA%`); updating or uninstalling does not delete them.

**Linux.** Extract the archive and start the game:

```sh
tar -xzf TOUCHLINE27-linux-x64.tar.gz
cd TOUCHLINE27-linux-x64
./bm27
```

Career saves and settings are kept in the `userdata/` folder inside this folder.

### Updates

**Windows.** Shortly after launch, the game checks for a new version by itself and, if there is one, tells you on the main menu. In **Settings › Updates**, choose **Download**, then **Restart and install**. The download is verified before it is installed; your career is saved and the game reopens.

**Linux.** Shortly after launch, the game checks for a new version and, if there is one, tells you on the main menu. The release page does not open by itself: in **Settings › Updates**, choose **Open download page** to open it in your browser. Extract the new archive into a separate folder and copy the `userdata/` folder from the old folder into the new one; then you can delete the old folder.

### Verify your download (SHA-256)

On the release page, every file has a value starting with `sha256:` and a copy button next to it. Compute the value of the file you downloaded and compare the two; if they differ, don't open the file and download it again. Run the command in the folder that contains the file.

Windows (PowerShell):

```powershell
Get-FileHash .\TOUCHLINE27-Setup.exe -Algorithm SHA256
```

Linux:

```sh
sha256sum TOUCHLINE27-linux-x64.tar.gz
```

The output must match the value after `sha256:`; upper or lower case does not matter. For the other files, only change the file name.

### Notes

TOUCHLINE 27 is a personal, non-commercial fan project. It is not an officially licensed product and is not affiliated with any club, league, federation or broadcaster. Player ratings are not official. Club, league and broadcaster names, crests and logos are trademarks of their owners. 3D player models: Microsoft Rocketbox Avatar Library (MIT). Kit drawings: Wikipedia and Wikimedia Commons contributors (CC BY-SA). Full credits and licences (in Turkish): [touchline27.com/krediler](https://touchline27.com/krediler/)
