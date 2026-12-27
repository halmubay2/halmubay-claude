---
description: Bir sunucuyu teşhis et (yalnızca okur) / Diagnose a server (read-only)
argument-hint: "[sunucu adı / server name]"
---

Diagnose the server named in the arguments (or the active server if none) using only read-only Halmubay tools: `hm_durum`, `hm_pm2_liste`, `hm_pm2_log` (for any errored or restarting process), and `hm_incele` for recent system errors. Report the likely cause with evidence and propose a fix, but do not run any change until the user approves it.
