\# 🫀 Kalp Hastalığı Tahmin Sistemi



\## 📌 Proje Hakkında

Bu proje, bireylerin sağlık verilerini kullanarak \*\*kalp hastalığı riskini tahmin etmek\*\* için geliştirilmiştir.  

Makine öğrenmesi tarafında yalnızca \*\*Gradient Boosting Machine (GBM)\*\* algoritması kullanılmıştır.  



Projede:

\- `heart.csv` → Veri seti  

\- `model.py` → Veri ön işleme + model eğitimi (GBM)  

\- `model.pkl` → Eğitilmiş model  

\- `app.py` → Flask tabanlı web uygulaması ve SQL Server bağlantısı  



---



\## ⚙️ Kullanılan Teknolojiler

\- \*\*Python\*\* 🐍  

\- \*\*Pandas\*\*, \*\*NumPy\*\* → Veri işleme  

\- \*\*Scikit-learn\*\* → Gradient Boosting Machine modeli  

\- \*\*Matplotlib\*\* → ROC eğrisi ve metrikler (analiz aşamasında)  

\- \*\*Flask\*\* → Web uygulaması  

\- \*\*SQL Server (pyodbc)\*\* → Kullanıcı kayıt/giriş işlemleri  



---



\## 📊 Veri Kümesi

\- Dosya: `heart.csv`  

\- Özellikler: Yaş, Cinsiyet, Göğüs Ağrısı Tipi, Kan Basıncı, Kolesterol, Kan Şekeri, EKG Sonuçları, Maksimum Kalp Atışı, Egzersize Bağlı Anjina, ST Segmenti, vb.  

\- Hedef: `Durum` (0 = Sağlıklı, 1 = Kalp Hastalığı)  



---



\## 🚀 Kurulum ve Çalıştırma



```bash

\# 1. Projeyi klonla

git clone git@github.com:MuhammedEnesTetik/heart-disease-prediction.git

cd heart-disease-prediction



\# 2. Gerekli kütüphaneleri yükle

pip install -r requirements.txt



\# 3. Modeli eğitmek için (opsiyonel)

python model.py



\# 4. Flask uygulamasını çalıştır

python app.py



