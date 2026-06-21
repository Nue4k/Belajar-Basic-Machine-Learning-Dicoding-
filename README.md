# BMLP_AKHMAD ZAKI HASRUL

## Deskripsi Proyek

Proyek ini adalah dokumentasi dan model machine learning untuk dua tugas utama:

- **Klasifikasi**: Membangun dan mengevaluasi model klasifikasi dengan algoritma seperti Decision Tree dan Random Forest.
- **Clustering**: Melakukan analisis klastering pada dataset untuk menemukan kelompok data yang mirip.

Proyek ini menggunakan dataset dan model yang sudah dilatih untuk menunjukkan hasil akhir dan model yang siap digunakan.

## Struktur Folder dan Isi

- `BMLP_AKHMAD ZAKI HASRUL/README.md`
  - Dokumentasi proyek.
- `data_clustering.csv`
  - Dataset yang digunakan untuk tugas clustering.
- `decision_tree_model.h5`
  - Model klasifikasi Decision Tree yang telah dilatih.
- `explore_RandomForest_classification.h5`
  - Model klasifikasi Random Forest atau hasil eksplorasi terkait klasifikasi.
- `model_clustering.h5`
  - Model clustering yang telah dilatih.
- `tuning_classification.h5`
  - Model klasifikasi yang telah melalui proses tuning hyperparameter.
- `[Clustering]_Submission_Akhir_BMLP_AKHMAD_ZAKI_HASRUL.ipynb`
  - Notebook Jupyter untuk workflow clustering, eksplorasi data, dan pembuatan model klastering.
- `[Klasifikasi]_Submission_Akhir_BMLP_AKHMAD_ZAKI_HASRUL.ipynb`
  - Notebook Jupyter untuk workflow klasifikasi, eksplorasi data, pelatihan model, dan evaluasi.

## Tujuan

Tujuan utama proyek ini adalah:

1. Menunjukkan langkah-langkah persiapan data dan analisis eksplorasi.
2. Mengembangkan model klasifikasi untuk memprediksi kelas target.
3. Mengembangkan model clustering untuk menemukan pola/pembagian dalam data.
4. Menyimpan model akhir untuk penggunaan lebih lanjut.

## Cara Menjalankan

1. Buka notebook `\[Clustering\]_Submission_Akhir_BMLP_AKHMAD_ZAKI_HASRUL.ipynb` untuk melihat pipeline clustering.
2. Buka notebook `\[Klasifikasi\]_Submission_Akhir_BMLP_AKHMAD_ZAKI_HASRUL.ipynb` untuk melihat pipeline klasifikasi.
3. Jalankan sel notebook secara berurutan untuk memuat data, melatih model, dan mengevaluasi hasil.

## Catatan

- File model `.h5` adalah hasil pelatihan dan dapat digunakan untuk inferensi atau evaluasi lebih lanjut.
- Jika ingin menjalankan ulang model, pastikan lingkungan Python memiliki dependensi seperti `tensorflow`, `scikit-learn`, dan `pandas`.
- Notebook dapat dijalankan di lingkungan Jupyter atau Google Colab.
