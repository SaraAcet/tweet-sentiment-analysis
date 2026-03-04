# Tweet Duygu Analizi (Sentiment Analysis) 

Bu projede Twitter'daki tweetler **Doğal Dil İşleme (NLP)** ve **Makine Öğrenmesi** yöntemleri kullanılarak **pozitif** veya **negatif** olarak sınıflandırılmaktadır.

---

## Proje Özeti

Bu projede şu adımlar uygulanmıştır:

- Metin ön işleme (text preprocessing)
- Stopword temizleme
- Lemmatization işlemi
- TF-IDF ile özellik çıkarımı
- Birden fazla makine öğrenmesi modeli ile sınıflandırma

Kullanılan modeller:

- Support Vector Machine (SVM)
- Logistic Regression
- Naive Bayes
- Decision Tree
- K-Nearest Neighbors (KNN)
- Yapay Sinir Ağı (TensorFlow / Keras)

---

## Proje Yapısı
tweet-sentiment-analysis
│
├── notebooks
│ └── makinemmmm.ipynb
│
└── README.md



---

## Veri Seti

Bu projede kullanılan veri seti **Kaggle** platformundan alınmıştır.

Veri seti bağlantısı:

https://www.kaggle.com/code/vishakha10/tweeter-sentiment-analysis





## Kullanılan Teknolojiler

- Python
- TensorFlow / Keras
- Scikit-learn
- NLTK
- Matplotlib
- Seaborn

---

## Nasıl Çalıştırılır

1. Notebook dosyasını **Google Colab** ortamında açın.
2. Gerekli kütüphaneleri yükleyin.
3. Kaggle’dan veri setini indirip yolunu güncelleyin.
4. Tüm hücreleri çalıştırın.

---

## Geliştirici

**Sara Acet**

Yazılım Mühendisliği Öğrencisi

GitHub:  
https://github.com/SaraAcet




---

## Notlar / Gelecek Geliştirmeler

Projenin ilerleyen sürümlerinde yapılabilecek geliştirmeler:

- Daha iyi metin analizi için **LSTM veya BERT gibi derin öğrenme modelleri** kullanmak
- Makine öğrenmesi modelleri için **hiperparametre optimizasyonu yapmak**
- Tek bir train-test split yerine **cross-validation kullanmak**
- Daha gelişmiş **metin ön işleme (NLP) teknikleri** uygulamak
- Tweet duygu analizini test edebileceğimiz **basit bir web arayüzü eklemek**











# Tweet Sentiment Analysis 

This project performs sentiment analysis on tweets, classifying them as Positive or Negative using Natural Language Processing and Machine Learning models.

## Project Overview

This project includes:

- Text preprocessing
- Stopword removal and lemmatization
- TF-IDF feature extraction
- Multiple machine learning models

Models used:

- SVM
- Logistic Regression
- Naive Bayes
- Decision Tree
- KNN
- Neural Network (TensorFlow / Keras)

## Project Structure

tweet-sentiment-analysis

├── notebooks  
│   └── makinemmmm.ipynb  

└── README.md


## Dataset

The dataset used in this project comes from Kaggle.

Dataset link:

https://www.kaggle.com/code/vishakha10/tweeter-sentiment-analysis



## Technologies

- Python
- TensorFlow
- Scikit-learn
- NLTK
- Matplotlib
- Seaborn


## Author

Sara Acet  
Software Engineering Student  

GitHub: https://github.com/SaraAcet




---

## Notes / Improvements

Possible improvements for future versions of this project:

- Use **deep learning models (LSTM / BERT)** for better text understanding
- Apply **hyperparameter tuning** for machine learning models
- Use **cross-validation** instead of a single train-test split
- Improve text preprocessing with advanced NLP techniques
- Add a **web interface** to test tweet sentiment interactively