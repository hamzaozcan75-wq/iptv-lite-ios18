# IPTV Lite Modern kurulumu

Bu rehber iOS 18 ve üzeri iPhone/iPad içindir. Bu depo yalnızca `IPTVLiteModern` uygulamasını üretir.

## IPA'yı edinme

1. GitHub deposunda **Actions → Build unsigned IPA** iş akışını açın.
2. `main` dalındaki başarılı çalışmayı seçin.
3. **Artifacts** altından `IPTVLiteModern-unsigned-ipa` dosyasını indirin.
4. ZIP içindeki `IPTVLiteModern-unsigned.ipa` dosyasını Sideloadly'ye verip Apple ID ile imzalayarak cihaza yükleyin.

## Gerekenler

- iOS 18 veya üzeri iPhone/iPad
- Windows 10/11 veya macOS bilgisayar
- USB veri kablosu ve Apple cihaz sürücüleri
- Sideloadly ve Apple ID

Sideloadly kurulumunu tamamlayıp cihazda **Ayarlar → Genel → VPN ve Aygıt Yönetimi** bölümünden geliştirici profilini güvenilir olarak işaretleyin. Ücretsiz Apple ID ile imzalanan uygulamaların imzası genellikle 7 gün sonra yenilenmelidir.

## Kullanım

1. Uygulamayı açıp **Hesaplar** bölümünden kendi M3U veya Xtream hesabınızı ekleyin.
2. Hesabı açarak Canlı, Film veya Dizi içeriğini seçin.
3. Katalog ilk açılışta indirilir ve yerel önbelleğe alınır. Sonraki güncellemeleri **Güncelle** düğmesiyle başlatın.
4. **Kitaplık** bölümünde favorilerinizi ve izlemeye devam ettiğiniz içerikleri bulun.

Uygulama iOS 12 cihazlarını ve YouTube sekmesini içermez. Oynatıcı AVPlayer'ı kullanır; desteklenmeyen biçimlerde dahili MobileVLCKit yedek motoruna geçer.
