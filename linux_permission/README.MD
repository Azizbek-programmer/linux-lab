# 🔐 Linux Permissions

Linux'da fayl va kataloglarga kirish huquqlarini boshqarish.

## 📚 Theory

Linux'da har bir fayl va katalog uchun 3 ta foydalanuvchi toifasi mavjud:

- **User (u)** — fayl egasi.
- **Group (g)** — fayl tegishli bo‘lgan guruh.
- **Others (o)** — qolgan foydalanuvchilar.

### Permissions

| Permission | Nomi | Vazifasi |
|---|---|---|
| `r` | Read | O‘qish |
| `w` | Write | Yozish va o‘zgartirish |
| `x` | Execute | Ishga tushirish |

### Permission structure

```text
-rw-rw-r--
│  │  │  │
│  │  │  └── Others
│  │  └───── Group
│  └──────── User
└─────────── File type
```

- `-` — oddiy fayl
- `d` — katalog
- `l` — symbolic link

## 💻 Commands

| Command | Description |
|---|---|
| `ls -l` | Fayl ruxsatlarini ko‘rish |
| `chmod` | Ruxsatlarni o‘zgartirish |
| `chown` | Fayl egasini o‘zgartirish |
| `chgrp` | Fayl guruhini o‘zgartirish |
| `id` | Foydalanuvchi ma'lumotlarini ko‘rish |

## 🧪 Practice

```bash
touch test.txt
ls -l test.txt

chmod 755 test.txt
ls -l test.txt

chmod 644 test.txt
ls -l test.txt
```

## 📝 Notes

- Fayl va kataloglarda `rwx` vazifalari bir-biridan farq qiladi.
- `755` = `rwxr-xr-x`
- `644` = `rw-r--r--`

---
**Status:** In Progress
