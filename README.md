# Jarvis — bot paroli oynasi (GitHub Pages)

Bu sahifa Jarvis Telegram botining ichida ochiladigan parol oynasi.
Parol shu sahifada saqlanmaydi va hech qaysi serverga yuborilmaydi:
u Telegram orqali (Telegram.WebApp.sendData) to'g'ridan-to'g'ri botga boradi.

## Joylash

1. github.com ga kiring → o'ng tepadagi **+** → **New repository**.
2. Nomi: `jarvis-parol`. **Public** belgilang → **Create repository**.
3. **uploading an existing file** havolasini bosing → `index.html` faylini tashlang
   → **Commit changes**.
4. Repo ichida **Settings** → chapdagi **Pages**.
   **Source:** Deploy from a branch. **Branch:** `main`, papka `/ (root)` → **Save**.
5. 1–2 daqiqadan keyin sahifa tepasida manzil chiqadi:
   `https://LOGIN.github.io/jarvis-parol/` (LOGIN — GitHub'dagi foydalanuvchi nomingiz).

## Botga ulash

Bot qulfi ochiq paytda botga yozing:

```
/parol_sahifa https://LOGIN.github.io/jarvis-parol/
```

Bot keyingi safar qulflanganda pastda **🔐 Parolni kiritish** tugmasi chiqadi.
Uni o'chirish: `/parol_sahifa o'chir`.
