# OpenChamber v2.8.2: File type icons sprite load fix (#7691)

**Resmi GitHub commit**: [`f47d0e30017a36d8961845b78cb511e7b62880c3`](https://github.com/openchamber/openchamber/commit/f47d0e30017a36d8961845b78cb511e7b62880c3) \\

**Yayın tarihi**: 29 Kasım 2026 (UTC+03) \\

**Etiket**: `v2.8.2`


## Değişiklik Özeti

Dosya ikonları sprite'ının sayfa ayrıldıktan sonra yüklendiğinde hata vermemesi için mount işlemi iptal edilmiştir.

### Sorun

Icon sprite, dinamik import üzerinden yükleniyor. Sayeba veya test ortamı, resolved olmadan önce yıkıldığında (closed window, finished test), callback pending symbol'ları artık yok olan document içine mount ediyordu ve ReferenceError fırlatıyordu; CI'nin tests job'u MultiFileDiffEntry.vitest.tsx'den bu yüzden başarısız oluyordu.

### Çözüm

Callback artık yüklü index'i tutuyor ve document var olduğu sürece sadece mount ediyor. Sayfa/document yoksa sprite hiçbir şey mount etmiyor ve hata fırlatmıyor.

### Düzeltme

- `// A page torn down while the sprite still loads (a closed window, a finished test) has no document to mount into.` — sprite henüz yüklenmeden önce first çalışan koruyucu test eklendi
- `if (!hasDocument()) return;` guard added before mounting pending symbols
- Pending symbols cleared after mount

### Dosyalar

- `packages/ui/src/lib/fileTypeIcons.test.ts` (14 satır test eklendi)
- `packages/ui/src/lib/fileTypeIcons.ts` (1 satır guard eklendi)


## Teknik Detaylar

Yazar: `Bohdan Triapitsyn <artmore@protonmail.com>` \\

Tarih: `2026-11-29T23:35:58Z` \\

Doğrulama: unsigned (PGP imzası yok) \\

Test: new fileTypeIcons test fails without the check and passes with it. \\

Commit SHA: `f47d0e30017a36d8961845b78cb511e7b62880c3` \\

### Girişim

Sprite dynamic import'un callback'i, sayfa yıkılmadan önce document kontrolü ekleyerek düzeltilerek, document yoksa mount yapmadan hata almaktan kaçınıldı. Aynı şekilde test de sayfa kapatıldığında hata almadan geçerli olduğunu doğruluyor.
