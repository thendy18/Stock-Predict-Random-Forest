# 📈 StockPredict-Journey: My First Step into Data Science
> *"Seorang mahasiswa Informatika yang hobi mantau chart saham, mencoba meramal masa depan lewat baris kode."*

## 👋 Halo!
Selamat datang di repositori pertama saya dalam perjalanan belajar **Data Science**. Sebagai mahasiswa semester 4 Jurusan Teknik Informatika, saya selalu penasaran: *Bisa nggak sih kita memprediksi harga saham nggak cuma pakai 'feeling', tapi pakai algoritma?*

Proyek ini adalah dokumentasi belajar saya secara *step-by-step*, mulai dari mengambil data mentah sampai membuat "otak" mesin peramal sederhana.

---

## 🚀 Perjalanan Belajar (The Roadmap)

### Level 1: Mengambil Data (Data Acquisition)
Awalnya saya bingung harus cari data ke mana. Di video tutorial lama, mereka pakai file CSV manual. Tapi akhirnya saya menemukan **`yfinance`**! 
* **Apa yang saya lakukan?** Menarik data asli dari pasar modal (Apple - AAPL) secara *real-time*.
* **Tools:** `yfinance`, `matplotlib`.

### Level 2: Mencoba Garis Lurus (Linear Regression)
Percobaan pertama saya menggunakan **Linear Regression**. Logikanya simpel: mencari satu garis lurus yang paling pas. 
* **Hasilnya?** Agak "kaku". Harga saham itu liar dan meliuk-liuk, sedangkan model ini terlalu dipaksakan lurus. Mirip kayak kita yang lagi optimis tapi realita pasar berkata lain. 😂

### Level 3: Menanam Pohon (Random Forest)
Nah, di sini mulai seru! Saya belajar tentang **Random Forest Regressor**. 
* **Konsep:** Daripada tanya ke satu orang (satu garis), saya bikin 100 "pohon keputusan" untuk berdiskusi menentukan harga.
* **Hasilnya:** Garis prediksinya jauh lebih fleksibel dan "nempel" ke harga asli. 

---

## 🛠️ Alat-Alat di Bengkel Saya (Tech Stack)
* **Language:** Python 🐍
* **Data Library:** `NumPy` & `Pandas` (Si ahli angka dan tabel).
* **Machine Learning:** `Scikit-learn` (Otak utamanya).
* **Visualization:** `Matplotlib` (Biar hasilnya nggak cuma teks, tapi grafik keren).
* **Stock Source:** `Yahoo Finance API`.

---

## 📊 Hasil Sementara
Model **Random Forest** saya saat ini sudah bisa:
1. Membaca data historis setahun terakhir.
2. Membuat garis tren yang dinamis.
3. Menebak perkiraan harga untuk hari esok.

> **Catatan Penting:** Ini adalah proyek edukasi. Jangan gunakan model ini untuk jual-beli rumah ya! Pasar saham tetap dipengaruhi berita, geopolitik, dan psikologi yang belum sempat saya masukkan ke kode ini.

---
*Dibuat dengan ☕ dan rasa penasaran oleh seorang mahasiswa UNTAR yang sedang belajar.*
