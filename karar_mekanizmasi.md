# Görev 3 - Karar Mekanizması Tasarlama

## 1. İki Sistem İçin Karar Aralıklarının Belirlenmesi

* **Sistem 1 (Spam Engelleme Odaklı):** Daha fazla spam mesajı yakalamayı amaçladığı için spam eşiği daha düşük tutulmuştur. Şüpheli bölgedeki e-postalar daha kolay spam olarak engellenir veya insan kontrolüne yönlendirilir.
* **Sistem 2 (Normal Mesajları Koruma Odaklı):** Normal e-postaların yanlışlıkla engellenmesini (False Positive) azaltmayı amaçladığı için otomatik spam eşiği yüksek tutulmuştur. Yalnızca çok yüksek olasılıklı mesajlar doğrudan engellenir; orta-yüksek şüpheli bölge insan kontrolüne bırakılır.

| Karar Sınıfı | Sistem 1 Aralıkları (Agresif Spam Engelleme) | Sistem 2 Aralıkları (Normal Mesaj Koruma) |
| :--- | :---: | :---: |
| **Spam** | `%65 – %100` | `%90 – %100` |
| **İnsan Kontrolü** | `%25 – %64` | `%50 – %89` |
| **Normal** | `%0 – %24` | `%0 – %49` |

---

## 2. Altı E-Postanın İki Sistemdeki Karşılaştırmalı Sonuçları

| E-Posta | Spam Skoru | Sistem 1 Kararı | Sistem 2 Kararı | Fark Analizi |
| :---: | :---: | :---: | :---: | :--- |
| **A** | %98 | Spam | Spam | İki sistemde de açıkça spam. |
| **B** | %85 | Spam | İnsan Kontrolü | Sistem 1 doğrudan engeller; Sistem 2 olası yanlış pozitif riskine karşı kontrole gönderir. |
| **C** | %67 | Spam | İnsan Kontrolü | Sistem 1 engeller; Sistem 2 gri alan olarak değerlendirip kontrole alır. |
| **D** | %52 | İnsan Kontrolü | İnsan Kontrolü | İki sistemde de kararsızlık bölgesinde, insan incelemesi gerekir. |
| **E** | %29 | İnsan Kontrolü | Normal | Sistem 1 düşük riskte bile temkinli davranır; Sistem 2 normal kabul eder. |
| **F** | %8 | Normal | Normal | İki sistemde de açıkça normal. |

**Özet Dağılım:**
* **Sistem 1:** 3 Spam (A, B, C), 2 İnsan Kontrolü (D, E), 1 Normal (F)
* **Sistem 2:** 1 Spam (A), 3 İnsan Kontrolü (B, C, D), 2 Normal (E, F)

---

## 3. Sistem Tercihi ve Gerekçesi

Bu üniversite senaryosu için **Sistem 2** tercih edilmelidir.

### Tercih Nedenleri
1. **Yanlış Pozitif Maliyetinin Yüksekliği:** Bir üniversitede öğrencinin burs başvurusu, sınav/mazeret sonucu, staj kabulü veya ders duyurusu gibi kritik bir e-postasının yanlışlıkla engellenmesi, gelen kutusuna birkaç spam mesajın düşmesinden çok daha ciddi sonuçlar doğurur.
2. **Mevcut Veri Setindeki Yüksek Yanlış Alarm Oranı:** `0-2` veri setinde halihazırda normal e-postaların **%10'u (16/160)** yanlışlıkla spam işaretlenmekte ve spam olarak işaretlenen e-postaların **%34,78'i (16/46)** aslında normal e-posta çıkmaktadır. Sistem 1 gibi agresif bir eşik bu kaybı daha da büyütür.
3. **Dengeli İnsan Denetimi:** Sistem 2, yalnızca %90 ve üzeri kesinliğe sahip (A gibi) mesajları otomatik spam klasörüne gönderir; %50–%89 arasındaki belirsiz e-postaları (B, C, D) ise insan kontrolüne (ör. karantina özeti veya kullanıcı onayı) yönlendirerek hem güvenliği korur hem de meşru iletişimi riske atmaz.
