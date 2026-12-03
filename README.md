# Vehicle-type-classification-kelompok1
# Sistem Klasifikasi Jenis Kendaraan Berdasarkan Citra

Proyek Akhir Mata Kuliah Pengenalan Pola — Kelompok 1.

## Deskripsi Singkat
Sistem klasifikasi citra kendaraan di Indonesia ke dalam empat kategori utama (**Mobil**, **Bus**, **Sepeda Motor**, dan **Truk**) dengan membandingkan metode baseline klasik **HOG–SVM** dan pendekatan deep learning **ResNet18 Transfer Learning**, termasuk pengujian ketahanan terhadap degradasi visual (*domain shift*: pencahayaan, *blur*, *noise*, dan penurunan resolusi).

## Anggota Kelompok & Pembagian Tugas
| Nama | NIM | Tanggung Jawab Utama |
| :--- | :--- | :--- |
| Farhan Bayu Maulana | 09011282429105 | Koordinasi, telaah pustaka, kurasi dataset, audit lisensi & label |
| M. Elvan Rizky | 09011282429107 | Preprocessing data, ekstraksi fitur HOG, implementasi & tuning SVM |
| Alvin Rafhael | 09011282429086 | Implementasi ResNet18 transfer learning, pelatihan & augmentasi |
| Fadhlan Harris Nursyahbanni | 09011282429097 | Protokol evaluasi (Macro-F1, confusion matrix) & uji domain shift |
| Dava Musadat | 09011282429085 | Integrasi Streamlit/OpenCV, demo webcam, dokumentasi & presentasi |

## Dataset & Lisensi
- **Sumber:** Dataset *Deteksi Kendaraan* oleh Irfan Maulana (Roboflow Universe), dikurasi menjadi 4.000 citra seimbang (1.000 citra/kelas, minimal 48×48 piksel, bebas duplikat SHA-256).
- **Lisensi:** Creative Commons Attribution 4.0 International (CC BY 4.0).
- **Tautan Dataset Bersih (Google Drive):** [https://drive.google.com/drive/folders/13nrrlxQB_Jm0riCSQojKizoXd-4PdPfQ?usp=drive_link]
