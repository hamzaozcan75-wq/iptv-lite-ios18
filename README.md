# IPTV Lite Modern — iOS 18+ (iPhone + iPad)

Bu depo, **IPTV Lite** uygulamasının **iOS 18** hedefinin kaynaklarıdır. iPhone ve iPad'de çalışır; iOS 12 sürümüyle **aynı Swift kaynaklarını** kullanır, yalnızca deployment target, Info.plist, launch screen ve `MODERN` derleme koşulu farklıdır.

- Paket kimliği: `com.hamzaozcan.iptvlite`
- Sürüm: `1.1.5 (7)`
- Minimum iOS: **18.0**, iPhone + iPad
- Fark: 60.000 öğelik liste sınırı yok; iPhone'da kategori sütunu "Kategoriler" çekmecesine dönüşür.

## Köken

Ana `iptv-lite` projesindeki `IPTVLite/` (ortak Swift kaynakları) + `IPTVLiteModern/` (modern Info.plist + launch screen) klasörlerinden ayrıştırılmıştır. Ana projede bu hedef `IPTV Lite Modern` olarak geçer; `project.yml` ve `Podfile` bu tek hedefe göre uyarlanmıştır.

## Yapı

```
.
├─ project.yml              # XcodeGen tanımı (yalnızca IPTVLiteModern hedefi, iOS 18)
├─ Podfile                  # MobileVLCKit bağımlılığı
├─ IPTVLite/                # Ortak Swift kaynakları (iOS 12 hedefiyle aynı)
├─ IPTVLiteModern/          # Modern Info.plist + LaunchScreenModern.storyboard
└─ docs/                    # Ana projeden alınan kurulum/yükseltme belgeleri
```

## Derleme (macOS)

```bash
brew install xcodegen cocoapods
xcodegen generate --spec project.yml
pod install
open IPTV.xcworkspace
```

Xcode'da **IPTV Lite Modern** (target `IPTVLiteModern`) seçip çalıştırın.

## Not

iOS 12'li iPad Air bu sürümü çalıştıramaz; o cihazda iOS 12 deposu (`IPTVLite-iOS12`) kullanılmalıdır. iki sürüm aynı paket kimliğini kullandığı için aynı cihazda hesaplar korunarak üstüne kurulabilir.

© 2026 Hamza Özcan — Ayrıntılar: `docs/README-iptv-lite.md`, `docs/KURULUM-GUNCEL-IOS.md`, `docs/UPGRADE-RECOMMENDATION-IOS18.md`.
