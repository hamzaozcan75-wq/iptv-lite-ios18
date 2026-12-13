# IPTV Lite Modern

iOS 18 ve üzeri iPhone/iPad için IPTV oynatıcı. Uygulama M3U ve Xtream hesaplarıyla çalışır; AVPlayer ve dahili MobileVLCKit yedek motorunu kullanır.

- Bundle ID: `com.hamzaozcan.iptvlite`
- Sürüm: `1.1.5 (7)`
- Minimum iOS: 18.0
- YouTube sekmesi içermez.

## Kaynak yapısı

- `IPTVLite/`: Uygulamanın derlenen Swift kaynakları ve varlıkları
- `IPTVLiteModern/`: iOS 18 uygulama plist'i ve açılış ekranı
- `project.yml`: XcodeGen target ve scheme tanımı
- `Podfile`: MobileVLCKit 3.7.5 bağımlılığı
- `.github/workflows/build-ipa.yml`: unsigned IPA derlemesi
- `archive/`: Kullanılmayan eski kaynaklar, belgeler ve yerel derleme çıktıları

## macOS'ta derleme

```sh
brew install xcodegen cocoapods
xcodegen generate --spec project.yml
pod install
xcodebuild -workspace IPTVLiteModern.xcworkspace \
  -scheme IPTVLiteModern -configuration Release \
  -sdk iphoneos -destination 'generic/platform=iOS' \
  CODE_SIGNING_ALLOWED=NO build
```

GitHub Actions, `main` dalına push edildiğinde veya `workflow_dispatch` ile aynı derlemeyi çalıştırır. Başarılı çalışmanın `IPTVLiteModern-unsigned-ipa` artifact'ini Actions sayfasından indirebilirsiniz. IPA, Sideloadly gibi bir araçla ayrıca imzalanmalıdır.

Kurulum adımları için [güncel iOS kurulum rehberine](docs/KURULUM-GUNCEL-IOS.md) bakın.
