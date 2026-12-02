# HORSE ARENA landing: ariza formasini Telegram botga ulash

Saytdagi formadan kelgan ariza (ism, telefon, izoh) server funksiyasi orqali darhol Telegramga yuboriladi. Bot tokeni sahifa kodida emas, faqat serverda saqlanadi.

## 1. Bot ochish
Telegramda @BotFather → `/newbot` → bot nomi va username kiritiladi → BotFather token beradi.

## 2. Chat ID ni olish
- Arizalar biznes egasiga kelsa: u botga `/start` yozadi.
- Arizalar xodimlar guruhiga kelsa: botni guruhga qo'shib, guruhda `/start@bot_username` yoziladi.

Keyin brauzerda `https://api.telegram.org/bot<TOKEN>/getUpdates` ochiladi va `"chat":{"id": ...}` raqami olinadi. Guruh ID manfiy bo'ladi (`-100...`).

## 3. Serverni ishga tushirish (Cloudflare Worker, bepul)
1. dash.cloudflare.com → Workers & Pages → Create → Worker → `worker.js` kodini joylab, Deploy bosiladi.
2. Settings → Variables and Secrets bo'limiga quyidagilar kiritiladi:
   - `BOT_TOKEN` (turi: Secret) — BotFather bergan token
   - `CHAT_ID` — 2-qadamda olingan raqam (bir nechta bo'lsa vergul bilan)
   - `ALLOWED_ORIGIN` — landing manzili, masalan `https://horsearena.uz` (sayt `www` bilan ham ochilsa, ikkalasini vergul bilan yozing)
3. Worker manzilini (`https://....workers.dev`) `index.html` dagi `ARIZA_URL` qatoriga yozing:
   ```js
   const ARIZA_URL = 'https://horse-arena-ariza.<sizning-akkaunt>.workers.dev';
   ```

> Arizalar Google Sheets jadvalida ham saqlansin desangiz, Worker o'rniga Google Apps Script variantini ishlatish mumkin. Kerak bo'lsa ayting, tayyorlab beraman.

## 4. Sinov
Saytni hostingga joylang (o'z domeni, Cloudflare Pages, Netlify yoki GitHub Pages). Keyin formani to'ldirib yuboring va Telegramga xabar kelganini tekshiring.

Reklama havolalariga `?utm_source=instagram&utm_campaign=...` qo'shilsa, arizada "Manba" qatori chiqadi.

`ARIZA_URL` hali to'ldirilmagan bo'lsa, forma ariza yubora olmaydi. Bunday holda mijozga qo'ng'iroq qilish havolasi (+998 97 295 17 88) ko'rsatiladi.
