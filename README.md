<p align="center">
  <img src="resources/taxcode/readme-banner.png" alt="TaxCode ve mavi ejderha amblemi" width="920">
</p>

# TaxCode

TaxCode, Taxperia’nın Code - OSS tabanlı Windows x64 kod editörüdür. Üç kurulum seçeneğinde de editör telemetrisi ürün düzeyinde kapalıdır.

[Windows x64 için TaxCode’u indir](https://github.com/Taxperia/TaxCode/releases/latest) · [Tüm sürümler](https://github.com/Taxperia/TaxCode/releases)

## Hangi sürümü indirmeliyim?

| Sürüm | Kurulum dosyası | Özellikler |
| --- | --- | --- |
| **TaxCode Pluginli** | `TaxCode-*-Plugins-UserSetup-x64.exe` | Open VSX galerisi, harici eklenti desteği ve yerleşik dil, Git ve hata ayıklama eklentileri. |
| **TaxCode Pluginsiz** | `TaxCode-*-NoExtensions-UserSetup-x64.exe` | Uzantı çalıştırıcısı ve hesap arayüzü kapalı. Yerleşik TaxCode temaları kullanılabilir. |
| **TaxCode Lite / VDS** | `TaxCode-*-LowMemory-UserSetup-x64.exe` | Pluginsiz profil, kapalı donanım hızlandırma ve düşük bellek kullanımı için yapılandırılmış V8 heap sınırı. |

Profiller ayrı kullanıcı verisi klasörleri kullanır ve aynı Windows bilgisayarına yan yana kurulabilir. TaxCode Purple, TaxCode GitHub Dark ve TaxCode GitHub Light temaları her profilde yerleşiktir.

Lite profilinde varsayılan V8 heap sınırı 512 MB’tır. Komut Paleti’ndeki **TaxCode: Set RAM Limit** komutuyla 256, 512, 768 veya 1024 MB seçebilirsin. Seçim yeniden başlatıldıktan sonra uygulanır ve V8 JavaScript heap alanını sınırlar.

## Güncellemeler

**Help → Check for Updates…** komutu GitHub Releases üzerinden kurulu profil için güncelleme arar. TaxCode, indirilen kurulum dosyasını çalıştırmadan önce sürümün `taxcode-update.json` manifestindeki SHA-256 özetiyle doğrular.

## Kaynaktan derleme

Node.js sürümü [`.nvmrc`](.nvmrc) dosyasında, pnpm sürümü [`package.json`](package.json) içindeki `packageManager` alanında belirtilir. Windows x64 derlemesi için Visual Studio C++ derleme araçları ile x64/x86 Spectre kitaplıkları gerekir. Ardından aşağıdaki komutları çalıştır.

```powershell
corepack pnpm install --frozen-lockfile
corepack pnpm run taxcode:check-profiles
corepack pnpm run taxcode:setup:all
```

Üç kurulum dosyası ve güncelleme manifesti `.build/taxcode/installers` dizinine yazılır. Profil ayarları ve paketleme ayrıntıları için [TaxCode derleme rehberine](TAXCODE-BUILD-AND-BRANDING.md) bakabilirsin.

## Katkı ve lisans

Hata bildirimleri ve özellik önerileri için [TaxCode Issues](https://github.com/Taxperia/TaxCode/issues), katkı yönergeleri için [CONTRIBUTING.md](CONTRIBUTING.md).

TaxCode, Microsoft ve açık kaynak topluluğunun geliştirdiği [Code - OSS](https://github.com/microsoft/vscode) üzerine kuruludur. Kaynak kodu [MIT lisansı](LICENSE.txt) ile dağıtılır.
