# 🔐 Operasi Logika Steganografi

[![Python](https://img.shields.io/badge/Python-3.7+-blue.svg)](https://www.python.org/)
[![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-orange.svg)](https://jupyter.org/)
[![OpenCV](https://img.shields.io/badge/OpenCV-4.x-green.svg)](https://opencv.org/)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

Proyek ini mendemonstrasikan teknik steganografi menggunakan operasi logika pada citra digital. Notebook Jupyter ini menunjukkan cara menyembunyikan gambar rahasia (secret) ke dalam gambar penutup (cover) menggunakan metode LSB (Least Significant Bit) dan MSB (Most Significant Bit), kemudian mengekstraknya kembali.

## 📋 Daftar Isi

- [✨ Fitur Utama](#-fitur-utama)
- [📋 Prasyarat](#-prasyarat)
- [🔧 Instalasi](#-instalasi)
- [🚀 Cara Menjalankan](#-cara-menjalankan)
- [📖 Penjelasan Teknik](#-penjelasan-teknik)
- [📁 Struktur Proyek](#-struktur-proyek)
- [📝 Catatan](#-catatan)
- [📄 Lisensi](#-lisensi)

## ✨ Fitur Utama

- 📸 Memuat gambar cover dan secret
- 🔒 Menyembunyikan gambar secret ke dalam cover menggunakan operasi logika
- 🔓 Mengekstrak gambar secret dari gambar stego
- 💾 Menyimpan hasil embedding dan ekstraksi
- 📊 Visualisasi gambar pada setiap tahap

## 📋 Prasyarat

Sebelum menjalankan notebook, pastikan Anda memiliki:

- 🐍 Python 3.7 atau versi lebih baru
- 📓 Jupyter Notebook atau JupyterLab
- 📚 Library Python: OpenCV, NumPy, Matplotlib
- 🖼️ Dua gambar JPEG untuk cover dan secret (ditempatkan di folder `Gambar/`)

## 🔧 Instalasi

1. **Clone repositori ini** (jika belum):
   ```bash
   git clone <url-repositori>
   cd TugasPengolahanGambar
   ```

2. **Buat virtual environment** (opsional tapi direkomendasikan):
   ```bash
   python -m venv .venv
   ```

3. **Aktivasi virtual environment**:
   - Pada Windows:
     ```bash
     .venv\Scripts\activate
     ```
   - Pada macOS/Linux:
     ```bash
     source .venv/bin/activate
     ```

4. **Install dependensi Python di virtual environment**:
   ```bash
   pip install opencv-python numpy matplotlib jupyter
   ```

5. **Siapkan gambar**:
   - Buat folder `Gambar/` jika belum ada
   - Letakkan gambar cover sebagai `img-1.jpeg`
   - Letakkan gambar secret sebagai `img-2.jpeg`

## 🚀 Cara Menjalankan

1. **Jalankan Jupyter Notebook**:
   ```bash
   jupyter notebook
   ```

2. **Buka notebook** `OperasiLogikaSteganografi.ipynb`

3. **Jalankan sel demi sel**:
   - Cell 1: Import libraries
   - Cell 2: Load gambar (pastikan path benar)
   - Cell 3: Tampilkan gambar asli
   - Cell 4: Definisi fungsi steganografi
   - Cell 5: Embedding secret
   - Cell 6: Tampilkan gambar stego
   - Cell 7: Ekstraksi secret
   - Cell 8: Tampilkan secret yang diekstrak
   - Cell 9: Simpan hasil (opsional)

4. **Periksa output** di setiap cell untuk memastikan proses berjalan lancar.

## 📖 Penjelasan Teknik

Notebook ini menggunakan metode steganografi berbasis bit:

- **Embedding**: Mengambil 4 bit MSB dari gambar cover dan 4 bit LSB dari gambar secret, kemudian menggabungkannya.
- **Ekstraksi**: Mengambil 4 bit LSB dari gambar stego dan menggesernya ke posisi MSB untuk mendapatkan gambar secret asli.

Operasi logika yang digunakan:
- `&` (AND) untuk masking bit
- `|` (OR) untuk menggabungkan bit
- `>>` (right shift) untuk menggeser bit

## 📁 Struktur Proyek

```
TugasPengolahanGambar/
├── OperasiLogikaSteganografi.ipynb  # Notebook utama
├── README.md                         # Dokumentasi ini
├── Gambar/                           # Folder untuk gambar input
│   ├── img-1.jpeg                    # Gambar cover
│   └── img-2.jpeg                    # Gambar secret
├── stego_image.jpg                   # Output gambar stego (dihasilkan)
└── extracted_secret.jpg              # Output secret diekstrak (dihasilkan)
```

## 📝 Catatan

- ⚠️ Pastikan ukuran gambar cover dan secret kompatibel; notebook akan melakukan resize otomatis jika berbeda.
- 🔍 Teknik ini menggunakan 4 bit LSB/MSB; dapat dimodifikasi untuk presisi yang berbeda.
- 🛡️ Steganografi ini adalah teknik sederhana dan mungkin tidak aman untuk aplikasi keamanan tinggi.
- 📈 Untuk pengembangan lebih lanjut, pertimbangkan teknik steganografi yang lebih canggih seperti DCT atau DWT.

## 📄 Lisensi

Proyek ini dibuat untuk tujuan edukasi dalam mata kuliah Pengolahan Citra Digital. Gunakan sesuai kebutuhan Anda.
