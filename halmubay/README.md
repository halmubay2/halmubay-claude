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

Reading tools run directly. Restarting a process, editing or deleting a file, or changing a DNS record are separate tools that Claude asks you to approve. Risky actions also need a one-time Halmubay confirmation code. Each server owner sets the allowed folders, commands and services in a file on that server, and anything outside it is refused.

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

Okuma araçları doğrudan çalışır. Yeniden başlatma, dosya düzenleme, silme ve DNS değişikliği için Claude onayınızı ister. Riskli işlemlerde ayrıca tek kullanımlık Halmubay onay kodu gerekir. İzin verilen klasörleri, komutları ve hizmetleri sunucu sahibi belirler; bunların dışı reddedilir.

## Verileriniz nereye gider?

- Eklentide yalnızca metin dosyaları ve bir logo vardır. Bilgisayarınızda kod çalıştırmaz, şifre ya da anahtar taşımaz.
- Siz sorunca komut çıktısı, günlük ya da dosya içeriği sunucunuzdan Halmubay merkezi üzerinden Claude'a gider. Merkez bu içeriği saklamaz.
- Merkez hesap bilgilerinizi, sunucu listenizi ve işlem kaydını tutar: araç adı, sunucu, zaman, sonuç, süre ve IP adresi.
- Cloudflare ya da cPanel bağlarsanız merkez sizin adınıza bu hizmetlere de bağlanır.

Gizlilik politikası: https://halmubay.com.tr/yasal/gizlilik
