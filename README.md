# Psixologiya Telegram boti

## Render'ga joylash

Bot Telegram bilan long polling orqali ishlaydi. Render'da **Background Worker** sifatida ishga tushiring; u doimiy ishlaydigan `Starter` rejani talab qiladi. Bitta worker instance ishlating — bir xil bot tokeni bilan bir nechta polling jarayoni Telegram'da to'qnashuv keltirib chiqaradi.

1. GitHub repozitoriyni Render'ga ulang va Blueprint sifatida `render.yaml` faylini tanlang.
2. Render so'raganda `TELEGRAM_BOT_TOKEN` va `GROQ_API_KEY` qiymatlarini kiriting. `ADMIN_ID` ixtiyoriy; admin funksiyalari kerak bo'lsa, Telegram foydalanuvchi ID raqamingizni kiriting.
3. Deploy qiling. Ishga tushirish buyrug'i `npm start`; Node.js 22 ishlatiladi.

`GROQ_MODEL`, `BLOCK_DURATION_MS`, `DAILY_TIME_DEFAULT`, `STICKER_PACK`, `SEND_STICKERS` va `TZ` qiymatlari `render.yaml` ichida sozlangan. Ularni Render xizmatining Environment bo'limida o'zgartirish mumkin. Bot `.env` faylini Render'ga yuklamang — maxfiy kalitlarni faqat Render Environment Variables orqali kiriting.

Lokal ishga tushirish uchun `.env.example` faylidan `.env` nusxa oling, kerakli kalitlarni to'ldiring va `npm start` buyrug'ini bajaring.
