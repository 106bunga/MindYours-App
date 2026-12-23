# MindYoursApp

**MindYours** merupakan aplikasi pendamping kesehatan mental (*mood journaling & emotion tracker*) berbasis **Python** dan **Kivy** yang dibuat sebagai **Projek Tugas Pemrograman Dasar 2025C**.

Melalui tampilan antarmuka bertema karakter emosi (**Joy, Sadness, Anger, Anxiety, Fear, Disgust, Envy, Embarrassment, dan Ennui**), pengguna diajak untuk lebih sadar terhadap kondisi emosinya setiap hari lewat pencatatan jurnal pribadi, kutipan motivasi, pelacakan suasana hati bulanan, dan permainan ringan untuk melepas penat.

---

## ✨ Fitur Utama

1. **Alur Perkenalan Interaktif**
   - Dilengkapi *Splash Screen*, pengisian nama pengguna, serta sapaan personal dari karakter **Joy** sebelum masuk ke menu utama.
2. **Today Feeling & Journaling (*Curhat* & *My Journal*)**
   - Pilih 1 dari **9 emosi harian** (`Anger`, `Anxiety`, `Joy`, `Disgust`, `Envy`, `Sadness`, `Embarrassment`, `Fear`, dan `Ennui`) dengan ikon serta tema warna khas.
   - Tulis cerita atau perasaan di halaman *Journalling* yang otomatis menyimpan nama pengguna, emosi, teks curhatan, tanggal, dan waktu.
   - Lihat seluruh riwayat catatan di halaman **My Journal**, lengkap dengan fitur perluas/ringkas kartu (*expand/collapse*) dan hapus catatan.
3. **Motivation Box**
   - Pilih suasana hati saat ini dan buka kartu interaktif (*Tap to Reveal*) dengan animasi *flip*.
   - Menampilkan kutipan penyemangat secara acak dari **462 kutipan terkurasi** yang terbagi ke dalam 9 kategori emosi.
4. **Mood Tracker & Statistik Bulanan**
   - **Kalender Mood**: Menampilkan kalender per bulan dengan penanda warna sesuai emosi yang tercatat di setiap tanggal, lengkap dengan info **mood paling dominan** pada bulan tersebut.
   - **Grafik Statistik**: Menampilkan visualisasi **Donut Chart** dan rincian jumlah hari untuk masing-masing emosi.
5. **Mini Game (*Bubble Pop*)**
   - Permainan sederhana memecahkan gelembung yang jatuh sebelum melewati batas bawah layar.
   - Kecepatan jatuh dan tantangan meningkat bertahap mengikuti skor, serta menyimpan **High Score** secara otomatis.
6. **Penyimpanan Lokal Multi-Platform (`SmartUserStore`)**
   - Data pengguna, catatan jurnal, dan *high score* disimpan secara lokal ke format JSON (`user_data.json`) menggunakan `JsonStore` Kivy yang otomatis menyesuaikan direktori penyimpanan untuk **PC/Windows** maupun **Android**.

---

## 🛠️ Teknologi yang Digunakan

- **Bahasa Pemrograman:** Python 3 & KV Language (`.kv`)
- **Framework UI:** [Kivy](https://kivy.org/)
- **Penyimpanan Data:** `kivy.storage.jsonstore.JsonStore`
- **Konfigurasi Packaging Android:** Buildozer (`buildozer.spec`)

---

## 🚀 Cara Menjalankan Proyek

### 1. Prasyarat
Pastikan **Python 3** dan **Kivy** sudah terpasang:
```bash
pip install kivy
```

### 2. Penyesuaian Struktur Folder (Jika Menjalankan Langsung dari Repo Ini)
Di dalam `main.py` dan file layar lainnya, modul serta file `.kv` dipanggil dari subfolder `screen/` (misalnya `from screen.splash_screen import SplashScreen` dan `Builder.load_file('screen/curhat_screen.kv')`). Sebelum menjalankan, pastikan file layar (`.py` dan `.kv`) diletakkan di dalam folder `screen/` beserta `__init__.py` (kecuali `main.py`, `user_store.py`, `buildozer.spec`, `user_data.json`, dan file aset `.png` yang tetap berada di root), atau sesuaikan path import-nya terlebih dahulu.

### 3. Jalankan Aplikasi
```bash
python main.py
```
