# OpenChamber v2.8.2: Worker being reaped as exited fix (#8071)

**Resmi GitHub commit**: [`dec09c332bee91884bd916e655802fd9f8962f62`](https://github.com/openchamber/openchamber/commit/dec09c332bee91884bd916e655802fd9f8962f62)

**Yayın tarihi**: 02 Aralık 2026 (UTC+03)

**Etiket**: `v2.8.2`

## Değişiklik Özeti

İşçi süreçín reaped (tüketildi) olarak sayılırken hata alınmamasını sağlamak için OpenCode çalışma süreci durum kontrolü düzeltilmiştir.

### Sorun

`/proc/<pid>/stat` Linux identitäts okuyucusu ve macOS probası, bir işlemin yaşam döngüsü testinde sadece "Z" (dead/exited) durumunu saydı. Ana süreç işleminin cascade'si sırasında anlık bir an durağan (state X) olduğunda, hâlâ canlı görünen bir çalışan işçi durdurulmaya çalıştığında "Could not stop the surviving OpenCode process" hatası veriliyordu. CI'da farklı binary, binary wrapper ve doğumsal bilgi okunamayışı nedeniyle Darwin healing case'leri rastgele olarak başarısız oluyordu.

### Çözüm

Worker'ın reaped olarak sayılıp sayılmayacağı `/proc/<pid>/stat`'daki anlık state X durumu göz ardı ederek, sürecin gerçek exited durumuna göre değerlendirilmesi sağlanmıştır. Linux web ve desktop ve macOS Electron, OpenChamber sürümü, launch dosyaları, OpenCode sürümü, çalışma dizini, Generated config ve Settings ortamı, ve callback adresi aynı corresponding dayanırken onu yeniden kullanır. AppArchive'ın kimliği remontlar arasında korunur. Yeniowner, worker'ın izlenen config dosyasını orijinal örnek dizinine yazmaya devam ve orijinal callback token'ı aynı listener üzerinde kullanır. Her recoverable launch benzersiz bir dizin sahiptir; aşırı PIDs dosyaları üzerine yazılmaz.

### Düzeltme

- `/proc/<pid>/stat` state X anlık durumu sayılmaz, sadece Z (exited) sayılır
- macOS probe errors never surface captured output; startup leaves worker running if env withheld
- Shebang launcher can `exec` a different binary; launch-file fingerprint, process birth and authenticated listener still have to match
- Registry lock is advisory `flock` helper
- Each recoverable launch has a unique directory so reused owner PID cannot overwrite files during verification

### Değişen Dosyalar

- `packages/web/server/lib/opencode/DOCUMENTATION.md` (1 satır değiştirildi)
- `packages/web/server/lib/opencode/lifecycle-process.test.js` (5 satır eklendi, 3 satır silindi)
- `packages/web/server/lib/opencode/linux-managed-process.ts` (3 satır eklendi, 1 satır silindi)

### Teknik Detaylar

Yazar: `𝖎𝖚𝖑𝖎𝖎𝖆 <yulia.ivashko@gmail.com>`

Tarih: `2026-12-02T20:58:22Z`

Doğrulama: valid (PGP imzası var)

Test: lifecycle test artık worker being reaped as exited durumunu doğru olarak sayar ve stop hatası verir.

Commit SHA: `dec09c332bee91884bd916e655802fd9f8962f62`

### Girişim

`/proc/<pid>/stat` shows state X for a moment while the parent reaps a process. The Linux identity reader and the macOS probe fake in the lifecycle test counted only Z as exited, so a worker that had just been stopped read as alive on the final check and the stop threw "Could not stop the surviving OpenCode process". In CI that failed the darwin recovery cases (different binary, binary wrapper, unreadable birth after probe) at random.
