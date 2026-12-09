# Çok Dilli (TR/EN) Phishing E-posta Sınıflandırıcı – DistilBERT

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/GokcenurErtas/phishing-classifier/blob/main/phishing_classifier.ipynb)

`distilbert-base-multilingual-cased` modeli ince ayar (fine-tuning) ile eğitilerek
Türkçe ve İngilizce e-postaları **phishing / normal (legit)** olarak sınıflandırır.

## Veri
- İngilizce: [zefang-liu/phishing-email-dataset](https://huggingface.co/datasets/zefang-liu/phishing-email-dataset) (18.650 e-posta)
- Dengeli örnekleme: her sınıftan 5.000 e-posta (toplam 10.000)
- Türkçe: Bu örneklerin %30'u (3.000) `Helsinki-NLP/opus-mt-tc-big-en-tr` ile makine çevirisiyle Türkçeye çevrildi.
  Çevrilen örneklerin İngilizce asılları, veri sızıntısını önlemek için veri setinden çıkarıldı.
- Ayrım: %80 eğitim / %10 doğrulama / %10 test (dil + sınıf katmanlı)

## Eğitim
- Model: `distilbert-base-multilingual-cased`
- 3 epoch, learning rate 3e-5, batch 32, max_len 256, fp16
- Ortam: Google Colab, NVIDIA T4 GPU (eğitim süresi ~3.5 dk)
- En iyi doğrulama F1 skoru 2. epoch'ta elde edildi ve bu checkpoint kullanıldı.

| Epoch | Eğitim Loss | Doğrulama Loss | Accuracy | F1 |
|-------|-------------|----------------|----------|----|
| 1 | 0.131 | 0.165 | 0.951 | 0.950 |
| **2** | **0.079** | **0.109** | **0.968** | **0.968** |
| 3 | 0.020 | 0.140 | 0.963 | 0.963 |

## Sonuçlar (test seti)
| Dil | Örnek | Accuracy | Precision | Recall | F1 |
|-----|-------|----------|-----------|--------|----|
| Genel | 1000 | 0.962 | 0.962 | 0.962 | **0.962** |
| İngilizce | 700 | 0.970 | 0.974 | 0.966 | **0.970** |
| Türkçe | 300 | 0.943 | 0.933 | 0.952 | **0.942** |

### Karışıklık Matrisi
![Confusion Matrix](confusion_matrix.png)

### Eğitim Süreci
![Eğitim Süreci](training_curve.png)

## Örnek Tahminler
| Metin | Tahmin | Güven |
|-------|--------|-------|
| Hesabınız askıya alınmıştır. Doğrulamak için 24 saat içinde bu bağlantıya tıklayın. | PHISHING | %95.0 |
| Merhaba, yarınki toplantının gündemini ekte gönderiyorum. İyi çalışmalar. | LEGIT | %85.8 |
| Your account has been locked. Click here to verify your password immediately. | PHISHING | %99.0 |
| Hi team, the quarterly report is attached. Let me know if you have questions. | LEGIT | %99.7 |

## Değerlendirme
- Model iki dilde de yüksek başarı gösterdi; Türkçe F1 skoru İngilizceden yaklaşık 3 puan düşük.
  Olası nedenler: daha az Türkçe eğitim verisi, makine çevirisi hataları ve Türkçenin sondan eklemeli yapısı.
- 3. epoch'ta eğitim kaybı düşmeye devam ederken doğrulama kaybının artması hafif aşırı öğrenmeye (overfitting) işaret ediyor;
  bu nedenle en iyi doğrulama skoruna sahip 2. epoch modeli kullanıldı.
- Türkçede recall precision'dan yüksek: model şüpheli e-postaları kaçırmak yerine fazla işaretleme eğiliminde,
  bu güvenlik açısından tercih edilen davranıştır.
- Demo tahminlerinde model İngilizcede (%99) Türkçeye (%86–95) göre daha emin.

## Kısıtlar ve Gelecek Çalışmalar
- Türkçe veri makine çevirisine dayanıyor; gerçek Türkçe phishing örnekleri eklenmeli.
- XLM-RoBERTa, BERTurk gibi modellerle karşılaştırma yapılabilir.
- E-posta başlıkları, gönderen adresi ve URL özellikleri gibi metin dışı sinyaller eklenebilir.


## Proje Yapısı
```
phishing-classifier/
├── phishing_classifier.ipynb   # Tüm kod (veri hazırlama, çeviri, eğitim, değerlendirme, demo)
├── confusion_matrix.png        # Test seti karışıklık matrisi (genel / EN / TR)
├── training_curve.png          # Eğitim ve doğrulama kaybı grafiği
├── LICENSE                     # MIT lisansı
└── README.md
```
