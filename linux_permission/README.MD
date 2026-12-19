# 🛡️ Linux Permissions & User Management (Hisobot)

Ushbu modulda Linux operatsion tizimida foydalanuvchilarni boshqarish, guruhlar bilan ishlash, fayl va katalog ruxsatnomalarini sozlash hamda maxsus huquqlar bilan ishlash bo'yicha to'liq bilimlar egallandi.

## 📋 Umumiy o'rganilgan mavzular

| № | Mavzu nomi | Qisqacha tavsif |
|---|---|---|
| 1 | **Users** | Foydalanuvchi tushunchasi, Root va oddiy user farqi |
| 2 | **Groups** | Asosiy va qo'shimcha guruhlar, GID tushunchasi |
| 3 | **User Management** | Foydalanuvchi yaratish, o'zgartirish va o'chirish |
| 4 | **Group Management** | Guruhlar yaratish va a'zolarni boshqarish |
| 5 | **File Permissions** | Read (r), Write (w), Execute (x) ruxsatlari |
| 6 | **Directory Permissions** | Kataloglarga kirish va o'chirish huquqlari |
| 7 | **Ownership** | Fayl egasini va guruhini o'zgartirish |
| 8 | **Special Permissions** | SUID, SGID va Sticky Bit maxsus huquqlari |
| 9 | **Default Permissions** | umask orqali standart ruxsatlarni boshqarish |

---

## 🛠️ Batafsil Amaliy Mashg'ulotlar Tahlili

### 1-2. Foydalanuvchilar va Guruhlar (Asoslar)
Tizimdagi mavjud foydalanuvchilar va guruhlar haqida ma'lumot olish o'rganildi.

| Buyruq | Vazifasi |
|---|---|
| `whoami` | Hozirgi foydalanuvchi nomini aniqlash |
| `id` | UID va GID raqamlarini ko'rish |
| `cat /etc/passwd` | Barcha foydalanuvchilar ro'yxatini ko'rish |
| `groups` | Foydalanuvchi a'zo bo'lgan guruhlarni ko'rish |

### 3-4. Boshqarish (Management)
Yangi akkauntlar yaratish va ularni guruhlarga biriktirish amaliyoti bajarildi.

| Buyruq | Amaliyotda bajarilgan ish |
|---|---|
| `sudo useradd -m testuser` | Yangi user yaratish va home papkasini ochish |
| `sudo passwd testuser` | Userga yangi parol o'rnatish |
| `sudo groupadd developers` | Yangi guruh yaratish |
| `sudo usermod -aG developers testuser` | Userni guruhga qo'shimcha a'zo qilish |

### 5-6. Ruxsatnomalar (Permissions)
Fayl va kataloglar ustida turli darajadagi cheklovlar o'rnatish o'rganildi.

| Rejim | Misol | Natija |
|---|---|---|
| **Symbolic** | `chmod u+x script.sh` | Egasi uchun bajarish huquqini qo'shish |
| **Numeric** | `chmod 755 folder` | `rwxr-xr-x` ko'rinishidagi ruxsat berish |
| **Directory** | `chmod 100 folder` | Faqat kirish (`cd`) mumkin, ro'yxatni ko'rib bo'lmaydi |

### 7. Egalik Huquqi (Ownership)
Fayllarning kimga tegishli ekanligini o'zgartirish amaliyoti.

*   `sudo chown testuser file.txt` — Fayl egasini o'zgartirish.
*   `sudo chgrp developers file.txt` — Fayl guruhini o'zgartirish.
*   `sudo chown testuser:developers file.txt` — Ikkalasini bir vaqtda o'zgartirish.

### 8-9. Maxsus va Standart Ruxsatlar
Murakkab tizim boshqaruvi uchun kerakli bo'lgan maxsus bitlar va `umask` sozlamalari.

| Maxsus bit | Qiymati | Amaliy ma'nosi |
|---|---|---|
| **SUID** | `4000` | Faylni egasi huquqi bilan ishga tushirish |
| **SGID** | `2000` | Katalogda yaratilgan fayllar guruhni meros oladi |
| **Sticky Bit** | `1000` | Katalogda faqat o'z faylini o'chira olish cheklovi |
| **umask** | `0027` | Yangi fayllarga avtomatik `640` ruxsatini berish |

---

## 🚀 Xulosa
Ushbu modulni o'rganish natijasida:
1. Linux tizimida xavfsizlikni ta'minlash va foydalanuvchilar o'rtasida resurslarni taqsimlash ko'nikmasi shakllandi.
2. Terminal orqali murakkab ruxsatnomalar iyerarxiyasini boshqarish o'rganildi.
3. Tizim administratorining kundalik vazifalarini bajarish uchun zarur bo'lgan asosiy buyruqlar o'zlashtirildi.

---
*Tayyorladi: Azizbek*
