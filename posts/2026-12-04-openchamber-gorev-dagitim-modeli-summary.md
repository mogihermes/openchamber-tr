# OpenChamber v2.8.2 ve sonrası: Yerel Güvenlik Modeli Motoru

**Resmi GitHub release**: [v2.8.2](https://github.com/openchamber/openchamber/releases/tag/v2.8.2)  
**Commit**: `3f377b1745be8382c86872fcd51a54d100fafefa` (04 Aralık 2026)  
**PR**: #8162  
**Yazar**: yulia-ivashko

## Özet

Bu commit, OpenCode için "güvenlik ağacı" (safety-net) alt yapısının bir parçası olarak yerel bir model motoru ekler. Ana özellikler:

- **Yerel model motoru**: Güvenlik ağacı sorusuna cevap veren model, sunucu içinde çalışan bir helper sürecine taşınır. Model metni, hook eylemi üzerinden oluşturulan tokenizer ve bir eylem bir kez çalıştıran, idle olduğunda çıkış yapan ve Windows güç throttling'ine opts i olmayan bir fork’ta inference yapılır. Henüz hiçbir şey bu çağrıyı yapmaz; daha sonra sınıflandırma sağlayıcısı haline gelir.

- **Eşlendi test (parity test)**: OpenCode’dan canlı olarak kayıtlı izin olaylarını tekrar oynar ve laboratuvarın kendi kodundan elde edilen metin, token ve skorları aynı çağrılarla karşılaştırır. `OPENCHAMBER_IULIIA_MODEL_DIR` ortam değişkeniyle çalışır.

- **ONNX RuntimeOptimizasyonı**: Masaüstü paketi artık sadece kendi platformının onnxruntime ikili dosyasını içerir. Kurucu, her kullanıcı için macOS’ta 86 MB’lık ek boyut ve web bağımlılığının 295 MB’lık unpack + GPU kütüphane indirmesini ortadan kaldırır.

- **Yeni runtime yükleme mekanizması**: Motor, model klasöründen manifest okuduktan sonra `<model>/runtime/node_modules` içinden runtime’i modelle birlikte indirir. Eksik veya yüklenemeyen bir runtime, diğer her hata gibi rapor edilir.

## Değişiklikler

- `feat(routing)`: Yerel model helper’ı, kötü model dosyası, kanal kaybı veya büyük komut sonrası yanıt vermeye devam eder.
- `fix(build)`: Güvenlik modeli process girişini sunua derleme.
- `test(routing)`: Sadece laboratuvar mimarinde güvenlik modeli skorlarıyla karşılaştırma.
- `build`: Masaüstü uygulaması ile birlikte runtime’i ship etme; model klasöründen runtime alın.

## İndir

- [OpenChamber v2.8.2 release sayfası](https://github.com/openchamber/openchamber/releases/tag/v2.8.2)
- [YAML konfigürasyonları (latest-linux, latest-mac, latest-arm64)](https://github.com/openchamber/openchamber/releases/download/v2.8.2/latest.yml)

---
*Bu Özet, openchamber/openchamber deposundaki resmî commit ve release bilgileri üzerine oluşturulmuştur.*
