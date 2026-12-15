# SPK Prioritas Perbaikan Fasilitas Kelas dan Laboratorium

Aplikasi web Sistem Pendukung Keputusan (SPK) dengan metode Weighted Product
untuk menentukan prioritas perbaikan fasilitas kelas dan laboratorium.
Hasil perhitungan WP dipakai sebagai label untuk melatih model klasifikasi
(Decision Tree dan Backpropagation), sehingga pengguna cukup mengisi nilai
kriteria tanpa mengisi bobot.

Tugas UAS Berbasis Project, mata kuliah Sistem Informasi, Program Studi
Teknik Informatika, UIN Maulana Malik Ibrahim Malang.

## Anggota Kelompok
- Palmeda Abigail Yunta Paris 240605110191 
- Dhamar Abinaya Fikra 210605110186
- [ISI] Nama (NIM)

## Fitur
- Login berbasis peran
- Pengelolaan lokasi dan perangkat
- Pengelolaan kriteria, bobot, dan skala penilaian (berversi)
- Penilaian alternatif
- Perhitungan Weighted Product: vektor S, vektor V, peringkat, ekspor CSV
- Pembuatan dataset berlabel dari hasil WP
- Pelatihan dan perbandingan Decision Tree dan Backpropagation (split 70:30 dan 80:20)
- Mode prediksi dan pembanding dengan keputusan narasumber

## Teknologi
Rust, Leptos, Axum, PostgreSQL (Docker Compose)

## Artikel Acuan
- Bachriwindi dkk. (2019). Implementation of Web-Based Weighted Product Use
  Decision Support System to Determine the Post-Disaster Damage and Loss.
- Almais dkk. (2023). SASSD: A Smart Assessment System for Sector Damage
  Post-Natural Disaster Using Artificial Neural Networks.
