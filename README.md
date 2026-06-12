# Hotel Booking Cancellation — EDA & Machine Learning

Prediksi booking mana yang kemungkinan besar akan di-cancel untuk membantu hotel mengurangi kerugian akibat last-minute cancellation.

---

## Dataset

- **Sumber:** [Hotel Booking Demand — Kaggle](https://www.kaggle.com/datasets/jessemostipak/hotel-booking-demand)
- **Ukuran:** 119.390 baris, 32 fitur
- **Target:** `is_canceled` (0 = tidak cancel, 1 = cancel)

---

## Alur Notebook

1. Import Library & Load Data
2. Handle Missing Values
3. EDA — Analisa Fitur vs Cancellation
4. Bersihkan Anomali Data
5. Feature Engineering & Preprocessing Pipeline
6. Model Comparison
7. Hyperparameter Tuning
8. Business Recommendation

---

## Hasil Model

| Model | Precision | Recall | F1 | Accuracy |
|---|---|---|---|---|
| Logistic Regression | 0.77 | 0.67 | 0.72 | 0.80 |
| Gradient Boosting | 0.80 | 0.73 | 0.77 | 0.83 |
| **Random Forest** ✅ | **0.87** | **0.79** | **0.83** | **0.88** |

**Model terpilih: Random Forest** — dari 100 prediksi cancel, hanya 13 yang salah (False Positive). Metric utama yang dioptimasi adalah Precision karena False Positive (prediksi cancel tapi tamu datang) lebih merugikan hotel dibanding False Negative.

---

## Key Findings

- **Lead time** adalah prediktor terkuat — booking > 90 hari sebelum check-in memiliki cancellation rate 44–56%, vs hanya 11% untuk booking last-minute
- **Corporate booking** jauh lebih reliable — cancellation rate 17.6% vs non-corporate 38.3%
- **Harga kamar (ADR)** masuk top 3 feature importance — tamu dengan ADR rendah justru paling jarang cancel

---

## Tech Stack

![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![Scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat&logo=scikit-learn&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=flat&logo=pandas&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=flat&logo=jupyter&logoColor=white)
