# IJARA UZ — demo loyiha

Bu ZIP ichida ishlaydigan frontend prototip bor: uy katalogi, ijara/sotuv tanlovi, qidiruv va filtrlar, sevimlilar, ro‘yxatdan o‘tish/kirish demo rejimi, e’lon joylashtirish, 10 tagacha rasm, e’lonni tahrirlash/o‘chirish, admin moderatsiyasi va dark mode.

## Ishga tushirish
1. ZIP faylni oching.
2. `ijara-uz` papkasini VS Code orqali oching.
3. `index.html` faylini Live Server bilan ishga tushiring. (Yoki brauzerda bevosita oching.)
4. Demo e’lonlar avtomatik ko‘rinadi.

## Demo admin
- Email: `admin@ijara.uz`
- Parol: `admin123`

Admin panelga kirish uchun yuqoridagi "Kirish" tugmasi orqali demo admin ma'lumotlarini kiriting. Admin havolasi navigatsiyada paydo bo‘ladi.

## Muhim cheklov
Bu hozircha brauzerda ishlaydigan frontend/MVP demo. Ma'lumotlar shu qurilma va brauzerning `localStorage` xotirasida saqlanadi. Demo login haqiqiy xavfsiz autentifikatsiya emas; parollar brauzerda oddiy ko‘rinishda saqlanadi. Bu versiya ommaviy ishga tushirish uchun tayyor backend emas.

Haqiqiy startup sifatida ishga tushirishdan oldin:
- Node.js + Express backend API;
- PostgreSQL ma'lumotlar bazasi;
- parollarni serverda bcrypt bilan xeshlash;
- server tomonda rol/ruxsat tekshiruvi;
- rasm saqlash uchun Cloudinary yoki S3;
- telefon/email tasdiqlash;
- spam va soxta e'lonlarga qarshi moderatsiya;
- HTTPS, zaxira nusxa va maxfiylik siyosati
qo‘shilishi kerak.

## Fayllar
- `index.html` — barcha asosiy interfeys va modallar
- `style.css` — responsive dizayn va dark mode
- `main.js` — demo funksiyalar, qidiruv, filtr, e'lonlar va localStorage
- `README.md` — qo‘llanma
