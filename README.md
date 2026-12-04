# OpenChamber Türkçe

[![Sürüm](https://img.shields.io/github/v/release/openchamber/openchamber?label=resmi%20sürüm)](https://github.com/openchamber/openchamber/releases/latest)
[![Lisans: MIT](https://img.shields.io/badge/lisans-MIT-green.svg)](LICENSE)

OpenChamber, yapay zekâ destekli kodlama çalışmalarını masaüstü, web, VS Code ve mobilde başlatmak, takip etmek ve incelemek için açık kaynaklı bir çalışma alanıdır.

Bu depo, [openchamber/openchamber](https://github.com/openchamber/openchamber) projesinin MIT lisanslı fork'udur. Türkçe arayüz varsayılan olarak açılır. Dil ayarlardan değiştirilebilir.

## Kurulum

Resmî masaüstü sürümlerini [OpenChamber yayınlarından](https://github.com/openchamber/openchamber/releases/latest) indirebilirsiniz.

Web/PWA ve CLI kurulumu için Node.js 24.14+ gerekir:

```bash
curl -fsSL https://raw.githubusercontent.com/openchamber/openchamber/main/scripts/install.sh | bash
openchamber --ui-password guclu-bir-parola-belirleyin
```

Yaygın komutlar:

```bash
openchamber status
openchamber connect-url --qr
openchamber logs
openchamber update
```

OpenChamber varsayılan olarak yalnızca localhost üzerinde dinler. Güvendiğiniz bir ağda değilseniz `--lan` kullanmayın. Tarayıcı erişimi için `--ui-password` belirleyin.

## Türkçe güncellemeler

Resmî sürümlerin Türkçe özetleri [posts](posts) dizininde bulunur. Özetler resmî yayın notuna bağlanır. Kaynak değişmezse yeni yazı veya boş commit oluşturulmaz.

- [2026-11-24: OpenChamber git panel vokabülü güncellmesi](posts/2026-11-24-openchamber-git-panel-vocabulary-guncellemesi-summary.md)
- [2026-11-23: OpenCode sunucu pin kontrolü düzeltmesi](posts/2026-11-23-openchamber-opencode-pin-check-duzeltmesi-summary.md)
- [2026-11-15: OpenChamber release rerun npm atlama](posts/2026-11-15-openchamber-release-rerun-skip-npm-summary.md)
- [2026-11-15: OpenChamber in-house etiketleri](posts/2026-11-15-openchamber-in-house-summary.md)
- [2026-11-18: OpenChamber opencode CLI retired check düzeltmesi](posts/2026-11-18-openchamber-opencode-cli-duzeltmesi-summary.md)
- [2026-11-19: OpenChamber v2.7.3](posts/2026-11-19-openchamber-v2-7-3-summary.md)
- [2026-11-22: OpenChamber v2.8.0](posts/2026-11-22-openchamber-v2-8-0-summary.md)
- [2026-11-23: OpenCode sunucu pin kontrolü düzeltmesi](posts/2026-11-23-openchamber-opencode-pin-check-duzeltmesi-summary.md)
- [2026-11-25: OpenChamber integration sessions fix](posts/2026-11-25-openchamber-integration-sessions-fix-summary.md)
- [2026-11-27: OpenChamber file save fix](posts/2026-11-27-openchamber-file-save-fix-summary.md)
- [2026-11-28: OpenChamber lead mark before title in phone session rows](posts/2026-11-28-openchamber-lead-mark-before-title-summary.md)
- [2026-11-29: OpenChamber file type icons sprite load fix](posts/2026-11-29-openchamber-file-type-icons-summary.md)
- [2026-12-04: OpenChamber görev dağıtım modeli motoru](posts/2026-12-04-openchamber-gorev-dagitim-modeli-summary.md)
- [2026-12-02: OpenChamber worker being reaped as exited fix](posts/2026-12-02-openchamber-worker-reap-exit-fix-summary.md)
- [2026-11-27: OpenChamber concurrent save order fix](posts/2026-11-27-openchamber-concurrent-saves-summary.md)
- [2026-11-25: OpenChamber reasoning blocks summary](posts/2026-11-25-openchamber-reasoning-blocks-summary.md)
- [2026-11-14: OpenChamber built-in timer for waits](posts/2026-11-14-openchamber-wait-timer-summary.md)
- [2026-11-11: OpenChamber Markdown önizleme Öğe Listesi](posts/2026-11-11-openchamber-outline-preview-summary.md)
- [2026-11-09: OpenChamber tools hints folded into summaries](posts/2026-11-09-openchamber-tools-hints-summary.md)
- [2026-11-09: OpenChamber PATH düzeltmesi](posts/2026-11-09-openchamber-path-fix-summary.md)
- [2026-11-08: OpenChamber v2.7.0](posts/2026-11-08-openchamber-v2-7-0-summary.md)
- [2026-11-07: OpenChamber triage PR finish](posts/2026-11-07-openchamber-triage-pr-finish-summary.md)
- [2026-11-05: OpenChamber worktree teardown fix](posts/2026-11-05-openchamber-worktree-teardown-fix-summary.md)
- [2026-11-04: OpenChamber shortcuts commit](posts/2026-11-04-openchamber-shortcuts-commit-summary.md)
- [2026-11-04: OpenChamber v2.6.1](posts/2026-11-04-openchamber-v2-6-1-summary.md)
- [2026-11-04: OpenChamber v2.6.1 release](posts/2026-11-04-openchamber-v2-6-1-summary.md)
- [2026-11-02: OpenChamber v2.6.0](posts/2026-11-02-openchamber-v2-6-0-summary.md)
- [2026-11-02: OpenChamber v2.6.0 commit güncellemesi - retry ve Git transfer politikaları](posts/2026-11-02-openchamber-v2-6-0-summary.md)
- [2026-10-30: OpenChamber canary mobil uygulamalar ve release notes](posts/2026-10-30-openchamber-canary-mobile-release-notes.md)
- [2026-10-29: OpenChamber small-model Zen düzeltmesi](posts/2026-10-29-openchamber-small-model-zen-fix.md)
- [2026-10-28: OpenChamber v2.5.3](posts/2026-10-28-openchamber-v2-5-3-summary.md)
- [2026-10-26: OpenChamber v2.5.2](posts/2026-10-26-openchamber-v2-5-2-summary.md)
- [2026-10-25: Sürükleme ile satır numarası düzeltmesi](posts/2026-10-25-openchamber-line-drag-fix.md)
- [2026-10-24: pnpm-store yollarını tespit düzeltmesi](posts/2026-10-24-openchamber-pnpm-store-detection.md)
- [2026-10-22: Server testleri geliştirici veri klasöründen izole edilmesi](posts/2026-10-22-openchamber-test-data-directory-isolation.md)
- [2026-10-21: GitLab SSH klon ana bilgisayarı farklı olduğunda merge request'ler yükleniyor](posts/2026-10-21-openchamber-gitlab-ssh-clone-host.md)
- [2026-10-19: OpenChamber v2.5.0](posts/2026-10-19-openchamber-v2-5-0.md)
- [2026-10-19: Sohbet klasörleri aynı sunucudaki cihazlar arasında eşitleniyor](posts/2026-10-19-openchamber-shared-chat-folders.md)
- [2026-10-18: Small Model üretim süresi istem boyutuna göre uzuyor](posts/2026-10-18-openchamber-small-model-prompt-deadline.md)
- [2026-10-17: OpenChamber v2.4.0](posts/2026-10-17-openchamber-v2-4-0.md)
- [2026-10-16: Agent sayfada seçim isteyebiliyor](posts/2026-10-16-openchamber-page-answer.md)
- [2026-10-14: OpenChamber v2.3.3](posts/2026-10-14-openchamber-v2-3-3.md)
- [2026-10-14: Entegrasyon kataloğu eklendi](posts/2026-10-14-openchamber-integrations-catalog.md)
- [2026-10-14: OpenChamber v2.3.2](posts/2026-10-14-openchamber-v2-3-2.md)
- [2026-10-12: Arşivlenmiş sohbetler gönderimden sonra geri açılıyor](posts/2026-10-12-openchamber-archived-sessions-restore.md)
- [2026-10-08: OpenChamber v2.2.0](posts/2026-10-08-openchamber-v2-2-0.md)

## Kaynak ve lisans

- Asıl proje: [openchamber/openchamber](https://github.com/openchamber/openchamber)
- Resmî sürümler: [OpenChamber Releases](https://github.com/openchamber/openchamber/releases)
- Lisans: [MIT](LICENSE)

Bu depo OpenChamber ekibiyle bağlantılı değildir. Ürün davranışı ve güvenlik duyuruları için resmî depo esas alınır.