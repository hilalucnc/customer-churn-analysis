# Customer Churn Analysis

## Proje Hakkında

Bu proje, müşteri kaybını (Customer Churn) analiz etmek ve makine öğrenmesi modelleri kullanarak müşterilerin ayrılma olasılığını tahmin etmek amacıyla hazırlanmıştır.

Projede müşteri özellikleri incelenmiş, müşteri kaybını etkileyen değişkenler analiz edilmiş ve farklı sınıflandırma modellerinin performansları karşılaştırılmıştır.

## Kullanılan Modeller

- Logistic Regression
- Decision Tree
- Random Forest

## Model Sonuçları

| Model | Accuracy | Precision | Recall | F1-Score | ROC-AUC |
|---|---:|---:|---:|---:|---:|
| Logistic Regression | 0.8080 | 0.5891 | 0.1867 | 0.2836 | 0.7748 |
| Decision Tree | 0.8560 | 0.7874 | 0.4005 | 0.5309 | 0.8423 |
| Random Forest | 0.8675 | 0.8198 | 0.4472 | 0.5787 | 0.8635 |

## Önemli Bulgular

Random Forest modeli, incelenen modeller arasında en yüksek performansı göstermiştir.

Özellik önemlerine göre en etkili değişkenler:

1. Age
2. NumOfProducts
3. Balance
4. CreditScore
5. EstimatedSalary
6. IsActiveMember

## Proje Dosyaları

- `bitirme_projesi.ipynb` — Veri analizi ve makine öğrenmesi çalışmaları
- `customer_churn_analiz_raporu.pdf` — Proje analiz raporu
- `customer_churn_sunum.pptx` — Proje sunumu

## Kullanılan Teknolojiler

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

## Sonuç

Yapılan model karşılaştırmasında Random Forest modeli:

- Accuracy: **86.75%**
- Precision: **81.98%**
- Recall: **44.72%**
- F1-Score: **57.87%**
- ROC-AUC: **86.35%**

sonuçlarını elde ederek en başarılı model olmuştur.
