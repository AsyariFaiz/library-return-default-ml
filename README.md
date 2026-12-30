# Paket Reproducibility — UAS Individu Pembelajaran Mesin

**Judul Artikel:** Prediksi Keterlambatan Pengembalian Buku Perpustakaan Perguruan Tinggi Menggunakan Pembelajaran Mesin dengan Penanganan Ketidakseimbangan Kelas dan Analisis Disparitas Subkelompok  
**Penulis:** Muhammad Faiz Al Asy'ari¹, Ahmad Tabrani²*  
**Afiliasi:** Program Studi Informatika, Fakultas Sains dan Teknologi, Universitas Islam Negeri Sultan Maulana Hasanuddin Banten  
**Target Publikasi:** Jurnal Nasional Terakreditasi SINTA 4  

---

## 1. Struktur Paket Reproducibility

```text
NIM_Muhammad_Faiz_Al_Asyari_UAS_Pembelajaran_Mesin.zip
├── README.md                                                    # Panduan menjalankan ulang eksperimen
├── requirements.txt                                             # Versi pustaka Python
├── MODEL_CARD.md                                                # Dokumentasi Model Card & etika
├── PERNYATAAN_KONTRIBUSI_DAN_AI.md                              # Kontribusi individu & transparansi AI
├── BUKTI_STATUS_ARTIKEL.md                                      # Status draf & panduan bukti OJS
├── data/
│   └── raw/
│       └── library_return_default_prediction.csv                # Dataset mentah (10.000 baris x 9 kolom)
├── notebooks/
│   └── NIM_Muhammad_Faiz_Al_Asyari_UAS_Pembelajaran_Mesin.ipynb # Notebook UAS lengkap + output tereksekusi
└── outputs/
    ├── cv_comparison.csv                                        # Ringkasan 5-Fold Stratified CV
    ├── cv_per_fold.csv                                          # Skor per fold (Fold 1–5)
    ├── tuning_results.csv                                       # Hasil lengkap GridSearchCV (8 kandidat, 40 fit)
    ├── test_metrics.json                                        # Metrik evaluasi 1 kali pada test set terkunci
    ├── threshold_sensitivity.csv                                # Sensitivitas threshold pada test set
    ├── coefficients_odds_ratios.csv                             # Koefisien log-odds & odds ratio model final
    ├── subgroup_member_type.csv                                 # Audit kesalahan menurut member_type
    ├── subgroup_exam_season.csv                                 # Audit kesalahan menurut is_exam_season
    ├── subgroup_overdue_history.csv                             # Audit kesalahan menurut overdue_history
    └── figures/
        ├── fig1_eda_distribusi.png
        ├── fig2_cv_perbandingan_model.png
        ├── fig3_evaluasi_test_roc_pr_cm.png
        ├── fig4_threshold_dan_koefisien.png
        └── fig5_analisis_kesalahan_subkelompok.png
```

---

## 2. Cara Menjalankan Ulang Eksperimen (Reproducibility)

### Opsi A — Google Colab
1. Unggah berkas `notebooks/NIM_Muhammad_Faiz_Al_Asyari_UAS_Pembelajaran_Mesin.ipynb` ke Google Colab.
2. Unggah berkas dataset `data/raw/library_return_default_prediction.csv` ke direktori kerja Colab (`/content/`). Notebook sudah dilengkapi pencarian path otomatis (`data/raw/...` maupun direktori root).
3. Jalankan menu **Runtime → Run all** secara berurutan. Seluruh angka menggunakan `SEED = 42`.

### Opsi B — Lingkungan Lokal (Python 3.10+)
```bash
python -m venv .venv
source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -r requirements.txt
jupyter notebook notebooks/NIM_Muhammad_Faiz_Al_Asyari_UAS_Pembelajaran_Mesin.ipynb
```

---

## 3. Ringkasan Hasil Utama (Dapat Diverifikasi di Notebook)

| Tahap / Model | ROC-AUC | PR-AUC | F1-Pos (Kelas 1) | Recall (Kelas 1) | Precision (Kelas 1) |
|---|---|---|---|---|---|
| CV Baseline (`DummyClassifier`) | 0,5000 ± 0,0000 | 0,2528 ± 0,0003 | 0,0000 ± 0,0000 | 0,0000 | 0,0000 |
| CV `LogisticRegression` (default) | **0,7027 ± 0,0163** | **0,4529 ± 0,0245** | 0,2454 ± 0,0150 | 0,1558 | 0,5877 |
| CV `GradientBoostingClassifier` | 0,6981 ± 0,0152 | 0,4395 ± 0,0205 | 0,2224 ± 0,0193 | 0,1414 | 0,5545 |
| CV `DecisionTreeClassifier` | 0,6823 ± 0,0121 | 0,4016 ± 0,0127 | 0,2167 ± 0,0363 | 0,1479 | 0,4895 |
| CV `RandomForestClassifier` (overfit) | 0,6357 ± 0,0101 | 0,3428 ± 0,0095 | 0,3100 ± 0,0049 | 0,2759 | 0,3539 |
| CV `LogisticRegression` Tuned (`C=10, cw='balanced'`) | 0,7026 ± 0,0163 | 0,4522 ± 0,0244 | **0,4767 ± 0,0147** | **0,6256** | 0,3852 |
| **Evaluasi Test Set Terkunci (1×, n=2.000)** | **0,7040** | **0,4634** | **0,4718** | **0,6206** | **0,3806** |

> **Catatan Etika:** Model ini dirancang hanya sebagai pendukung keputusan pengiriman **pengingat proaktif non-punitif**. Tidak layak digunakan untuk penolakan peminjaman atau sanksi otomatis (lihat `MODEL_CARD.md`).
