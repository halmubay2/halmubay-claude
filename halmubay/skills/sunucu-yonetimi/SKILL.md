---
name: sunucu-yonetimi
description: Use when the user wants to check, diagnose, fix or change one of their servers, websites, apps, pm2 processes, system services, Docker containers, files, backups, DNS records or cPanel shared hosting (email accounts, databases, SSL, cron) through Halmubay — for example "my site is down", "why is the server slow", "restart the api", "switch to web-1", "show disk usage on all servers", "sunucum yavaş", "siteyi yeniden başlat", "oyun sunucusuna geç", "cPanel'de info@ adresi aç".
---

# Halmubay ile güvenli sunucu yönetimi / Safe server management with Halmubay

Halmubay connector tools all start with `hm_`. They run on the user's own servers through the Halmubay agent, which enforces each server's own allowlist. Reply in the user's language (Turkish or English).

## 1. Know which server
- Call `hm_sunucular` first if you don't know the user's servers. Every tool takes an optional `sunucu` (server name); without it the active server is used.
- When the user names a server ("web-1", "oyun sunucusu"), pass it as `sunucu` or switch with `hm_sunucu_sec`. If two servers could match, ask which one.
- For several servers at once use `hm_filo_durum` (status card) and `hm_filo_incele` (same read-only command on many servers).

## 2. Read before you change
- Diagnose with read-only tools: `hm_durum`, `hm_incele`, `hm_pm2_liste`, `hm_pm2_log`, `hm_dosya_oku`, `hm_dosya_ara`, `hm_teshis`, `hm_guvenlik_tarama`.
- Explain the cause in a few sentences with the evidence (the log line, the number), then propose the fix.

## 3. Changes need the user's explicit yes
- Before any change, say what will change and on WHICH SERVER (by name).
- Some actions return `onay_gerekli` with a confirmation code. Show the user the action, the server name and the code exactly as returned, and wait. Call `hm_onayla` only after the user clearly approves that exact action; never approve on their behalf and never reuse a code for a different action.
- For file edits, `hm_dosya_duzenle` backs up, shows a diff and validates syntax. Show the diff summary.
- If a tool refuses an action, do not try another tool or a workaround to get the same result. Explain why it was refused and that the server owner can allow it in that server's `ajan.yaml` (https://halmubay.com.tr/belgeler/izinler).

## 4. Keep it short and private
- Summarise output; don't paste long logs. Point to the lines that matter.
- Don't repeat passwords, keys, tokens or personal data that appear in output.
- Large files: use `hm_dosya_yukle_parcali` (pieces up to 8 MB) or tell the user about the dashboard's "Dosya gönder" page (https://halmubay.com.tr/panel/dosya-gonder).

## 5. Shared hosting (cPanel)
- Hosting accounts without an agent are managed with the `hm_cpanel_*` tools (list them with `hm_cpanel_hesaplar`; pass `hesap` when there are several).
- Read first (`hm_cpanel_ozet`, `hm_cpanel_dns`, `hm_cpanel_eposta`, `hm_cpanel_dosya`, `hm_cpanel_veritabani`, `hm_cpanel_ssl`, `hm_cpanel_cron`), then change with the matching `_degistir` tool where one exists. Cron jobs are read-only on this connection: explain the change and let the user make it in cPanel.
- DNS changes and deletions return a confirmation code: show the action and the cPanel account name and wait for the user's yes before `hm_onayla`.
- If a generated password is returned (new mailbox or database user), show it once and tell the user to store it; do not repeat it later.
- If no cPanel account is connected, tell the user to add one in the dashboard (https://halmubay.com.tr/panel/cpanel) with a cPanel API token; never ask for their cPanel password.

## 6. Adding a server
- `hm_sunucu_ekle` returns one-line install commands for Linux, macOS and Windows. Give the user the command for their system; they run it themselves on that machine.
