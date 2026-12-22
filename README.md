# 🚀 OTW Semester 2 — Persiapan 1 D4 Teknik Informatika PENS

Repositori lengkap untuk persiapan **Semester 2 D4 Teknik Informatika PENS** (periode persiapan **23 Desember 2026 – 22 Februari 2027**). Berisi seluruh materi kuliah & praktikum (108 file), jadwal kuliah mandiri berbasis jadwal asli angkatan 25, analisis target mata kuliah berdasarkan data nilai kakak tingkat, serta arsip lengkap rekap & ranking nilai Teknik Informatika.

---

## 🎯 Target Mata Kuliah Semester 2 yang Harus Dikejar

Berdasarkan analisis **distribusi nilai nyata kating 2 D4 Teknik Informatika A (2025 Semester 2)** (lihat [rekap_nilai_2_D4_IT_A.md](nilai_IT/kating_2025/rekap_nilai_2_D4_IT_A.md)), berikut urutan prioritas mata kuliah yang wajib dikejar:

| Prioritas | Mata Kuliah | SKS | Bahasa / Tool | Fakta Nilai Kating (2025-2) | Strategi Target |
|:---:|---|:---:|---|---|---|
| 🔴 **1 (Wajib Jaga)** | **Sistem Operasi** + Praktikum | 2 + 1 (**3**) | Linux Shell, C | **0 orang dapat `A`** di teori (mayoritas `B+`/`AB`, ada `C`/`D`, dan 1 `E` di praktikum) | Kuasai Process, Thread, CPU Scheduling, Synchronization & `chapter_3_6_7_iwan.pdf` sebelum kuliah dimulai |
| 🔴 **2 (Penyaring)** | **Matematika 2** | **2** | Hitung Manual | **0 orang dapat `A`** di kating (`A-: 2, AB: 3, B+: 13, B: 6, BC: 1`) | Kerjakan minimal 5 soal per bab setiap Jumat (Integral Baku → PDB → PD Tk. 1 → Operator D → Boolean → Laplace → Invers Laplace → Numerik) |
| 🟠 **3 (Bobot Terbesar)** | **Algoritma & Struktur Data** + Praktikum | 2 + 2 (**4**) | **C** (Pointer/DMA) | Teori 10 orang `A`, Praktikum 15 orang `A`/`A-` — **lumbung nilai 4 SKS** kalau siap | Kuasai Pointer, DMA, SLL, DLL, Stack, Queue, Rekursi, 6 Sorting, Tree, Graph dengan coding rutin setiap Rabu–Kamis |
| 🟠 **4 (Ketat di Praktik)** | **Pemrograman Web** + Praktikum | 2 + 1 (**3**) | **PHP Native**, MySQL | Hanya 2 orang `A` di teori & 2 `A` di praktikum (mayoritas `B+`/`AB`) | Bangun mini-project CRUD + Login/Session + Upload/Download PHP native sebelum masuk kuliah |
| 🟡 **5 (Kunci Proyek)** | **Basis Data** + Praktikum | 2 + 1 (**3**) | **SQL & PL/pgSQL** | Teori 3 `A` (tapi ada `D`/mengulang); Praktikum sangat ramah (`A/A-`: 18 mhs) | Pahami Normalisasi 1NF–3NF, Grouping SQL, Transaksi, lalu kuasai PL/pgSQL (Cursor, Exception, Procedure, Function) |
| 🟢 **6 (Penjaga IPK)** | **Kewarganegaraan** & **English for Academic** | 2 + 2 (**4**) | Non-teknis | PKN: **20/25 mhs dapat `A`** · English: 14 `A-`, 9 `AB` | Disiplin kehadiran & tugas — target wajib `A` / `A-` untuk dongkrak IPK |

> **Total Semester 2:** **19 SKS** (11 mata kuliah). Jika kamu bisa mengamankan minimal `A-`/`A` di **ASD (4 SKS)**, **Basis Data (3 SKS)**, **PKN & English (4 SKS)**, dan menembus `AB`/`A-` di **OS**, **Matematika 2**, serta **Web**, target **IPS ≥ 3.70–3.85** sangat realistis!

---

## 📅 Jadwal Kuliah Acuan (1 D4 IT A Angkatan 25, Semester 2)

| Hari | Jam | Mata Kuliah | Dosen (2025-2) |
|---|---|---|---|
| **Senin** | `08:00 – 09:40` | Praktikum Basis Data | Tessy Badriyah |
| **Senin** | `10:30 – 12:10` | Pemrograman Web | Grezio Arifiyan Primajaya |
| **Senin** | `14:40 – 16:20` | Sistem Operasi | Iwan Syarif |
| **Selasa** | `08:50 – 10:30` | Praktikum Pemrograman Web | Grezio Arifiyan Primajaya |
| **Selasa** | `10:30 – 12:10` | Basis Data | Tessy Badriyah |
| **Selasa** | `14:40 – 16:20` | Praktikum Sistem Operasi | Iwan Syarif |
| **Rabu** | `08:00 – 11:20` | Praktikum Algoritma & Struktur Data | Yuliana Setiowati |
| **Kamis** | `08:50 – 10:30` | Kewarganegaraan *(+ latihan soal Mat 2)* | Budi Nur Iman |
| **Kamis** | `10:30 – 12:10` | Algoritma & Struktur Data (Teori) | Yuliana Setiowati |
| **Kamis** | `14:40 – 16:20` | English for Academic | Dias Agata |
| **Jumat** | `08:00 – 09:40` | Matematika 2 | Ira Prasetyaningrum |

➡️ Lihat jadwal harian lengkap 9 minggu (23 Des 2026 – 22 Feb 2027) dengan checklist harian di: **[jadwal/JADWAL_HARIAN_SEMESTER_2.md](jadwal/JADWAL_HARIAN_SEMESTER_2.md)**

---

## 📂 Struktur Repositori

```text
otwsmstr2/
├── README.md                              # Panduan utama, target matkul & strategi Semester 2
├── jadwal/
│   └── JADWAL_HARIAN_SEMESTER_2.md        # Jadwal kuliah mandiri 9 minggu (23 Des 2026 – 22 Feb 2027)
├── nilai_IT/
│   ├── angkatan_2026/                     # Rekap & ranking lengkap 18 SKS (+ Workshop) 1 D3 IT A–B & 1 D4 IT A–D
│   └── kating_2025/                       # Rekap & ranking 2 D4 IT A (acuan distribusi nilai Semester 2)
└── materi/
    ├── Algoritma dan Struktur Data/       # 61 file (Minggu 1–15, bahasa C)
    ├── Basis Data/                        # 17 file (Oracle, Normalisasi, SQL, PL/pgSQL + Praktikum)
    ├── Matematika 2/                      # 9 file (Integral, PDB, PD Tk.1, Operator D, Boolean, Laplace, Numerik)
    ├── Pemrograman Web/                   # 14 file (Webserver, PHP Dasar–OOP, MySQL, Session, Upload/Download)
    └── Sistem Operasi/                    # 7 file (Ch 1–7 + chapter_3_6_7_iwan.pdf)
```
