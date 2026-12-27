# Analisis Pengaruh Variasi Arsitektur CNN-BiLSTM terhadap Kinerja Klasifikasi Sentimen Teks Bahasa Indonesia
Nama: Nadia Zahra Dini  
NIM: 231730049

## 1. Deskripsi Proyek
Penelitian ini menganalisis pengaruh variasi arsitektur CNN-BiLSTM terhadap kinerja klasifikasi sentimen teks bahasa Indonesia.

## 2. Dataset
Penelitian ini menggunakan dataset SmSA (Sentiment Analysis) dari IndoNLU yang diperoleh melalui repositori GitHub IndoNLP.
Sumber dataset: https://github.com/IndoNLP/indonlu

Dataset yang digunakan berada di folder dataset/smsa_doc-sentiment-prosa/, yang terdiri dari tiga file:
- train_preprocess.tsv: data latih (training).
- valid_preprocess.tsv: data validasi (validation).
- test_preprocess.tsv: data uji (testing).


Dataset ini memiliki tiga kelas sentimen, yaitu:
- Positive
- Neutral
- Negative

Ketiga bagian data digunakan sesuai fungsinya dalam proses pelatihan, validasi, dan pengujian model. Dataset diunduh secara otomatis melalui notebook.

## 3. Model
- Baseline: TF-IDF + Regresi Logistik
- Usulan: Embedding + Conv1D + BiLSTM + Dense
- Variasi 1: Embedding + BiLSTM + Dense
- Variasi 2: Embedding + Conv1D + BiGRU + Dense
- Variasi 3: Embedding + Conv1D + Dense

## 4. Cara Menjalankan
1. Buka https://colab.research.google.com,
2. pilih File > Upload notebook, lalu unggah `UAS_DL_Sentimen_SmSA.ipynb`.
3. Pilih Runtime > Run all.
4. Hasil tersimpan di folder `hasil` dan diunduh sebagai `hasil.zip`.

## 5. Pengaturan Eksperimen
- Random seed: 42
- Versi library: lihat `requirements.txt`

## 6. Hasil
- `tabel_hasil.csv`: perbandingan kinerja model
- `prediksi_salah.csv`: contoh prediksi yang salah dari model usulan
- `loss_.png`: kurva loss
- `cm_.png`: confusion matrix

## 7. Catatan Lanjutan

### Yang berhasil
- Semua model deep learning mengungguli baseline (macro-F1 0,6679).
- Macro-F1 tertinggi: Conv1D + BiGRU (0,7636), lalu model usulan Conv1D + BiLSTM (0,7538).

### Yang belum berhasil
- Model usulan tidak menjadi yang terbaik.
- Semua model deep learning mengalami overfitting setelah epoch ke-2.
- Banyak teks positif diprediksi negatif, sebagian mengandung kata negasi.

### Keterbatasan
- Hanya satu seed (42) dan 500 data uji, sehingga selisih antar model belum meyakinkan.
- Embedding dilatih dari nol, tanpa model pralatih.
- Hyperparameter tidak dicari secara sistematis.

