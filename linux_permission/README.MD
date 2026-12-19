# 🛡️ LABORATORIYA HISOBOTI: LINUX PERMISSIONS & USER MANAGEMENT
**Loyihaning Texnik Tavsifi va Amaliy Tahlili**

---

## 📑 1. PROJECT OVERVIEW (Loyiha haqida)
Ushbu hujjat Linux operatsion tizimida **Kirishni boshqarish iyerarxiyasi** (Access Control Hierarchy) bo'yicha o'tkazilgan kompleks laboratoriya ishlarining natijalarini o'z ichiga oladi. 

> **Maqsad:** Tizim resurslarini xavfsiz boshqarish, foydalanuvchilar o'rtasida izolyatsiyani ta'minlash va operatsion tizim darajasidagi xavfsizlik protokollarini (Permissions) amaliyotda joriy etish.

---

## 🎯 2. LEARNING OBJECTIVES (Bilim egallash maqsadlari)
Laboratoriya davomida quyidagi fundamental ko'nikmalarni egallash maqsad qilingan:
*   **Multi-user Environment:** Linux'dagi ko'p foydalanuvchili muhitni arxitektura darajasida tushunish.
*   **Privilege Escalation Awareness:** Root va oddiy foydalanuvchi o'rtasidagi vakolatlar farqini tahlil qilish.
*   **Resource Isolation:** Fayl tizimi darajasida ma'lumotlar maxfiyligini ta'minlash.
*   **Kernel-level Flags:** SUID/SGID kabi yadro darajasidagi ruxsatnomalar bilan ishlash.

---

## 🗺️ 3. TOPICS COVERED (Qamrab olingan mavzular)
Laboratoriya kursi 9 ta asosiy bosqichdan tashkil topgan:

1.  **Identity Management:** Foydalanuvchi identifikatsiyasi (UID).
2.  **Group Governance:** Guruhlar strukturasini boshqarish (GID).
3.  **Account Provisioning:** Foydalanuvchilarni tizimga qo'shish va sozlash.
4.  **Group Operations:** Guruhlarni modifikatsiya qilish va o'chirish.
5.  **DAC (Discretionary Access Control):** Fayl ruxsatnomalari asoslari.
6.  **Directory Traversal:** Kataloglarga kirish va navigatsiya huquqlari.
7.  **Resource Ownership:** Egasi va guruh egaligi (Owner/Group).
8.  **Advanced Bit Manipulation:** Maxsus bitlar (SUID, SGID, Sticky Bit).
9.  **Inheritance & Masking:** `umask` orqali ruxsatlarni meros olish.

---

## 🏗️ 4. PRACTICAL EXERCISES (Bajarilgan amaliy ishlar)
| Bosqich | Bajarilgan vazifa | Kutilgan natija |
|:---:|---|---|
| **01** | `useradd` va `adduser` interaktiv buyruqlari bilan ishlash | Tizimda yangi izolyatsiyalangan muhit yaratish |
| **02** | `/etc/shadow` va `/etc/passwd` fayllarini tahlil qilish | Maxfiy ma'lumotlarning saqlanish strukturasini tushunish |
| **03** | `chmod` orqali bitli manipulyatsiyalarni bajarish | Resurslarga kirish huquqini dinamik o'zgartirish |
| **04** | `Sticky Bit`ni `/tmp` misolida qo'llash | Umumiy kataloglarda fayllarni himoyalash |

---

## 🛠️ 5. COMMANDS REFERENCE (Asosiy buyruqlar lug'ati)
```bash
# Foydalanuvchini guruhga qo'shish (Xavfsiz usul)
sudo usermod -aG [guruh_nomi] [foydalanuvchi]

# Fayl egaligini rekursiv o'zgartirish
sudo chown -R user:group /path/to/directory

# Ruxsatlarni o'nlik sanoq tizimida berish
chmod 755 [file_name]
```

---

## 🔐 6. PERMISSIONS REFERENCE (Ruxsatlar texnikasi)
| Rejim | Qiymat | Tavsif | Texnik natija |
|:---:|:---:|---|---|
| **Read (r)** | 4 | O'qish huquqi | Fayl tarkibini `cat`, `less` qilish imkoniyati |
| **Write (w)** | 2 | Yozish huquqi | Faylni tahrirlash yoki katalogda fayl o'chirish |
| **Execute (x)** | 1 | Bajarish huquqi | Skriptlarni ishga tushirish yoki `cd` navigatsiyasi |

---

## ⚡ 7. SPECIAL PERMISSIONS (Maxsus ruxsatlar amaliyoti)
> [!IMPORTANT]
> Maxsus ruxsatlar tizim administratoriga standart `rwx` bilan erishib bo'lmaydigan imkoniyatlarni beradi.

*   **SUID (Bit 4000):** Foydalanuvchi faylni egasi (odatda root) vakolatlari bilan ishga tushiradi.
*   **SGID (Bit 2000):** Katalog ichidagi barcha yangi ob'ektlar ota-katalog guruhini saqlab qoladi.
*   **Sticky Bit (Bit 1000):** Faqatgina fayl egasi o'z faylini o'chirishi mumkin (Shared folders xavfsizligi).

---

## 🧩 8. CHALLENGES & TROUBLESHOOTING (Muammolar tahlili)
1.  **Permission Denied (Kataloglarda):** 
    *   *Analiz:* Foydalanuvchida `r` (o'qish) bor, lekin `x` (bajarish) yo'q.
    *   *Yechim:* Katalog ichiga kirish uchun `chmod +x` talab etiladi.
2.  **Sudoers Policy:** 
    *   *Analiz:* Yangi foydalanuvchi `sudo` buyrug'ini ishlata olmadi.
    *   *Yechim:* Foydalanuvchini `sudo` yoki `wheel` guruhiga qo'shish orqali hal qilindi.

---

## 🛡️ 9. SECURITY KNOWLEDGE (Axborot xavfsizligi)
Ushbu laboratoriya ishida **CIA Triad** (Maxfiylik, Butunlik, Mavjudlik) tamoyili ruxsatnomalar orqali amalga oshirildi:
*   **Confidentiality:** Faqat ruxsati borlar faylni o'qiy oladi.
*   **Integrity:** Faqat vakolatli foydalanuvchi ma'lumotni o'zgartira oladi.
*   **Accountability:** Har bir amal muayyan UID orqali amalga oshiriladi.

---

## 🎓 10. SKILLS ACQUIRED (Egallangan ko'nikmalar)
1.  Linux fayl tizimi iyerarxiyasini mukammal boshqarish.
2.  Xavfsizlik auditini o'tkazish (Permissions audit).
3.  Murakkab foydalanuvchi guruhlari arxitekturasini yaratish.
4.  Terminalda professional darajada navigatsiya va boshqaruv.

---

## 🏗️ 11. PROJECT STRUCTURE (Loyiha strukturasi)
```text
.
└── linux_permission/
    ├── 📁 Documentation/
    │   ├── 1.Users.md           # Foydalanuvchi identifikatsiyasi
    │   ├── 2.Groups.md          # Guruhlar iyerarxiyasi
    │   └── ... (barcha 9 ta bosqich)
    └── 📄 README.MD             # Asosiy texnik hujjat
```

---

## 🚀 12. NEXT STEPS (Keyingi reja)
*   **Networking:** Tarmoq xavfsizligi va portlar boshqaruvi.
*   **Logs:** `/var/log` tizim loglarini tahlil qilish.
*   **Hardening:** Tizimni tashqi hujumlardan himoyalash strategiyalari.

---
**Hujjat Versiyasi:** 1.0.2  
**Tayyorladi:** Azizbek  
**Sana:** 2026-yil 19-dekabr  
