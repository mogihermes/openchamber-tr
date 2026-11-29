# OpenChamber v2.8.1: Lead mark before title in phone session rows (#7690)

**Resmi GitHub commit**: [`c3032207bd4c0582c39a42e066844a31bd76cdc5`](https://github.com/openchamber/openchamber/commit/c3032207bd4c0582c39a42e066844a31bd76cdc5) \
**Yayın tarihi**: 28 Kasım 2026 (UTC+03) \
**Etiket**: `v2.8.1`

## Değişiklik Özeti

Telefon oturum satırlarında lead markı artık başlıktan önce rendered edilir, aynı şekilde masaüstü ve detay satırlarıyla tutarlı bir görüntü sağlar.

### Sorun

Telefonun session row'ı lead markı başlığın sonuna (trailing marks arasında) render ediyordu, mientras ki masaüstü tek satırlı ve detaylı satırlar yan başına (before the title) markı render ediyordu. Session sekmeside aynı yan-bası davranışı vardı.

### Çözüm

MobileSessionRow, hem one-line hem de detailed layout'larda lead markı başlığın içinde render ediliyor, ekstra negatif end margin sayesinde başlıktan önce konumlanıyor.

### Düzeltme

- Lead markı artık başlığın satırının başında, title'ın önceki elemanı olarak görünüyor
- Hem one-line hem de detailed layouts'da tutarlı davranış
- Mark against the title konumlandırılıyor, row'ın wider gap'tan rather than

### Dosyalar

- `packages/ui/src/apps/mobileSidebar/MobileSessionRow.tsx` (3 satır değişim, className adjusted)
- `packages/ui/src/apps/mobileSidebar/MobileSessionRow.test.tsx` (11 satır test eklendi)

## Teknik Detaylar

Yazar: `Bohdan Triapitsyn <artmore@protonmail.com>` \
Tarih: `2026-11-28T15:35:18Z` \
Commit SHA: `c3032207bd4c0582c39a42e066844a31bd76cdc5` \
Doğrulama: unsigned (PGP imzası yok) \
Test: new MobileSessionRow case pinning the mark before the title in both layouts, check:changed, full packages/ui suite

### Girişim

Lead marker'ın `className``'ına `-me-1` sınıfı eklenerek, title'ın sol tarafına kaydırılarak satır başına yerleştirildi. Mark, başlığın yanındaki daha geniş gap yerine title'ın hemen önüne sabitlendi.
