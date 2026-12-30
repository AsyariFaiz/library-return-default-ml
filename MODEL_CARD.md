# Model Card — Prediksi Keterlambatan Pengembalian Buku Perpustakaan

Disusun mengikuti kerangka *Model Cards for Model Reporting* (Mitchell et al., 2019).

## 1. Detail Model
- **Nama model:** `LibraryReturnDefault-LogReg-Balanced-v1`
- **Jenis model:** Klasifikasi biner linier (`sklearn.linear_model.LogisticRegression`, `C=10.0`, `class_weight="balanced"`, `max_iter=2000`, `random_state=42`) di dalam `Pipeline` terpadu dengan `ColumnTransformer`.
- **Pengembang:** Muhammad Faiz Al Asy'ari (Program Studi Informatika, UIN Sultan Maulana Hasanuddin Banten), dibimbing oleh Ahmad Tabrani.
- **Tanggal:** 28 Desember 2026.

## 2. Tujuan & Konteks Penggunaan
- **Tujuan utama:** Memperkirakan probabilitas keterlambatan pengembalian buku (`is_late = 1`) pada saat transaksi sirkulasi dicatat untuk memprioritaskan pengiriman pengingat proaktif (email/WhatsApp H-2 sebelum jatuh tempo).
- **Pengguna utama:** Pustakawan dan administrator sistem otomasi perpustakaan kampus.
- **Batas penggunaan & larangan tegas:**
  - **DILARANG** digunakan untuk menolak peminjaman secara otomatis.
  - **DILARANG** digunakan untuk mengenakan denda lebih awal atau memangkas durasi peminjaman secara diskriminatif.
  - **DILARANG** digunakan untuk penilaian kedisiplinan akademik mahasiswa, staf, atau dosen.
  - **DILARANG** diterapkan lintas-institusi tanpa pelatihan dan kalibrasi ulang pada data sirkulasi lokal.

## 3. Data, Preprocessing, dan Validasi
- **Dataset:** `library_return_default_prediction.csv` (10.000 baris transaksi unik, 7 fitur prediktor, 1 target biner `is_late` dengan prevalensi 25,28%; 0% nilai hilang; 0 duplikasi).
- **Kolom dibuang:** `transaction_id` (pengenal urut, korelasi target `r = 0,0013`).
- **Preprocessing dalam Pipeline (bebas leakage):**
  - Numerik (`page_count`, `holding_period_days`, `overdue_history`, `is_exam_season`): `SimpleImputer(strategy="median")` → `StandardScaler()`.
  - Kategorik (`member_type`, `department`, `book_category`): `SimpleImputer(strategy="most_frequent")` → `OneHotEncoder(handle_unknown="ignore")`.
- **Validasi:** Stratified Holdout 80/20 (`n_train = 8.000`, `n_test = 2.000` terkunci) dan Stratified 5-Fold CV untuk pemilihan model serta `GridSearchCV` (8 kandidat, 40 fit).

## 4. Evaluasi Kuantitatif (Test Set Terkunci, n = 2.000, Threshold = 0,50)
- **ROC-AUC:** `0,7040` | **PR-AUC:** `0,4634` (baseline prevalensi: `0,2530`)
- **F1-score (kelas 1):** `0,4718` | **Recall (kelas 1):** `0,6206` | **Precision (kelas 1):** `0,3806`
- **Specificity (kelas 0):** `0,6580` | **Accuracy:** `0,6485` | **F1-weighted:** `0,6696`
- **Confusion Matrix:** `TN = 983`, `FP = 511`, `FN = 192`, `TP = 314`

## 5. Evaluasi Subkelompok & Risiko Bias
| Subkelompok | n | Aktual Telat | Recall | Precision | FPR | ROC-AUC | Risiko Utama |
|---|---:|---:|---:|---:|---:|---:|---|
| `member_type = Dosen` | 208 | 7,7% | 0,0000 | 0,0000 | 0,0000 | 0,7057 | Kegagalan deteksi total akibat ambang tunggal 0,50 |
| `member_type = Staf` | 85 | 20,0% | 0,0588 | 0,1667 | 0,0735 | 0,5614 | Sampel kecil (4,74%) & recall sangat rendah |
| `member_type = Mahasiswa` | 1.707 | 27,7% | 0,6617 | 0,3822 | 0,4100 | 0,6865 | Menanggung 99% beban peringatan palsu (FP = 506) |
| `is_exam_season = 1` | 639 | 35,7% | 0,8816 | 0,3926 | 0,7567 | 0,6675 | Over-flagging (80,1% ditandai) → risiko *alert fatigue* |
| `overdue_history >= 3` | 275 | 49,5% | 1,0000 | 0,4945 | 1,0000 | — | Prediksi positif 100% → risiko stigma peminjam |

## 6. Keterbatasan, Privasi, dan Rencana Pemantauan
- **Keterbatasan data:** Tidak ada stempel waktu (belum teruji terhadap *temporal drift*) dan tidak ada `member_id` (belum memisahkan transaksi berulang dari individu yang sama).
- **Privasi & keamanan:** Tidak ada PII/kredensial dalam repositori. Integrasi nyata wajib mengenkripsi skor risiko dan membatasi akses hanya bagi mesin pengingat otomatis.
- **Pemantauan & penghentian:** Audit berkala tiap akhir semester atas `ROC-AUC`, kalibrasi probabilitas, dan `FPR/FNR` per `member_type`. Lakukan pelatihan ulang bila `ROC-AUC < 0,65` atau kebijakan masa pinjam berubah; lakukan penghentian sementara (*fallback* ke pengingat universal) bila disparitas memicu keluhan pengguna.
