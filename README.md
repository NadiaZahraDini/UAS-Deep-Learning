# Analisis Pengaruh Variasi Arsitektur CNN-BiLSTM terhadap Kinerja Klasifikasi Sentimen Teks Bahasa Indonesia
Nama: Nadia Zahra Dini  
NIM: 231730049

## 1. Deskripsi Proyek
Penelitian ini menganalisis pengaruh variasi arsitektur CNN-BiLSTM terhadap kinerja klasifikasi sentimen teks bahasa Indonesia.

## 2. Dataset
SmSA dari IndoNLU: https://github.com/IndoNLP/indonlu (lisensi CC BY-SA 4.0).  
Tiga kelas: positive, neutral, negative. Data sudah dibagi menjadi data latih, validasi, dan uji, serta diunduh otomatis oleh notebook.

## 3. Model
- Baseline: TF-IDF + Regresi Logistik
- Usulan: Embedding + Conv1D + BiLSTM + Dense
- Variasi 1: Embedding + BiLSTM + Dense
- Variasi 2: Embedding + Conv1D + BiGRU + Dense
- Variasi 3: Embedding + Conv1D + Dense

## 4. Cara Menjalankan
1. Buka `UAS_DL_Sentimen_SmSA.ipynb` di Google Colab.
2. Pilih Runtime > Change runtime type > T4 GPU.
3. Pilih Runtime > Run all.

## 5. Pengaturan Eksperimen
- Random seed: 42
- Versi library: lihat `requirements.txt`

## 6. Hasil
- `tabel_hasil.csv`: perbandingan kinerja model
- `prediksi_salah.csv`: contoh prediksi yang salah dari model usulan
- `loss_*.png`: kurva loss
- `cm_*.png`: confusion matrix

## 7. Catatan Lanjutan
Akan dilengkapi: hal yang berhasil, hal yang gagal, keterbatasan, dan tiga ide skripsi.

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

### Tiga ide skripsi
1. Membandingkan model ini dengan IndoBERT dari sisi kinerja dan waktu latih.
2. Menangani kalimat bernegasi dalam analisis sentimen bahasa Indonesia.
3. Membuat model sentimen yang dapat menunjukkan kata penyebab prediksinya.
