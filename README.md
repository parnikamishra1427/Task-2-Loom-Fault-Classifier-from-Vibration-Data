# Loom Fault Classifier from Vibration Data


### Situation

Tantuvi Textiles runs about 40 power looms in three weaving halls in Ichalkaranji. For the next version of its loom-health model, the maintenance engineer wants to learn which features to compute from raw vibration. In September 2026 a technician recorded 2-second vibration clips with a handheld logger on 24 looms (8 per hall) and typed each loom's condition into a log sheet.


### Machine Learning Based Loom Fault Detection Using Audio Features

An end-to-end machine learning project that analyzes loom vibration recordings and classifies machine operating conditions using audio signal features and a Random Forest classifier.

## 📌 Project Overview

Machine faults can affect production quality and machine performance. This project explores how vibration recordings can help identify different loom operating conditions.

The classifier recognizes four categories:

- Normal
- Bearing Wear
- Belt Slip
- Misalignment

## ⚙️ Technologies Used

- Python
- Google Colab
- NumPy
- Pandas
- SoundFile
- Scikit-learn
- Matplotlib

## 🔍 Audio Feature Extraction

Three features were extracted from each audio recording:

| Feature | Description |
|---|---|
| RMS | Measures the overall signal energy |
| Peak | Measures the maximum absolute amplitude |
| Peak/RMS | Measures the ratio between peak amplitude and RMS |

## 🤖 Machine Learning Model

**Algorithm:** Random Forest Classifier

- Training data: 80%
- Testing data: 20%
- Number of trees: 100
- Random state: 42

## 📊 Model Results

**Test Accuracy: 75%**

The model was evaluated on 44 test recordings and correctly classified 33.

| Fault Category | Precision | Recall | F1-score |
|---|---:|---:|---:|
| Bearing Wear | 0.60 | 0.50 | 0.55 |
| Belt Slip | 0.33 | 0.20 | 0.25 |
| Misalignment | 0.86 | 1.00 | 0.92 |
| Normal | 0.79 | 0.85 | 0.82 |

The model performed best at identifying Misalignment. Belt Slip was the most challenging fault to detect.

## 📁 Repository Structure

```text
Loom-Fault-Classifier/
├── README.md
├── loom_vibration_starter.ipynb
├── requirements.txt
├── data/
└── results/
```

## 🚀 How to Run

1. Open the notebook in Google Colab.
2. Upload or provide access to the required dataset.
3. Install the required Python libraries.
4. Run the notebook cells in order.
5. Review the model accuracy and confusion matrix.

## ⚠️ Limitations

The classifier uses only three audio features. Its performance on Belt Slip and Bearing Wear needs improvement. Further feature engineering and more recordings may help improve classification performance.

## 🎯 Conclusion

This project demonstrates how machine learning can be applied to loom fault classification using vibration recordings. The Random Forest model achieved 75% test accuracy, showing promising initial results. However, further testing and improvements are needed before using it for real-world factory maintenance decisions.

---

**Project developed using Python and Google Colab.**
