# Klasifikasi Kategori Destinasi Wisata Indonesia dengan Supervised Learning

**Tugas Proyek Mata Kuliah Fundamental Data Science (FSD)**  
**Kelompok:** KlatenMakmurKlatenJayaKlatenSukses

---

## 1. Identitas & Pembagian Tugas Anggota Kelompok

| No | Nama Lengkap | NIM | Peran | Cakupan Tugas |
| :---: | :--- | :---: | :---: | :--- |
| 1 | **Hanafi Raihan Firmansyah Putra** | `25523052` | **Ketua** | Menyiapkan struktur awal notebook, identitas kelompok, profil dataset, dan rumusan masalah (**Langkah 1–3**), serta melakukan finalisasi notebook dan unggah ke repositori GitHub (**Langkah 10**). |
| 2 | **M. Naufal Allaam Najib** | `25523063` | Anggota | Melakukan prapemrosesan data (*missing value*, duplikat, seleksi fitur, *encoding*, *scaling*, *split* 80:20) dan Exploratory Data Analysis beserta visualisasi dan temuannya (**Langkah 4–5**). |
| 3 | **Purnama Annisa** | `25523279` | Anggota | Menjelaskan alasan pemilihan algoritma berdasarkan karakteristik dataset, merinci parameter, serta membangun dan melatih 2 model klasifikasi (**Langkah 6–7**). |
| 4 | **Fathin Nishrina Nurul Auliya** | `25523256` | Anggota | Mengevaluasi model pada data uji ke dalam tabel perbandingan (rata-rata *macro*), memeriksa generalisasi (*overfitting*/*underfitting*), serta menulis analisis, keterbatasan, saran perbaikan, dan kesimpulan (**Langkah 8–9**). |

---

## 2. Deskripsi Proyek & Rumusan Masalah

* **Masalah yang Diselesaikan:** Portal pariwisata digital dan pemerintah daerah terus menerima data destinasi wisata baru dari berbagai kota di Indonesia. Pelabelan kategori destinasi secara manual membutuhkan waktu lama dan rentan tidak konsisten antar-operator, padahal ketepatan kategori menentukan akurasi fitur pencarian dan filter wisata.
* **Tujuan Klasifikasi:** Membangun dan membandingkan dua model klasifikasi *supervised learning* multikelas (**Logistic Regression** dan **Random Forest**) untuk memprediksi kategori destinasi wisata (`Category`) berdasarkan fitur tabular destinasi, serta menentukan model terbaik pada data uji menggunakan evaluasi rata-rata *macro*.
* **Pengguna Hasil Model:**
  1. **Tim Kurasi Konten Platform Perjalanan Digital (OTA seperti Traveloka/Tiket.com):** Menggunakan prediksi model sebagai rekomendasi pelabelan otomatis saat destinasi baru didaftarkan sehingga filter pencarian wisatawan lebih akurat.
  2. **Dinas Pariwisata Daerah:** Memanfaatkan pengelompokan otomatis untuk memetakan komposisi jenis wisata di wilayahnya secara lebih cepat dan seragam.

---

## 3. Profil Dataset

* **Nama Dataset:** Indonesia Tourism Destination (`tourism_with_id.csv`)
* **Sumber:** [Kaggle — Indonesia Tourism Destination](https://www.kaggle.com/datasets/aprabowo/indonesia-tourism-destination)
* **Ukuran Data:** **437 baris** observasi destinasi wisata di 5 kota besar Indonesia (*Jakarta, Yogyakarta, Bandung, Semarang, Surabaya*) dan **13 kolom** awal (disaring menjadi **7 fitur asal** / **11 fitur akhir** setelah *One-Hot Encoding* dan **1 kolom target**).
* **Target Klasifikasi Multikelas (`Category` — 6 Kelas, Rasio Ketimpangan 9,0 : 1):**
  1. `Taman Hiburan`: 135 data (30,9%)
  2. `Budaya`: 117 data (26,8%)
  3. `Cagar Alam`: 106 data (24,3%)
  4. `Bahari`: 47 data (10,8%)
  5. `Tempat Ibadah`: 17 data (3,9%)
  6. `Pusat Perbelanjaan`: 15 data (3,4%)

---

## 4. Alur Metodologi & Kesepakatan Teknis

1. **Pembersihan & Seleksi Fitur:** Memverifikasi 0 baris duplikat, membuat indikator `Time_Missing` sebelum menangani 53,1% *missing value* pada `Time_Minutes`, serta membuang kolom tidak relevan (`Unnamed: 11`, `Unnamed: 12`, `Place_Id`, `Place_Name`, `Description`, `Coordinate`).
2. **Pembagian Data (*Train-Test Split*) Bebas *Data Leakage*:** Membagi data **80% latih (349 baris) : 20% uji (88 baris)** menggunakan `stratify=y` dan `random_state=25523052` (NIM Ketua) **sebelum** melakukan imputasi median (`60,0` menit dari data latih), *OneHotEncoder* (`City`), dan *StandardScaler* pada fitur numerik.
3. **Exploratory Data Analysis (EDA):** Analisis univariat dan bivariat melalui 4 visualisasi utama (distribusi kelas target, sebaran harga tiket `Price` skala *symlog*, sebaran `Rating`, serta *heatmap* komposisi `City` vs `Category`).
4. **Pemodelan Klasifikasi:**
   * **Logistic Regression (`model_lr`):** *Baseline* linear menggunakan data terstandardisasi (`X_train_scaled`) dengan `max_iter=1000`, `class_weight="balanced"`, dan `random_state=25523052`.
   * **Random Forest Classifier (`model_rf`):** Model *ensemble* non-linear menggunakan data skala asli (`X_train`) dengan `n_estimators=100`, `max_depth=10`, `class_weight="balanced"`, dan `random_state=25523052`.

---

## 5. Ringkasan Hasil Evaluasi & Generalisasi

Evaluasi difokuskan pada **Macro F1-Score** karena distribusi kelas target tidak seimbang:

| Model | Train Accuracy | Test Accuracy | Macro Precision (Uji) | Macro Recall (Uji) | Train Macro F1 | Test Macro F1 | Diagnosis Generalisasi |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| **Logistic Regression** | 0,4011 | 0,3295 | 0,2842 | 0,4875 | 0,3872 | 0,3099 | *Underfitting* |
| **Random Forest** | 0,9799 | **0,5455** | **0,5541** | **0,6619** | 0,9875 | **0,5918** | Terbaik di uji (*Overfitting*) |

**Kesimpulan Utama:**  
**Random Forest Classifier** terpilih sebagai model terbaik dengan **Macro F1-Score `0,5918`** dan **Accuracy `54,55%`** pada data uji, jauh melampaui *Logistic Regression* (`Macro F1 = 0,3099`), karena mampu menangkap pola non-linear antara koordinat geografis (`Lat`, `Long`), kota (`City`), dan harga tiket (`Price`). Model ini cocok digunakan sebagai sistem rekomendasi kategori awal (*human-in-the-loop*), dan dapat ditingkatkan lebih lanjut dengan ekstraksi teks **TF-IDF** dari nama serta deskripsi destinasi.

---

## 6. Struktur Repositori & Cara Menjalankan

```text
├── Tugas_FSD_Kelompok_KlatenMakmurKlatenJayaKlatenSukses.ipynb   # Notebook utama Google Colab (Langkah 1–10)
└── README.md                                                     # Dokumentasi ringkas proyek
