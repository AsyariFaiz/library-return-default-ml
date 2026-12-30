# Pernyataan Kontribusi Individual dan Penggunaan AI Generatif

## 1. Identitas Penulis & Kesepakatan Kontribusi Akademik
- **Penulis 1 (Mahasiswa):** Muhammad Faiz Al Asy'ari (`[Isi NIM]`, Program Studi Informatika, Fakultas Sains dan Teknologi, Universitas Islam Negeri Sultan Maulana Hasanuddin Banten)
  - *Kontribusi:* Perumusan masalah dan pertanyaan riset, pencarian dan audit dataset, perancangan pipeline preprocessing bebas leakage, eksekusi eksperimen 5-fold Stratified CV, hyperparameter tuning, evaluasi test set satu kali, audit kesalahan subkelompok, pembuatan seluruh visualisasi, penulisan draf artikel (`.docx` dan `.pdf`), serta perakitan paket reproducibility.
- **Penulis 2 (Dosen Pembimbing / Korespondensi):** Ahmad Tabrani (Universitas Islam Negeri Sultan Maulana Hasanuddin Banten, `ahmad.tabrani@uinbanten.ac.id`)
  - *Kontribusi:* Pengarahan kerangka metodologi pembelajaran mesin, penetapan standar reproducibility dan integritas eksperimen, penelaahan substansi ilmiah, serta persetujuan akhir urutan penulis dan manuskrip sebelum submission ke jurnal SINTA 4.

## 2. Catatan Penggunaan AI Generatif & Prosedur Verifikasi
- **Alat AI yang digunakan:** Gemini (asisten AI generatif).
- **Tujuan penggunaan:**
  1. Membantu penyusunan kode pipeline `scikit-learn`, skrip audit subkelompok, dan visualisasi Matplotlib/Seaborn agar bersih dan reproducible.
  2. Membantu penyuntingan bahasa akademik dan penataan format artikel ilmiah sesuai standar jurnal nasional terakreditasi SINTA 4.
  3. Membantu penyusunan dokumen pendukung paket reproducibility (`README.md`, `MODEL_CARD.md`, `requirements.txt`).
- **Bagian yang dibantu:** Implementasi skrip Python/notebook, penataan tata letak dokumen DOCX/PDF, dan penyelarasan narasi pembahasan hasil.
- **Cara memverifikasi hasil:**
  1. Seluruh sel kode pada notebook `.ipynb` telah dijalankan secara berurutan dari awal hingga akhir pada berkas `library_return_default_prediction.csv` dengan `SEED = 42` tanpa error.
  2. Seluruh angka pada abstrak, tabel, grafik, pembahasan, dan kesimpulan artikel dicocokkan satu per satu dengan keluaran notebook dan berkas CSV/JSON pada folder `outputs/` (terdokumentasi pada Bagian 14 notebook).
  3. Seluruh 14 referensi pustaka diverifikasi merupakan literatur ilmiah klasik/kanonik yang nyata, tanpa sitasi fiktif.
  4. Status artikel dicatat secara jujur sebagai `draf` tanpa mengunggah bukti submission atau acceptance palsu.

**Pernyataan Integritas:** Saya bertanggung jawab penuh atas seluruh kode, angka, sitasi, interpretasi ilmiah, dan keaslian bukti yang dilaporkan dalam tugas UAS ini.

Banten, 28 Desember 2026  
**Muhammad Faiz Al Asy'ari**  
NIM: 241730081
