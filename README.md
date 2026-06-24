# SkyKassa — Aviakassa Sayti

Vanilla HTML / CSS / JavaScript da yozilgan, hech qanday build kerak emas.
Hamma narsa offline ishlaydi (faqat rasmlar va Google Fonts internetdan yuklanadi).

## Tarkibi

- `index.html` — Bosh sahifa (hero, statistika, mashhur yo'nalishlar, afzalliklar)
- `yo-nalishlar.html` — 6 ta mashhur shahar
- `xizmatlar.html` — 6 ta xizmat
- `taymer.html` — Maxsus chegirma uchun jonli countdown timer
- `aloqa.html` — Aloqa ma'lumotlari + forma
- `assets/styles.css` — Barcha stillar (light/dark theme tokenlari)
- `assets/app.js` — Til (UZ/RU), tema, mobil menyu, taymer, forma

## Ishga tushirish

Hech qanday server kerak emas, lekin Google Fonts va rasmlar uchun internet kerak.

**Variant 1 — to'g'ridan-to'g'ri ochish:**
`index.html` faylini brauzerda 2 marta bosib oching.

**Variant 2 — lokal server (yaxshiroq):**
```bash
cd skykassa
python3 -m http.server 8000
# brauzerda: http://localhost:8000
```

## Xususiyatlar

- 🌗 Light / Dark tema (avtomatik saqlanadi)
- 🌐 UZ / RU tarjima (avtomatik saqlanadi)
- ⏱ Jonli countdown taymer (7 kun)
- 📱 To'liq responsive (mobil/planshet/desktop)
- ✉️ Aloqa formasi (frontend validatsiya + toast)
- ♿ Klaviatura va aria yorliqlari bilan ko'rinish

## GitHub Pages / hosting

Faqat barcha fayllarni reponing root'iga joylashtiring va Settings → Pages → Branch: `main` / root tanlang. Tayyor.
