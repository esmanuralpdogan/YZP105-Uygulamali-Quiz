# Görev 1 - Veri Analizi ve Olasılık

## 1. Seçilen Veri Seti (`0-2` Aralığı)

| Parametre | Değer |
| :--- | :---: |
| Toplam e-posta sayısı | 200 |
| Gerçek spam e-posta sayısı | 40 |
| Sistem tarafından spam olarak işaretlenen e-posta sayısı | 46 |
| Tespit edilemeyen gerçek spam sayısı (Yanlış Negatif - FN) | 10 |

---

## 2. Temel Sınıflandırma Sayılarının Hesaplanması

Verilen değerler kullanılarak dört temel sınıflandırma sonucu (Karışıklık Matrisi bileşenleri) aşağıdaki şekilde hesaplanmıştır:

1. **Doğru Tespit Edilen Spam E-Posta (True Positive - TP):**
   $$\text{TP} = \text{Gerçek Spam} - \text{Tespit Edilemeyen Gerçek Spam}$$
   $$\text{TP} = 40 - 10 = 30$$

2. **Yanlışlıkla Spam Olarak İşaretlenen Normal E-Posta (False Positive - FP):**
   $$\text{FP} = \text{Spam Olarak İşaretlenen} - \text{TP}$$
   $$\text{FP} = 46 - 30 = 16$$

3. **Gerçek Normal E-Posta Sayısı:**
   $$\text{Gerçek Normal} = \text{Toplam E-Posta} - \text{Gerçek Spam}$$
   $$\text{Gerçek Normal} = 200 - 40 = 160$$

4. **Doğru Sınıflandırılan Normal E-Posta (True Negative - TN):**
   $$\text{TN} = \text{Gerçek Normal} - \text{FP}$$
   $$\text{TN} = 160 - 16 = 144$$

**Sağlama (Toplam Kontrolü):**
$$\text{TP} + \text{FP} + \text{FN} + \text{TN} = 30 + 16 + 10 + 144 = 200 \text{ (Doğrulandı)}$$

---

## 3. Dört Sınıflandırma Sonucu Tablosu (Karışıklık Matrisi)

| Gerçek Durum \ Sistem Tahmini | Spam Olarak İşaretlenen | Normal Olarak İşaretlenen | Toplam |
| :--- | :---: | :---: | :---: |
| **Gerçek Spam** | **30** (Doğru Pozitif - TP) | **10** (Yanlış Negatif - FN) | **40** |
| **Gerçek Normal** | **16** (Yanlış Pozitif - FP) | **144** (Doğru Negatif - TN) | **160** |
| **Toplam** | **46** | **154** | **200** |

### Özet Liste
* **Doğru tespit edilen spam (TP):** 30
* **Yanlışlıkla spam işaretlenen normal e-posta (FP):** 16
* **Tespit edilemeyen gerçek spam (FN):** 10
* **Doğru sınıflandırılan normal e-posta (TN):** 144

---

## 4. Olasılık Hesaplamaları

### a) Bir e-postanın gerçekten spam olma olasılığı
$$P(\text{Gerçek Spam}) = \frac{\text{Gerçek Spam Sayısı}}{\text{Toplam E-Posta Sayısı}} = \frac{40}{200} = \frac{1}{5} = 0{,}20 = \%20$$

* **Yorum:** Sisteme gelen her 5 e-postadan 1'i gerçekten spam mesajıdır.

---

### b) Gerçek bir spam e-postanın sistem tarafından tespit edilme olasılığı (Duyarlılık / Recall)
$$P(\text{Spam İşaretli} \mid \text{Gerçek Spam}) = \frac{\text{TP}}{\text{TP} + \text{FN}} = \frac{30}{40} = \frac{3}{4} = 0{,}75 = \%75$$

* **Yorum:** Sistem gerçek spam e-postaların %75'ini yakalayabilmekte, %25'ini (10 e-posta) ise kaçırmaktadır.

---

### c) Spam olarak işaretlenen bir e-postanın gerçekten spam olma olasılığı (Kesinlik / Precision)
$$P(\text{Gerçek Spam} \mid \text{Spam İşaretli}) = \frac{\text{TP}}{\text{TP} + \text{FP}} = \frac{30}{46} = \frac{15}{23} \approx 0{,}6522 = \%65{,}22$$

* **Yorum:** Sistemin spam klasörüne attığı e-postaların yaklaşık %65,22'si gerçekten spamdır; kalan %34,78'lik kısım (16/46) yanlış alarmlardan oluşmaktadır.

---

### d) Normal bir e-postanın yanlışlıkla spam olarak işaretlenme olasılığı (Yanlış Pozitif Oranı / FPR)
$$P(\text{Spam İşaretli} \mid \text{Gerçek Normal}) = \frac{\text{FP}}{\text{FP} + \text{TN}} = \frac{16}{160} = \frac{1}{10} = 0{,}10 = \%10$$

* **Yorum:** Üniversiteye gelen her 10 normal e-postadan 1'i yanlışlıkla spam klasörüne gönderilmektedir.
