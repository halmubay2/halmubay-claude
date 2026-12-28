# Halmubay

Manage your own Linux, macOS and Windows servers by chatting with Claude. Ask what is wrong, read the logs, and approve the fix.

(Türkçe açıklama aşağıda.)

## What you get

- **The Halmubay connector**, a remote MCP server at `https://halmubay.com.tr/mcp/claude`. You sign in with your own Halmubay account.
- **A server management skill** that teaches Claude to check first, name the server, and ask before changing anything.
- **Two commands:** `/halmubay:durum` shows the status of all your servers. `/halmubay:teshis` diagnoses one server and only reads.

## What you need

A Halmubay account and the Halmubay agent on each server you want to manage. The free plan covers one server. Shared hosting (cPanel) and Cloudflare accounts can be connected without an agent. Setup guide: https://halmubay.com.tr/docs/claude

In Claude Code, install it with `/plugin install halmubay --marketplace halmubay2/halmubay-claude`.

## Try asking

- "Show the status of all my servers"
- "Why is my site slow?"
- "Read the last errors of the api process and suggest a fix"
- "Is there enough disk space on web-1?"

## What it can change

Reading tools run directly. These tools act in your name, and Claude asks you to approve them:

- **Send:** a short e-mail to your own account address (`hm_eposta_gonder`) or a notification to the channels you turned on, Telegram or e-mail (`hm_bildirim`). They cannot write to anyone else.
- **Delete:** move files and folders to the Halmubay recycle bin, delete a backup, remove a pm2 process from its list, clear pm2 logs.
- **Write:** create, edit, overwrite, upload, move and copy files. Create a backup or restore one over a folder.
- **Change access:** file permissions (chmod) and file owner (chown). Create a one-time code to add a new server to your account.
- **Run:** start, stop, restart or reload pm2 processes and system services, and enable or disable services.
- **Only if you connect these accounts:** add, change or delete Cloudflare DNS records. In cPanel, manage DNS, subdomains, e-mail accounts, files, databases, SSL and backups.

It cannot make payments. Risky actions such as stop, restart, delete, chmod, chown and restore also need a one-time Halmubay confirmation code. Each server owner sets the allowed folders, commands and services in a file on that server, and anything outside it is refused.

## Where your data goes

- The plugin contains only text files and a logo. It runs no code on your computer and holds no passwords or keys.
- When you ask something, the command output, logs or file contents travel from the agent on your server through the Halmubay hub (https://halmubay.com.tr) to Claude. The hub does not store this content.
- The hub keeps your account details, your server list and an activity log: tool name, server, time, result, duration and IP address.
- If you connect Cloudflare or cPanel, the hub also contacts those services for you.

Privacy policy: https://halmubay.com.tr/yasal/gizlilik

---

# Halmubay (Türkçe)

Kendi Linux, macOS ve Windows sunucularınızı Claude ile konuşarak yönetin. Sorunu sorun, günlükleri okutun, düzeltmeyi onaylayın.

## Neler gelir?

- **Halmubay bağlayıcısı:** `https://halmubay.com.tr/mcp/claude`. Kendi Halmubay hesabınızla giriş yaparsınız.
- **Sunucu yönetimi becerisi:** Claude önce bakar, sunucunun adını söyler, değiştirmeden önce sorar.
- **İki komut:** `/halmubay:durum` tüm sunucuların durumunu gösterir. `/halmubay:teshis` bir sunucuyu inceler ve yalnızca okur.

## Ne gerekir?

Bir Halmubay hesabı ve yöneteceğiniz her sunucuda Halmubay ajanı. Ücretsiz planda bir sunucu vardır. cPanel ve Cloudflare hesapları ajan olmadan bağlanabilir. Kılavuz: https://halmubay.com.tr/belgeler/claude

## Neyi değiştirebilir?

Okuma araçları doğrudan çalışır. Şu araçlar sizin adınıza işlem yapar ve Claude onayınızı ister:

- **Gönderir:** yalnızca kendi hesap adresinize kısa e-posta ya da açtığınız kanallara (Telegram, e-posta) bildirim. Başka kimseye yazamaz.
- **Siler:** dosya ve klasörü Halmubay çöp kutusuna taşır, yedek siler, pm2 sürecini listeden kaldırır, pm2 günlüklerini temizler.
- **Yazar:** dosya oluşturur, düzenler, üzerine yazar, yükler, taşır, kopyalar. Yedek alır ya da bir klasöre geri yükler.
- **Erişimi değiştirir:** dosya izni (chmod) ve sahibi (chown). Hesabınıza yeni sunucu eklemek için tek kullanımlık kod üretir.
- **Çalıştırır:** pm2 süreçlerini ve sistem hizmetlerini başlatır, durdurur, yeniden başlatır; hizmetleri açılışta etkinleştirir ya da kapatır.
- **Yalnızca bu hesapları bağlarsanız:** Cloudflare DNS kaydı ekler, değiştirir, siler. cPanel'de DNS, alt alan adı, e-posta hesabı, dosya, veritabanı, SSL ve yedekleri yönetir.

Ödeme yapamaz. Durdurma, yeniden başlatma, silme, chmod, chown ve geri yükleme gibi riskli işlemlerde ayrıca tek kullanımlık Halmubay onay kodu gerekir. İzin verilen klasörleri, komutları ve hizmetleri sunucu sahibi belirler; bunların dışı reddedilir.

## Verileriniz nereye gider?

- Eklentide yalnızca metin dosyaları ve bir logo vardır. Bilgisayarınızda kod çalıştırmaz, şifre ya da anahtar taşımaz.
- Siz sorunca komut çıktısı, günlük ya da dosya içeriği sunucunuzdan Halmubay merkezi üzerinden Claude'a gider. Merkez bu içeriği saklamaz.
- Merkez hesap bilgilerinizi, sunucu listenizi ve işlem kaydını tutar: araç adı, sunucu, zaman, sonuç, süre ve IP adresi.
- Cloudflare ya da cPanel bağlarsanız merkez sizin adınıza bu hizmetlere de bağlanır.

Gizlilik politikası: https://halmubay.com.tr/yasal/gizlilik
