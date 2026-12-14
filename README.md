<div align="center">

# 📘 Student Performance ML

### Analisis Faktor Sosial, Keluarga, dan Kebiasaan Belajar serta Prediksi Nilai Akhir Siswa

**Multiple Linear Regression vs Random Forest Regressor**  
*Student Performance Dataset — UCI Machine Learning Repository*

<br>

![Python](https://img.shields.io/badge/Python-3.9%2B-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-Web%20App-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-Machine%20Learning-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-150458?style=for-the-badge&logo=pandas&logoColor=white)

![Dataset](https://img.shields.io/badge/Dataset-UCI%20Student%20Performance-0A7B83?style=flat-square)
![Observasi](https://img.shields.io/badge/Observasi-649%20siswa-5B6B8C?style=flat-square)
![Input](https://img.shields.io/badge/Fitur%20Prediksi-9-2F6FD0?style=flat-square)
![Model](https://img.shields.io/badge/Model%20Terpilih-Multiple%20Linear%20Regression-2F6FD0?style=flat-square)
![R2](https://img.shields.io/badge/R²-0.8608-168B55?style=flat-square)

</div>

---

## 📑 Daftar Isi

1. [Ringkasan Proyek](#-ringkasan-proyek)
2. [Latar Belakang](#-latar-belakang)
3. [Tujuan dan Ruang Lingkup](#-tujuan-dan-ruang-lingkup)
4. [Fitur Aplikasi](#-fitur-aplikasi)
5. [Panduan Penggunaan](#-panduan-penggunaan-aplikasi)
6. [Dataset](#-dataset)
7. [Variabel Penelitian](#-variabel-penelitian)
8. [Persiapan Data](#-persiapan-data)
9. [EDA dan Uji Statistik](#-eda-dan-uji-statistik)
10. [Pemodelan](#-pemodelan)
11. [Evaluasi Model](#-evaluasi-model)
12. [Feature Importance](#-feature-importance-random-forest)
13. [Alur dan Arsitektur Sistem](#-alur-dan-arsitektur-sistem)
14. [Struktur Repository](#-struktur-repository)
15. [Cara Menjalankan Secara Lokal](#-cara-menjalankan-secara-lokal)
16. [Deploy ke Streamlit Community Cloud](#-deploy-ke-streamlit-community-cloud)
17. [Rekomendasi Berbasis Data](#-rekomendasi-berbasis-data)
18. [Batasan dan Catatan Etis](#-batasan-dan-catatan-etis)
19. [FAQ](#-faq)
20. [Tim Penyusun](#-tim-penyusun)
21. [Referensi](#-referensi)
22. [Lisensi dan Penggunaan](#-lisensi-dan-penggunaan)

---

## ✨ Ringkasan Proyek

**Student Performance ML** (aplikasi **PrediksiG3**) merupakan proyek Data Science untuk menganalisis faktor-faktor yang berkaitan dengan prestasi akademik siswa dan membangun model prediksi nilai akhir (**G3**, skala 0–20).

Penelitian menggunakan *Student Performance Dataset* dari UCI Machine Learning Repository, khususnya data mata pelajaran Bahasa Portugis (`student-por.csv`). Tahapan proyek meliputi *Data Understanding*, *Data Preparation*, *Exploratory Data Analysis* (EDA), pengujian statistik, pemodelan regresi, evaluasi, dan implementasi model ke aplikasi web menggunakan Streamlit.

**Perubahan penting pada eksperimen terbaru:** model prediksi menggunakan **9 fitur input**, yaitu G1, G2, `studytime`, `absences`, `failures`, `Medu`, `Fedu`, `famsup`, dan `schoolsup`. G1 dan G2 merupakan nilai periode sebelumnya. Dengan demikian, model memperkirakan G3 **setelah nilai periode pertama dan kedua tersedia**.

| Informasi | Keterangan |
|---|---|
| Target prediksi | `G3` — nilai akhir Bahasa Portugis, skala 0–20 |
| Dataset | `student-por.csv` |
| Jumlah observasi | 649 siswa |
| Jumlah atribut dataset | 33 atribut |
| Fitur input model | 9 fitur: 7 numerik dan 2 kategorikal |
| Algoritma | Multiple Linear Regression dan Random Forest Regressor |
| Model terpilih | Multiple Linear Regression |
| Evaluasi | Data testing 20% dan 5-Fold Cross Validation pada data training |
| Antarmuka | Aplikasi web Streamlit |

### Hasil evaluasi utama

| Metrik | Multiple Linear Regression | Random Forest Regressor |
|---|---:|---:|
| MAE | **0,7494** | 0,7495 |
| RMSE | **1,1650** | 1,2414 |
| R² | **0,8608** | 0,8420 |
| Rata-rata CV RMSE | **1,2803** | 1,3061 |
| Std CV RMSE | 0,2682 | **0,2374** |

Multiple Linear Regression dipilih sebagai model deployment karena menghasilkan MAE, RMSE, dan rata-rata CV RMSE yang lebih rendah serta R² data testing yang lebih tinggi. Random Forest memiliki standar deviasi CV RMSE yang sedikit lebih rendah.

> **Penting:** R² sebesar 0,8608 bukan berarti akurasi klasifikasi 86,08%. Nilai tersebut menunjukkan bahwa model dapat menjelaskan sekitar 86,08% variasi G3 pada data testing dalam skenario prediksi setelah G1 dan G2 tersedia. Hasil prediksi tetap merupakan estimasi, bukan nilai resmi siswa.

---

## 🎓 Latar Belakang

Prestasi akademik siswa dapat berkaitan dengan berbagai karakteristik, seperti kebiasaan belajar, tingkat kehadiran, riwayat kegagalan akademik, kondisi keluarga, dukungan pendidikan, dan pencapaian akademik pada periode sebelumnya. Analisis berbasis data dapat membantu menggambarkan keterkaitan faktor-faktor tersebut dan mendukung evaluasi pembelajaran.

Proyek ini memiliki dua fokus yang saling melengkapi:

1. **Analisis hubungan:** mengeksplorasi keterkaitan faktor sosial, keluarga, dan kebiasaan belajar dengan nilai akhir G3.
2. **Pemodelan prediksi:** memperkirakan G3 menggunakan sembilan fitur, termasuk nilai akademik periode sebelumnya G1 dan G2.

### Pemangku kepentingan

| Pemangku kepentingan | Kebutuhan |
|---|---|
| Kepala sekolah | Informasi pendukung untuk mengevaluasi program pendidikan |
| Guru | Gambaran perkembangan akademik siswa |
| Guru BK | Informasi tambahan untuk merencanakan pendampingan |
| Orang tua | Gambaran mengenai perkembangan belajar anak |

---

## 🎯 Tujuan dan Ruang Lingkup

### Tujuan

- Memahami karakteristik dan struktur Student Performance Dataset.
- Menggambarkan distribusi nilai akhir siswa (G3).
- Menganalisis hubungan faktor belajar, kehadiran, riwayat kegagalan, pendidikan orang tua, dan dukungan pendidikan dengan G3.
- Menganalisis hubungan G1 dan G2 dengan G3.
- Membandingkan performa Multiple Linear Regression dan Random Forest Regressor.
- Mengimplementasikan model terpilih ke aplikasi Streamlit sebagai alat estimasi.

### Ruang lingkup

- Dataset yang digunakan adalah data Bahasa Portugis (`student-por.csv`), bukan gabungan dataset Matematika.
- Dataset berisi 649 observasi dan 33 atribut dari dua sekolah menengah di Portugal.
- Analisis statistik menunjukkan hubungan atau perbedaan distribusi, bukan hubungan sebab-akibat.
- Skenario prediksi adalah memperkirakan G3 **setelah G1 dan G2 tersedia**.
- Hasil tidak otomatis dapat digeneralisasikan untuk siswa di Indonesia.

---

## 🚀 Fitur Aplikasi

Aplikasi PrediksiG3 menggunakan model Multiple Linear Regression terpilih dan menerima sembilan input berikut.

| Fitur | Keterangan |
|---|---|
| Input nilai akademik sebelumnya | G1 dan G2 |
| Input kebiasaan belajar | `studytime` |
| Input kehadiran | `absences` |
| Input riwayat akademik | `failures` |
| Input pendidikan orang tua | `Medu` dan `Fedu` |
| Input dukungan pendidikan | `famsup` dan `schoolsup` |
| Prediksi nilai akhir | Estimasi G3 pada skala 0–20 |
| Validasi input | Membatasi nilai berdasarkan rentang data yang digunakan |
| Informasi model | Menampilkan model prediksi dan catatan keterbatasan hasil |

Jika fitur visualisasi, simulasi, atau ekspor tersedia pada versi `app.py` yang digunakan, tangkapan layar dan penjelasannya dapat ditambahkan di bagian ini.

<!-- Tambahkan screenshot aplikasi jika sudah tersedia di repository.
<p align="center">
  <img src="assets/screenshot-beranda.png" width="48%" alt="Beranda aplikasi PrediksiG3">
  <img src="assets/screenshot-prediksi.png" width="48%" alt="Form prediksi PrediksiG3">
</p>
-->

---

## 🧭 Panduan Penggunaan Aplikasi

1. Jalankan aplikasi Streamlit.
2. Masukkan nilai akademik periode pertama (**G1**) dan periode kedua (**G2**) pada rentang 0–20.
3. Pilih kategori waktu belajar (`studytime`).
4. Masukkan jumlah ketidakhadiran (`absences`) dan riwayat kegagalan akademik (`failures`).
5. Pilih tingkat pendidikan ibu (`Medu`) dan ayah (`Fedu`).
6. Tentukan status dukungan keluarga (`famsup`) dan sekolah (`schoolsup`).
7. Jalankan prediksi dan baca estimasi nilai akhir G3 yang dihasilkan model.

### Arti kode kategori

| Variabel | Kode | Arti |
|---|---|---|
| `studytime` | 1 | Kurang dari 2 jam per minggu |
|  | 2 | 2–5 jam per minggu |
|  | 3 | 5–10 jam per minggu |
|  | 4 | Lebih dari 10 jam per minggu |
| `failures` | 0–3 | Jumlah kegagalan kelas sebelumnya yang tercatat |
| `Medu` / `Fedu` | 0 | Tidak pernah mengenyam pendidikan formal |
|  | 1 | Pendidikan dasar (sekitar kelas 4) |
|  | 2 | Pendidikan kelas 5 sampai kelas 9 |
|  | 3 | Pendidikan menengah |
|  | 4 | Pendidikan tinggi |
| `famsup` / `schoolsup` | yes | Dukungan tercatat ada |
|  | no | Dukungan tercatat tidak ada |
| `absences` | 0–32 | Jumlah ketidakhadiran pada rentang data yang digunakan |
| `G1` / `G2` | 0–20 | Nilai akademik periode pertama dan kedua |

> Pilihan `yes` dan `no` hanya menggambarkan status dukungan yang tercatat dalam dataset. Pilihan `yes` tidak otomatis menghasilkan estimasi G3 yang lebih tinggi karena model mempelajari pola dari data.

---

## 📦 Dataset

Dataset diperoleh dari **UCI Machine Learning Repository**.

| Informasi | Keterangan |
|---|---|
| Nama dataset | Student Performance |
| File utama | `student-por.csv` |
| Mata pelajaran | Bahasa Portugis |
| Jumlah observasi | 649 siswa |
| Jumlah atribut | 33 kolom |
| Tipe data yang terbaca | 17 object dan 16 integer |
| Wilayah | Dua sekolah menengah di Portugal |
| Format sumber | CSV, pemisah titik koma (`;`) |
| Target | `G3`, nilai akhir siswa (0–20) |
| Missing values | 0 |
| Baris duplikat identik seluruh atribut | 0 |

Dataset Matematika (`student-mat.csv`, 395 observasi) tidak digabungkan dalam analisis utama.

**Sumber:** [UCI Machine Learning Repository – Student Performance](https://archive.ics.uci.edu/dataset/320/student+performance) · [DOI: 10.24432/C5TG7T](https://doi.org/10.24432/C5TG7T).

---

## 🧩 Variabel Penelitian

Terdapat dua kelompok penggunaan variabel. Pemisahan ini penting agar analisis hubungan pada EDA tidak tertukar dengan fitur yang digunakan khusus untuk pemodelan prediksi.

### A. Variabel fokus analisis hubungan

Analisis hubungan faktor sosial, keluarga, dan kebiasaan belajar menggunakan tujuh faktor berikut terhadap nilai akhir G3. G1 dan G2 juga dianalisis secara terpisah untuk melihat hubungannya dengan G3.

| Variabel | Keterangan |
|---|---|
| `studytime` | Waktu belajar siswa per minggu |
| `absences` | Jumlah ketidakhadiran siswa |
| `failures` | Jumlah kegagalan kelas sebelumnya |
| `Medu` | Tingkat pendidikan ibu |
| `Fedu` | Tingkat pendidikan ayah |
| `famsup` | Dukungan pendidikan dari keluarga |
| `schoolsup` | Dukungan pendidikan tambahan dari sekolah |
| `G1` | Nilai akademik periode pertama |
| `G2` | Nilai akademik periode kedua |
| `G3` | Nilai akhir siswa |

### B. Fitur untuk pemodelan prediksi

Model menggunakan **9 fitur input** dan satu target.

| No. | Peran | Variabel | Keterangan | Jenis fitur |
|---:|---|---|---|---|
| 1 | Input | `G1` | Nilai periode pertama | Numerik |
| 2 | Input | `G2` | Nilai periode kedua | Numerik |
| 3 | Input | `studytime` | Waktu belajar mingguan | Numerik/ordinal |
| 4 | Input | `absences` | Jumlah ketidakhadiran | Numerik |
| 5 | Input | `failures` | Riwayat kegagalan akademik | Numerik |
| 6 | Input | `Medu` | Pendidikan ibu | Numerik/ordinal |
| 7 | Input | `Fedu` | Pendidikan ayah | Numerik/ordinal |
| 8 | Input | `famsup` | Dukungan keluarga | Kategorikal |
| 9 | Input | `schoolsup` | Dukungan sekolah | Kategorikal |
| — | Target | `G3` | Nilai akhir yang diprediksi | Numerik |

> **Skenario prediksi:** pengguna harus sudah memiliki nilai G1 dan G2. Model tidak dirancang untuk memperkirakan G3 sebelum nilai periode pertama dan kedua tersedia.

### Data dictionary ringkas

| Atribut | Tipe | Deskripsi |
|---|---|---|
| `school` | Kategorikal | Sekolah siswa: GP atau MS |
| `sex` | Kategorikal | Jenis kelamin: F atau M |
| `age` | Numerik | Usia siswa |
| `address` | Kategorikal | Tempat tinggal: U (perkotaan) atau R (pedesaan) |
| `famsize` | Kategorikal | Ukuran keluarga |
| `Pstatus` | Kategorikal | Status tinggal orang tua |
| `Medu` | Ordinal | Tingkat pendidikan ibu, skala 0–4 |
| `Fedu` | Ordinal | Tingkat pendidikan ayah, skala 0–4 |
| `Mjob` | Kategorikal | Pekerjaan ibu |
| `Fjob` | Kategorikal | Pekerjaan ayah |
| `reason` | Kategorikal | Alasan memilih sekolah |
| `guardian` | Kategorikal | Wali siswa |
| `traveltime` | Ordinal | Waktu perjalanan ke sekolah |
| `studytime` | Ordinal | Waktu belajar mingguan, skala 1–4 |
| `failures` | Numerik | Jumlah kegagalan kelas sebelumnya |
| `schoolsup` | Kategorikal | Dukungan pendidikan sekolah |
| `famsup` | Kategorikal | Dukungan pendidikan keluarga |
| `paid` | Kategorikal | Kelas tambahan berbayar |
| `activities` | Kategorikal | Kegiatan ekstrakurikuler |
| `nursery` | Kategorikal | Riwayat pendidikan prasekolah |
| `higher` | Kategorikal | Keinginan melanjutkan pendidikan tinggi |
| `internet` | Kategorikal | Akses internet di rumah |
| `romantic` | Kategorikal | Status hubungan romantis |
| `famrel` | Ordinal | Kualitas hubungan keluarga, skala 1–5 |
| `freetime` | Ordinal | Waktu luang setelah sekolah, skala 1–5 |
| `goout` | Ordinal | Frekuensi keluar bersama teman, skala 1–5 |
| `Dalc` | Ordinal | Konsumsi alkohol pada hari kerja, skala 1–5 |
| `Walc` | Ordinal | Konsumsi alkohol pada akhir pekan, skala 1–5 |
| `health` | Ordinal | Kondisi kesehatan, skala 1–5 |
| `absences` | Numerik | Jumlah ketidakhadiran |
| `G1` | Numerik | Nilai periode pertama |
| `G2` | Numerik | Nilai periode kedua |
| `G3` | Numerik | Nilai akhir siswa |

---

## 🧹 Persiapan Data

Tahap persiapan data dilakukan agar dataset dapat digunakan secara konsisten pada analisis statistik dan pemodelan.

1. Membaca file `student-por.csv` menggunakan Pandas.
2. Memeriksa dimensi dataset, nama kolom, dan tipe data.
3. Memeriksa missing values dan baris duplikat identik.
4. Memeriksa rentang nilai dan konsistensi kategori.
5. Mempertahankan G1, G2, dan G3 dalam dataset.
6. Memisahkan variabel sesuai tujuan analisis dan pemodelan.
7. Melakukan One-Hot Encoding pada `famsup` dan `schoolsup` ketika pemodelan.
8. Melakukan StandardScaler pada variabel numerik untuk Multiple Linear Regression.

### Statistik deskriptif variabel utama

| Variabel | Minimum | Maksimum | Rata-rata | Median |
|---|---:|---:|---:|---:|
| `age` | 15 | 22 | 16,74 | 17 |
| `studytime` | 1 | 4 | 1,93 | 2 |
| `absences` | 0 | 32 | 3,66 | 2 |
| `G1` | 0 | 19 | 11,40 | 11 |
| `G2` | 0 | 19 | 11,57 | 11 |
| `G3` | 0 | 19 | 11,91 | 12 |

Standar deviasi G3 adalah 3,23.

### Catatan pemeriksaan duplikasi

Pemeriksaan terhadap seluruh 33 atribut menunjukkan tidak ada baris duplikat identik. Pada subset yang hanya memuat sembilan fitur dan target, terdapat beberapa kombinasi nilai yang berulang. Kombinasi tersebut tidak otomatis menunjukkan bahwa siswa yang sama tercatat dua kali karena atribut lain pada dataset lengkap dapat berbeda.

---

## 🔍 EDA dan Uji Statistik

Analisis dilakukan melalui pendekatan univariat, bivariat, dan multivariat. Korelasi Spearman digunakan untuk variabel numerik/ordinal, sedangkan Mann-Whitney U digunakan untuk membandingkan dua kelompok independen pada variabel dukungan keluarga dan sekolah. Penyesuaian Holm diterapkan pada sembilan pengujian statistik dengan taraf signifikansi α = 0,05.

### Karakteristik umum siswa

| Atribut | Kategori | Jumlah | Persentase |
|---|---|---:|---:|
| Sekolah | GP | 423 | 65,18% |
|  | MS | 226 | 34,82% |
| Jenis kelamin | Perempuan | 383 | 59,01% |
|  | Laki-laki | 266 | 40,99% |
| Tempat tinggal | Perkotaan | 452 | 69,65% |
|  | Pedesaan | 197 | 30,35% |

### Distribusi nilai akhir G3

| Kelompok nilai | Jumlah siswa | Persentase |
|---|---:|---:|
| 0–9 | 100 | 15,41% |
| 10–14 | 418 | 64,41% |
| 15–20 | 131 | 20,18% |

Pengelompokan tersebut hanya digunakan untuk mempermudah visualisasi dan bukan merupakan batas kelulusan resmi.

### Kebiasaan belajar dan riwayat akademik

**Distribusi waktu belajar**

| Kategori waktu belajar | Jumlah | Persentase |
|---|---:|---:|
| Kurang dari 2 jam | 212 | 32,67% |
| 2–5 jam | 305 | 47,00% |
| 5–10 jam | 97 | 14,95% |
| Lebih dari 10 jam | 35 | 5,39% |

**Distribusi riwayat kegagalan**

| Jumlah kegagalan | Jumlah siswa | Persentase |
|---:|---:|---:|
| 0 | 549 | 84,59% |
| 1 | 70 | 10,79% |
| 2 | 16 | 2,47% |
| 3 | 14 | 2,16% |

### Hubungan faktor dengan G3

| Variabel | Metode | Koefisien / p-value | Interpretasi |
|---|---|---:|---|
| `G1` | Spearman | ρ = 0,8833; p < 0,001 | Positif sangat kuat |
| `G2` | Spearman | ρ = 0,9445; p < 0,001 | Positif sangat kuat |
| `studytime` | Spearman | ρ = 0,2747; p < 0,001 | Positif, lemah |
| `absences` | Spearman | ρ = −0,1585; p < 0,001 | Negatif, lemah |
| `failures` | Spearman | ρ = −0,4484; p < 0,001 | Negatif, relatif sedang |
| `Medu` | Spearman | ρ = 0,2839; p < 0,001 | Positif, lemah |
| `Fedu` | Spearman | ρ = 0,2346; p < 0,001 | Positif, lemah |
| `famsup` | Mann-Whitney U | p = 0,4549; Holm = 0,4549 | Tidak signifikan |
| `schoolsup` | Mann-Whitney U | p = 0,0261; Holm = 0,0522 | Tidak signifikan setelah Holm |

Nilai G2 memiliki korelasi paling kuat dengan G3 di antara variabel yang diuji. Hasil tersebut mendukung penggunaan G1 dan G2 sebagai fitur untuk skenario prediksi setelah nilai periode sebelumnya tersedia.

### Rata-rata G3 berdasarkan kelompok

| Waktu belajar | Rata-rata G3 |
|---|---:|
| Kurang dari 2 jam | 10,84 |
| 2–5 jam | 12,09 |
| 5–10 jam | 13,23 |
| Lebih dari 10 jam | 13,06 |

| Jumlah kegagalan | Rata-rata G3 |
|---:|---:|
| 0 | 12,51 |
| 1 | 8,64 |
| 2 | 8,81 |
| 3 | 8,07 |

| Jumlah ketidakhadiran | Rata-rata G3 |
|---|---:|
| 0 kali | 12,04 |
| 1–3 kali | 12,12 |
| 4–10 kali | 11,91 |
| Lebih dari 10 kali | 10,65 |

### Matriks korelasi Spearman

| Variabel | G1 | G2 | Studytime | Absences | Failures | Medu | Fedu | G3 |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| G1 | 1,0000 | 0,8931 | 0,2714 | −0,1704 | −0,4324 | 0,2764 | 0,2350 | 0,8833 |
| G2 | 0,8931 | 1,0000 | 0,2593 | −0,1639 | −0,4357 | 0,2856 | 0,2463 | 0,9445 |
| Studytime | 0,2714 | 0,2593 | 1,0000 | −0,1169 | −0,1603 | 0,0984 | 0,0691 | 0,2747 |
| Absences | −0,1704 | −0,1639 | −0,1169 | 1,0000 | 0,1209 | −0,0060 | 0,0320 | −0,1585 |
| Failures | −0,4324 | −0,4357 | −0,1603 | 0,1209 | 1,0000 | −0,2082 | −0,1613 | −0,4484 |
| Medu | 0,2764 | 0,2856 | 0,0984 | −0,0060 | −0,2082 | 1,0000 | 0,6472 | 0,2839 |
| Fedu | 0,2350 | 0,2463 | 0,0691 | 0,0320 | −0,1613 | 0,6472 | 1,0000 | 0,2346 |
| G3 | 0,8833 | 0,9445 | 0,2747 | −0,1585 | −0,4484 | 0,2839 | 0,2346 | 1,0000 |

**Interpretasi:** semua hasil analisis menunjukkan hubungan atau perbedaan distribusi, bukan bukti sebab-akibat. Korelasi tinggi antara G1, G2, dan G3 juga perlu dipahami dalam konteks bahwa ketiganya merupakan nilai akademik pada periode yang berurutan.

---

## 🤖 Pemodelan

### Fitur dan target

- **X (fitur input):** `G1`, `G2`, `studytime`, `absences`, `failures`, `Medu`, `Fedu`, `famsup`, `schoolsup`.
- **y (target):** `G3`.
- **Jumlah fitur:** 9.

### Pembagian data

Dataset dibagi menggunakan `train_test_split` dengan `test_size=0.20` dan `random_state=42`.

| Jenis data | Persentase | Jumlah observasi |
|---|---:|---:|
| Training | 80% | 519 |
| Testing | 20% | 130 |
| **Total** | **100%** | **649** |

### Pipeline preprocessing

Kedua algoritma menggunakan fitur input yang sama, tetapi preprocessing numeriknya berbeda.

| Komponen | Multiple Linear Regression | Random Forest Regressor |
|---|---|---|
| Fitur numerik | G1, G2, `studytime`, `absences`, `failures`, `Medu`, `Fedu` | Sama |
| Fitur kategorikal | `famsup`, `schoolsup` | Sama |
| Encoding kategorikal | One-Hot Encoding | One-Hot Encoding |
| Scaling numerik | StandardScaler | Tidak dilakukan (*passthrough*) |
| Estimator | `LinearRegression()` | `RandomForestRegressor()` |
| Parameter RF | — | `n_estimators=300`, `min_samples_leaf=2`, `random_state=42` |

Preprocessing ditempatkan di dalam `Pipeline` dan `ColumnTransformer` agar proses transformasi dipelajari dari data training dan diterapkan secara konsisten pada data testing.

### Skema proses pemodelan

```mermaid
flowchart TD
    A["student-por.csv<br/>649 observasi"] --> B["Pilih 9 fitur input dan target G3"]
    B --> C["train_test_split 80:20<br/>random_state=42"]
    C --> D["Data training<br/>519 observasi"]
    C --> E["Data testing<br/>130 observasi"]
    D --> F["Preprocessing dalam Pipeline"]
    F --> G["Multiple Linear Regression"]
    F --> H["Random Forest Regressor"]
    E --> I["Prediksi dan evaluasi"]
    G --> I
    H --> I
    I --> J["MAE, RMSE, R²<br/>dan 5-Fold CV"]
    J --> K["Pilih MLR berdasarkan<br/>rata-rata CV RMSE terendah"]
    K --> L["Latih ulang pada 649 data<br/>untuk deployment"]
    L --> M["Aplikasi Streamlit"]
```

---

## 📊 Evaluasi Model

Evaluasi dilakukan pada **130 observasi data testing**. Selain itu, 5-Fold Cross Validation dilakukan pada **data training** menggunakan `KFold(n_splits=5, shuffle=True, random_state=42)`. Skor validasi silang menggunakan RMSE.

### Perbandingan performa

| Model | MAE ↓ | RMSE ↓ | R² ↑ | Rata-rata CV RMSE ↓ | Std CV RMSE |
|---|---:|---:|---:|---:|---:|
| **Multiple Linear Regression** 🏆 | **0,7494** | **1,1650** | **0,8608** | **1,2803** | 0,2682 |
| Random Forest Regressor | 0,7495 | 1,2414 | 0,8420 | 1,3061 | **0,2374** |

Keterangan:

- **MAE:** rata-rata selisih absolut antara nilai aktual dan prediksi; semakin kecil semakin baik.
- **RMSE:** akar rata-rata kuadrat kesalahan; memberi penalti lebih besar pada kesalahan besar; semakin kecil semakin baik.
- **R²:** proporsi variasi target yang dapat dijelaskan model pada data uji; semakin mendekati 1 umumnya semakin baik.
- **CV RMSE:** rata-rata RMSE dari lima lipatan validasi silang pada data training.
- **Std CV RMSE:** simpangan baku RMSE antar-lipatan; nilai lebih kecil menunjukkan variasi skor antar-lipatan lebih rendah.

### Kesimpulan evaluasi

Multiple Linear Regression dipilih sebagai model utama karena memiliki MAE, RMSE, dan rata-rata CV RMSE yang sedikit lebih rendah serta R² data testing yang lebih tinggi daripada Random Forest Regressor. Perbedaan MAE kedua model sangat kecil, sehingga pemilihan model juga mempertimbangkan RMSE, R², dan validasi silang.

Nilai R² MLR sebesar 0,8608 menunjukkan sekitar 86,08% variasi G3 pada data testing dapat dijelaskan oleh model dengan sembilan fitur yang digunakan. Hasil ini berlaku untuk skenario setelah G1 dan G2 diketahui. Evaluasi menggunakan pembagian acak dari dataset yang sama, bukan pengujian eksternal pada sekolah atau wilayah lain.

---

## 🌲 Feature Importance Random Forest

Feature Importance digunakan untuk melihat kepentingan relatif fitur dalam model Random Forest Regressor. Hasil dari model yang dilatih pada data training adalah sebagai berikut.

| Peringkat | Fitur | Feature Importance |
|---:|---|---:|
| 1 | G2 | 0,8721 |
| 2 | `absences` | 0,0456 |
| 3 | G1 | 0,0277 |
| 4 | `Medu` | 0,0158 |
| 5 | `Fedu` | 0,0118 |
| 6 | `failures` | 0,0083 |
| 7 | `famsup` (yes) | 0,0080 |
| 8 | `studytime` | 0,0076 |
| 9 | `schoolsup` (yes) | 0,0032 |

G2 menjadi fitur dengan kepentingan relatif tertinggi pada model Random Forest. Hasil ini konsisten dengan analisis Spearman yang menunjukkan hubungan G2 dengan G3 sangat kuat. Namun, *feature importance* bukan ukuran pengaruh sebab-akibat dan tidak boleh ditafsirkan sebagai bukti bahwa mengubah satu fitur akan menyebabkan perubahan nilai G3.

---

## 🧩 Alur dan Arsitektur Sistem

### Alur aplikasi

```mermaid
flowchart LR
    A["Pengguna memasukkan 9 fitur"] --> B["Aplikasi menyusun DataFrame"]
    B --> C["Pipeline MLR tersimpan"]
    C --> D["Prediksi G3"]
    D --> E["Tampilkan estimasi nilai akhir"]
    E --> F["Informasi bahwa hasil adalah estimasi"]
```

### Deployment model

Setelah pemilihan model dilakukan berdasarkan evaluasi, pipeline Multiple Linear Regression disalin dan dilatih ulang menggunakan seluruh 649 observasi untuk menghasilkan artefak deployment `model_prediksi_prestasi_siswa.joblib`. Nilai evaluasi tetap mengacu pada pengujian yang dilakukan sebelumnya dengan data testing yang dipisahkan.

Aplikasi memuat artefak tersebut menggunakan `joblib`, kemudian menyusun sembilan input sesuai urutan fitur ketika model dilatih. Pipeline menyertakan preprocessing sehingga input kategorikal `yes/no` dapat diproses melalui One-Hot Encoding.

### Contoh pemanggilan model melalui Python

```python
import joblib
import pandas as pd

artifact = joblib.load("model_prediksi_prestasi_siswa.joblib")
model = artifact["model"]
fitur_model = artifact["fitur"]

siswa = pd.DataFrame([{
    "G1": 11.0,
    "G2": 12.0,
    "studytime": 2,
    "absences": 2,
    "failures": 0,
    "Medu": 2,
    "Fedu": 2,
    "famsup": "yes",
    "schoolsup": "no"
}])

# Pastikan urutan kolom sama dengan urutan fitur saat training.
siswa = siswa[fitur_model]
prediksi_g3 = model.predict(siswa)[0]
prediksi_g3 = min(20.0, max(0.0, float(prediksi_g3)))

print(f"Estimasi G3: {prediksi_g3:.2f} / 20")
```

---

## 📁 Struktur Repository

Nama repository GitHub yang digunakan: **`student-performance-ml`**.

```text
student-performance-ml/
├── app.py
├── assets/
├── model_prediksi_prestasi_siswa.joblib
├── requirements.txt
├── student_por_prepared.csv
├── DATA_SCIENSE_REVISI_LENGKAP_BAB_II_V_G1_G2.ipynb
├── hasil_analisis_bab_III.xlsx
├── hasil_modeling_bab_IV.xlsx
├── hasil_evaluasi_bab_V.xlsx
├── evaluasi_model_bab_V.csv
├── prediksi_testing_bab_V.csv
└── README.md
```

| Berkas/folder | Fungsi |
|---|---|
| `app.py` | Aplikasi web Streamlit untuk memasukkan sembilan fitur dan memperkirakan G3 |
| `assets/` | Aset visual yang digunakan aplikasi |
| `model_prediksi_prestasi_siswa.joblib` | Artefak pipeline model terpilih untuk deployment |
| `requirements.txt` | Daftar dependensi Python |
| `student_por_prepared.csv` | Dataset yang telah disiapkan |
| `DATA_SCIENSE_REVISI_LENGKAP_BAB_II_V_G1_G2.ipynb` | Notebook analisis, pemodelan, evaluasi, dan deployment |
| `hasil_analisis_bab_III.xlsx` | Hasil EDA dan uji statistik |
| `hasil_modeling_bab_IV.xlsx` | Hasil pembagian data, prediksi, koefisien MLR, dan Feature Importance RF |
| `hasil_evaluasi_bab_V.xlsx` | Ringkasan evaluasi, validasi silang, korelasi, dan rekomendasi |
| `evaluasi_model_bab_V.csv` | Ringkasan metrik evaluasi |
| `prediksi_testing_bab_V.csv` | Hasil prediksi pada data testing |

Sesuaikan nama file notebook atau file hasil jika nama di folder lokal berbeda. Hindari mengunggah file lingkungan virtual (`.venv/`), cache, kredensial, atau data pribadi.

---

## 💻 Cara Menjalankan Secara Lokal

### Prasyarat

- Python 3.9 atau lebih baru.
- Git.
- Koneksi internet saat memasang dependensi.

### 1. Clone repository

Ganti `<USERNAME_GITHUB>` dengan username GitHub pemilik repository.

```bash
git clone https://github.com/<USERNAME_GITHUB>/student-performance-ml.git
cd student-performance-ml
```

### 2. Buat virtual environment

**Windows PowerShell:**

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
```

**macOS/Linux:**

```bash
python3 -m venv .venv
source .venv/bin/activate
```

### 3. Pasang dependensi

```bash
python -m pip install --upgrade pip
pip install -r requirements.txt
```

### 4. Jalankan aplikasi

```bash
streamlit run app.py
```

Aplikasi biasanya dapat diakses melalui alamat lokal:

```text
http://localhost:8501
```

### Pemecahan masalah

| Masalah | Penyebab umum | Solusi |
|---|---|---|
| File model tidak ditemukan | File `.joblib` tidak ada di lokasi yang dicari aplikasi | Letakkan file model sesuai `MODEL_PATH` pada `app.py` |
| Model gagal dimuat | Versi scikit-learn/joblib berbeda atau artefak rusak | Gunakan versi dependensi yang sama dengan lingkungan training dan buat ulang artefak bila perlu |
| Prediksi gagal | Nama atau urutan kolom input tidak sesuai | Pastikan sembilan fitur dan urutannya sama dengan artefak model |
| `ModuleNotFoundError` | Dependensi belum terpasang | Jalankan `pip install -r requirements.txt` pada environment aktif |
| Aplikasi tidak berjalan | Environment belum aktif atau perintah dijalankan dari folder yang salah | Aktifkan `.venv`, lalu jalankan perintah dari folder repository |

> **Catatan kompatibilitas:** model `.joblib` disimpan menggunakan versi library tertentu. Untuk menghindari masalah saat memuat model, samakan versi scikit-learn dan joblib di lingkungan deployment dengan versi yang digunakan saat artefak dibuat. Periksa `requirements.txt` sebelum deploy.

---

## 🌐 Deploy ke Streamlit Community Cloud

1. Pastikan repository GitHub berisi `app.py`, `model_prediksi_prestasi_siswa.joblib`, dan `requirements.txt`.
2. Pastikan nama file model dan lokasi `MODEL_PATH` di `app.py` sudah sesuai.
3. Buka [Streamlit Community Cloud](https://share.streamlit.io/) dan masuk menggunakan GitHub.
4. Pilih **Create app**.
5. Pilih repository `student-performance-ml`, branch `main`, dan file utama `app.py`.
6. Klik **Deploy**.
7. Setelah aplikasi berhasil dijalankan, tambahkan tautan aplikasi ke README pada bagian ini.

> Jangan mengunggah token, password, file `.env`, atau informasi pribadi. Pastikan juga penggunaan dataset dan file yang dipublikasikan mengikuti ketentuan sumbernya.

**Tautan aplikasi:** *Tambahkan URL Streamlit setelah deployment berhasil.*

---

## 💡 Rekomendasi Berbasis Data

| Temuan | Rekomendasi |
|---|---|
| G1 dan G2 memiliki hubungan positif sangat kuat dengan G3 | Gunakan nilai periode sebelumnya sebagai informasi pemantauan sebelum nilai akhir ditetapkan |
| `failures` berhubungan negatif dengan G3 (ρ = −0,4484) | Berikan pendampingan akademik kepada siswa yang memiliki riwayat kegagalan |
| `studytime` berhubungan positif dengan G3 (ρ = 0,2747) | Dorong kebiasaan belajar yang teratur dan sesuai kebutuhan siswa |
| `absences` berhubungan negatif dengan G3 (ρ = −0,1585) | Pantau pola kehadiran dan identifikasi kendala yang menyebabkan ketidakhadiran |
| `Medu` dan `Fedu` berhubungan positif dengan G3 | Libatkan keluarga sebagai mitra pendukung pembelajaran tanpa menjadikannya penentu tunggal |
| Hasil prediksi merupakan estimasi | Gunakan prediksi sebagai informasi pendukung, bukan dasar tunggal keputusan akademik |

---

## 🔒 Batasan dan Catatan Etis

- **Bukan hubungan sebab-akibat.** Korelasi dan hasil uji statistik menunjukkan hubungan atau perbedaan distribusi, bukan pengaruh langsung.
- **Skenario prediksi bersyarat.** Model membutuhkan G1 dan G2, sehingga prediksi hanya dilakukan setelah kedua nilai periode sebelumnya tersedia.
- **Dataset dari Portugal.** Data berasal dari dua sekolah menengah di Portugal. Hasil tidak otomatis berlaku untuk sekolah di Indonesia.
- **Bukan pengujian eksternal.** Evaluasi dilakukan dengan pemisahan data secara acak dari dataset yang sama; performa pada sekolah, periode, atau wilayah lain belum diuji.
- **Feature importance bukan kausalitas.** Nilai kepentingan fitur Random Forest hanya menunjukkan kontribusi relatif pada model.
- **Bukan penentu tunggal.** Hasil prediksi tidak boleh digunakan sebagai satu-satunya dasar untuk penilaian, penempatan, atau pemberian sanksi kepada siswa.
- **Hindari pelabelan siswa.** Estimasi rendah sebaiknya menjadi bahan evaluasi dan dukungan, bukan label permanen.
- **Privasi data.** Hindari memasukkan identitas atau informasi sensitif siswa ke aplikasi maupun file hasil ekspor.

---

## 🙋 FAQ

<details>
<summary><b>Apa itu G3?</b></summary>

G3 adalah nilai akhir siswa pada mata pelajaran Bahasa Portugis di dataset Student Performance, dengan skala 0 sampai 20. G3 menjadi target yang diprediksi oleh model.

</details>

<details>
<summary><b>Mengapa sekarang G1 dan G2 digunakan?</b></summary>

G1 dan G2 merupakan nilai akademik periode pertama dan kedua. Keduanya memiliki hubungan positif sangat kuat dengan G3, sehingga ditambahkan sebagai fitur untuk skenario prediksi setelah nilai periode sebelumnya tersedia.

</details>

<details>
<summary><b>Ada berapa fitur input pada model terbaru?</b></summary>

Ada sembilan fitur: G1, G2, `studytime`, `absences`, `failures`, `Medu`, `Fedu`, `famsup`, dan `schoolsup`.

</details>

<details>
<summary><b>Apakah model dapat memprediksi nilai akhir sebelum G1 dan G2 tersedia?</b></summary>

Tidak. Model versi ini dirancang untuk memperkirakan G3 setelah nilai periode pertama dan kedua tersedia. Model belum dievaluasi untuk skenario prediksi sebelum kedua nilai tersebut diketahui.

</details>

<details>
<summary><b>Mengapa Multiple Linear Regression dipilih?</b></summary>

Pada eksperimen ini, Multiple Linear Regression memiliki MAE, RMSE, dan rata-rata CV RMSE yang lebih rendah serta R² data testing yang lebih tinggi daripada Random Forest Regressor.

</details>

<details>
<summary><b>Apakah R² 0,8608 berarti akurasi model 86,08%?</b></summary>

Tidak. R² adalah koefisien determinasi yang menunjukkan proporsi variasi target yang dapat dijelaskan model pada data testing. Nilai tersebut bukan accuracy seperti pada tugas klasifikasi.

</details>

<details>
<summary><b>Apakah model bisa langsung digunakan untuk siswa di Indonesia?</b></summary>

Belum dapat dipastikan. Dataset berasal dari dua sekolah menengah di Portugal. Untuk penggunaan di Indonesia, model perlu diuji dan idealnya dilatih atau divalidasi menggunakan data lokal yang sesuai.

</details>

<details>
<summary><b>Apakah hasil prediksi merupakan nilai resmi siswa?</b></summary>

Tidak. Hasil prediksi merupakan estimasi model dan hanya dapat digunakan sebagai informasi pendukung evaluasi akademik.

</details>

---

## 👥 Tim Penyusun

**Kelompok 1 · Program Studi Informatika · Fakultas Ilmu Komputer · Universitas Jember · 2026**

| No. | Nama |
|---:|---|
| 1 | Daffa Gastia Prabaswara |
| 2 | Raditya Fahrizal Diandra |
| 3 | Rio Rhespaty A |
| 4 | Ahmad Nuhan T |
| 5 | Prayudha Afrizal Erlangga |

Proyek ini dikembangkan untuk memenuhi tugas **Ujian Akhir Semester (UAS) mata kuliah Data Science**.

---

## 📚 Referensi

1. Cortez, P. (2008). *Student Performance* [Dataset]. UCI Machine Learning Repository. https://doi.org/10.24432/C5TG7T
2. Cortez, P., & Silva, A. (2008). Using data mining to predict secondary school student performance. *Proceedings of the 5th Future Business Technology Conference (FUBUTEC 2008)*, 5–12. EUROSIS. https://www3.dsi.uminho.pt/pcortez/student.pdf
3. Chapman, P., Clinton, J., Kerber, R., Khabaza, T., Reinartz, T., Shearer, C., & Wirth, R. (2000). *CRISP-DM 1.0: Step-by-step data mining guide*. SPSS Inc.
4. Mahyudi, M., Endaryono, & Ristiawan. (2026). Predicting student final grades using Random Forest algorithms and Linear Regression. *Jurnal Sistem Cerdas, 8*(3), 441–448. https://doi.org/10.37396/jsc.v8i3.618
5. Virtanen, P., Gommers, R., Oliphant, T. E., et al. (2020). SciPy 1.0: Fundamental algorithms for scientific computing in Python. *Nature Methods, 17*, 261–272. https://doi.org/10.1038/s41592-019-0686-2
6. Streamlit. (n.d.). *Streamlit documentation*. https://docs.streamlit.io/

---

## 📄 Lisensi dan Penggunaan

- Proyek ini dibuat untuk keperluan akademik dalam rangka tugas UAS Data Science.
- Repository ini belum menyertakan berkas `LICENSE`. Tambahkan lisensi jika kode akan didistribusikan untuk penggunaan ulang secara resmi.
- Dataset Student Performance mengikuti ketentuan pada [halaman dataset UCI](https://archive.ics.uci.edu/dataset/320/student+performance). Cantumkan sitasi Cortez dan Silva (2008) saat menggunakan dataset.

<div align="center">

**Student Performance ML — PrediksiG3**  
Dari data akademik menjadi informasi pendukung evaluasi pembelajaran.

**Kelompok 1 · Informatika Universitas Jember**

</div>