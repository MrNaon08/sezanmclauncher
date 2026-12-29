# Sezan SMP Web Sitesi

Render'da **Static Site** olarak yayınlanır.

- Build Command: (boş bırak)
- Publish Directory: `.`

Kayıt ve giriş için Render panelinde **Redirects/Rewrites** kısmına şu kuralı ekle:

| Source | Destination | Action |
|---|---|---|
| `/api/*` | `http://91.197.6.134:EKPORT/api/*` | Rewrite |

`EKPORT` yerine MineStrator'da aldığın ek portu yaz. Sunucuda **SezanWeb** eklentisi kurulu ve config'inde aynı port yazılı olmalı.
