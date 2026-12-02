# HORSE ARENA — landing sahifa

Toshkentdagi **HORSE ARENA** ot klubi uchun landing sahifa: ot minish mashg‘ulotlari, ot sayri va otlar bilan fotosessiya.

🌐 **Jonli sayt:** https://horse-arena.vercel.app

📍 Toshkent, Ippodrom, 1-otxona · ☎️ +998 97 295 17 88 · Instagram: [@horse.arena.uz](https://www.instagram.com/horse.arena.uz/)

## Ichida nima bor

| Fayl / papka | Vazifasi |
|---|---|
| `index.html` | Butun sahifa (HTML, CSS, JS bitta faylda) |
| `assets/video/` | Hero qismidagi 2 ta video |
| `assets/img/` | Posterlar va bo‘limlardagi rasmlar |
| `worker.js` | Ariza formasini Telegram botga yuboruvchi Cloudflare Worker |
| `bot-sozlash.md` | Telegram botni ulash bo‘yicha qo‘llanma |

## Kompyuterda ko‘rish

`index.html` ni to‘g‘ridan-to‘g‘ri ochmang, chunki ba'zi brauzerlarda video ochilmaydi. Uni lokal server orqali oching:

```bash
python -m http.server 8765
```

Keyin brauzerda oching: http://localhost:8765

## Saytni joylash

Sayt Vercel’da joylashgan. GitHub repo Vercel loyihasiga ulangan, shuning uchun `main` branchga har push qilinganda sayt avtomatik yangilanadi. Saytga yuklanmaydigan fayllar `.vercelignore` da ko‘rsatilgan.

## Ariza formasi

Forma ishlashi uchun Telegram bot va `worker.js` ni sozlab, `index.html` dagi `ARIZA_URL` qatoriga Worker manzilini yozing. Batafsil yo‘riqnoma: [bot-sozlash.md](bot-sozlash.md).

## To‘ldirilishi kerak bo‘lgan joylar

Sahifada `[ ]` ichida oltin rangli ramkada ko‘rinadigan joylar:

- Xizmatlar narxi va davomiyligi
- Taklif va kafolat
- Ish vaqti
- Mehmonlar sharhlari
- FAQ dagi aniqlashtiriladigan javoblar
- Xaritadagi aniq lokatsiya havolasi
