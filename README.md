# Deteksi Spam Email dengan Naive Bayes

Repositori ini berisi **kode pendamping** dari ebook *"Deteksi Spam Email dengan Naive Bayes"* — bagian dari **Seri Praktik Data Science** oleh Menata Data Lab.

Notebook membangun pipeline klasifikasi teks end-to-end: dari pesan mentah hingga model yang siap memprediksi pesan baru sebagai **SPAM** atau **HAM**.

```
Teks Mentah → Preprocessing → TF-IDF → Multinomial Naive Bayes → SPAM / HAM
```

## Hasil Model

| Metrik | Skor |
|--------|------|
| Accuracy | 97.1% |
| Precision | 99.2% |
| Recall | 79.2% |
| F1-Score | 88.1% |
| AUC | 0.982 |

## Struktur Proyek

```
├── Deteksi_Spam_Email_Naive_Bayes.ipynb   # Notebook utama
├── requirements.txt                        # Daftar dependensi
├── model/                                  # Model & vectorizer (.joblib)
│   ├── spam_classifier.joblib
│   └── tfidf_vectorizer.joblib
└── B4_Deteksi_Spam_Email_Naive_Bayes.pdf  # Ebook
```

## Isi Notebook

| # | Bagian | Bab Ebook |
|---|--------|-----------|
| 1 | Install & Import Library | — |
| 2 | Memuat Dataset (SMS Spam Collection — UCI) | Bab 3 |
| 3 | Exploratory Data Analysis (distribusi kelas, panjang pesan) | Bab 3 |
| 4 | Text Preprocessing (tokenisasi, stopword, stemming) | Bab 4 |
| 5 | Membangun Model (split, TF-IDF, Multinomial NB) | Bab 5 |
| 6 | Evaluasi Model (confusion matrix, metrik, ROC, threshold tuning) | Bab 6 |
| 7 | Visualisasi & Insight (word cloud, heatmap, top token) | Bab 7 |
| 8 | Simpan Model | — |
| 9 | Deployment — Prediksi Data Baru | Bab 8 |
| 10 | Ringkasan Pipeline (Cheat Sheet) | — |

## Cara Menjalankan

### Lokal

```bash
# Clone repositori
git clone https://github.com/DwiAsana99/deteksi-spam-email-dengan-naive-bayes.git
cd deteksi-spam-email-dengan-naive-bayes

# Buat virtual environment
python -m venv .venv
.venv\Scripts\activate        # Windows
# source .venv/bin/activate   # macOS/Linux

# Install dependensi
pip install -r requirements.txt

# Jalankan notebook
jupyter notebook Deteksi_Spam_Email_Naive_Bayes.ipynb
```

### Google Colab

Buka notebook langsung di Colab — cell pertama akan menginstal semua dependensi secara otomatis.

## Dataset

**SMS Spam Collection** dari UCI Machine Learning Repository (Almeida & Hidalgo, 2011).

- 5.572 pesan SMS berlabel (`ham` / `spam`)
- Distribusi: 86.6% ham, 13.4% spam
- Sumber: [archive.ics.uci.edu/dataset/228](https://archive.ics.uci.edu/dataset/228/sms+spam+collection)

## Tech Stack

- **Python 3.12**
- **scikit-learn** — TfidfVectorizer, MultinomialNB, metrik evaluasi
- **NLTK** — PorterStemmer
- **Pandas & NumPy** — manipulasi data
- **Matplotlib & Seaborn** — visualisasi
- **WordCloud** — word cloud visualization
- **Joblib** — serialisasi model

---

## Tentang Ebook

> **Deteksi Spam Email dengan Naive Bayes**
> Seri Praktik Data Science · B4 · Tier Pemula
> © 2026 Menata Data Lab

Ebook ini membimbing Anda membangun filter spam dari nol menggunakan Multinomial Naive Bayes — dari teori Teorema Bayes hingga model klasifikasi teks yang siap dijalankan. Setiap konsep teori dipasangkan dengan kode Python yang dijelaskan baris per baris.

**Dapatkan ebook lengkapnya:**

| Platform | Link |
|----------|------|
| Katalog Ebook | [lynk.id/menatadata](https://lynk.id/menatadata) |
| Instagram | [@menatadata.lab](https://instagram.com/menatadata.lab) |
| TikTok | [@menata.data](https://tiktok.com/@menata.data) |

*Jelajahi judul lain dalam Seri Praktik Data Science — dari K-Means, Decision Tree, hingga Deep Learning.*

**Boost Your Insight**
