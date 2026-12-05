# Psixologiya Telegram boti

## Render'ga joylash (webhook)

Bot Render uchun **webhook rejimi**ga moslandi. Render'da **Web Service** (free plan) sifatida ishlaydi, health-check: `/health`.

1. GitHub repozitoriyni Render'ga ulang va Blueprint sifatida `render.yaml` faylini tanlang.
2. Render so'raganda `TELEGRAM_BOT_TOKEN` va `GROQ_API_KEY` kiriting. `ADMIN_ID` ixtiyoriy.
3. Deploy qiling. Servis URL’i tayyor bo‘lgach (masalan `https://xxx.onrender.com`) Environment’da `WEBHOOK_URL` ni shu URL ga qo‘ying va qayta deploy qiling (yoki Render `RENDER_EXTERNAL_URL` ni bersa, avtomatik ishlaydi).
4. Tekshiruv: `https://<service>.onrender.com/health` va Telegram’da botga `/start`.

Muhim:
- Faqat **1 ta instance** ishlating.
- `BOT_MODE=webhook` (render.yaml’da bor). Lokal uchun `BOT_MODE=polling` qo‘yishingiz mumkin.
- Render free web service uxlab qolishi mumkin; webhook kelganda uyg‘onadi, lekin birinchi javob sekin bo‘lishi mumkin.

`GROQ_MODEL`, `BLOCK_DURATION_MS`, `DAILY_TIME_DEFAULT`, `STICKER_PACK`, `SEND_STICKERS` va `TZ` qiymatlari `render.yaml` ichida sozlangan. Ularni Render xizmatining Environment bo'limida o'zgartirish mumkin. `.env` faylini Render'ga yuklamang — maxfiy kalitlarni faqat Render Environment Variables orqali kiriting.

## Lokal ishga tushirish

1. `.env.example` faylidan `.env` nusxa oling.
2. `TELEGRAM_BOT_TOKEN` va `GROQ_API_KEY` ni to'ldiring.
3. `npm start` buyrug'ini bajaring.
