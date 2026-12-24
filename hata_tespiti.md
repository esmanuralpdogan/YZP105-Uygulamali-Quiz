# Görev 2 - Yapay Zekânın Hatalarını Bulma

Aşağıda bir yapay zekâ aracının sistem hakkında yaptığı 5 değerlendirme tek tek incelenmiş, doğruluk durumları belirtilmiş, nedenleri açıklanmış, düzeltmeleri yapılmış ve sayısal ifadeler **`0-2` veri seti** üzerinden doğrulanmıştır.

---

### İfade 1: *"Toplam e-posta sayısının tamamı doğru sınıflandırılmıştır."*
* **Değerlendirme:** **YANLIŞ**
* **Neden:** Sistemin hem yanlış pozitif (normal e-postayı spam sayma) hem de yanlış negatif (spam e-postayı kaçırma) hataları bulunmaktadır. Dolayısıyla tüm e-postalar doğru sınıflandırılmamıştır.
* **Sayısal Doğrulama (`0-2` Veri Seti):**
  * Doğru sınıflandırılan toplam e-posta: $\text{TP} + \text{TN} = 30 + 144 = 174$
  * Hatalı sınıflandırılan toplam e-posta: $\text{FP} + \text{FN} = 16 + 10 = 26$
  * Genel doğruluk oranı (Accuracy): $\frac{174}{200} = 0{,}87 = \%87$ (Hata oranı: $\%13$).
* **Düzeltilmiş İfade:** *"Toplam 200 e-postanın tamamı değil, 174'ü (%87) doğru sınıflandırılmış; 26 e-postada (%13) sınıflandırma hatası yapılmıştır."*

---

### İfade 2: *"Gerçek spamların tespit edilme olasılığı ile spam olarak işaretlenen bir e-postanın gerçekten spam olma olasılığı her zaman aynıdır."*
* **Değerlendirme:** **YANLIŞ**
* **Neden:** Bu iki kavram birbirinin tersi yönünde tanımlanan farklı koşullu olasılıklardır. İlki **Duyarlılık (Recall)**, ikincisi **Kesinlik (Precision)** metriğidir. Payları aynı ($\text{TP}$) olsa da paydaları farklıdır ($\text{TP} + \text{FN}$ ile $\text{TP} + \text{FP}$). Yalnızca $\text{FP} = \text{FN}$ olduğu özel bir durumda sayısal olarak eşit çıkabilirler; genel olarak aynı değillerdir.
* **Sayısal Doğrulama (`0-2` Veri Seti):**
  * Gerçek spamların tespit edilme olasılığı (Recall): $\frac{30}{40} = \%75$
  * Spam işaretlenen bir e-postanın gerçekten spam olma olasılığı (Precision): $\frac{30}{46} \approx \%65{,}22$
  * Görüldüğü üzere $\%75 \neq \%65{,}22$ olduğundan iki olasılık eşit değildir.
* **Düzeltilmiş İfade:** *"Gerçek spamların tespit edilme olasılığı (Duyarlılık) ile spam olarak işaretlenen bir e-postanın gerçekten spam olma olasılığı (Kesinlik) farklı koşullu olasılıklardır ve yalnızca yanlış pozitif ile yanlış negatif sayıları eşit olduğunda aynı değeri alabilirler."*

---

### İfade 3: *"Bir model %95 güven skoru veriyorsa yanlış karar verme ihtimali bulunmaz."*
* **Değerlendirme:** **YANLIŞ**
* **Neden:** Yapay zekâ modellerinin ürettiği güven skorları mutlak kesinlik değil, istatistiksel bir olasılık tahminidir. İyi kalibre edilmiş bir modelde bile %95 güven skoru, benzer kararların yaklaşık %5'inde hata yapılma ihtimali bulunduğu anlamına gelir. Ayrıca modelin eğitim verisinden farklı yeni spam teknikleriyle karşılaşması veya aşırı özgüvenli (kötü kalibre edilmiş) olması durumunda gerçek hata payı %5'in de üzerine çıkabilir.
* **Düzeltilmiş İfade:** *"Bir modelin %95 güven skoru vermesi kararın yüksek olasılıkla doğru olduğunu gösterir; ancak bu kesinlik anlamına gelmez ve en azından kalan %5'lik olasılık dâhilinde (kalibrasyon sorunlarında daha da fazla) yanlış karar verme ihtimali her zaman vardır."*

---

### İfade 4: *"Normal bir e-postanın yanlışlıkla spam klasörüne gönderilmesi önemsizdir."*
* **Değerlendirme:** **YANLIŞ**
* **Neden:** Bir üniversite ortamında yanlış pozitif (False Positive) hatalarının maliyeti son derece yüksektir. Sınav duyurusu, ders kayıt onayı, burs/staj kabulü, akademik danışman mesajı veya resmi idari tebligatların spam klasörüne düşmesi, öğrencilerin ve akademisyenlerin telafisi zor hak kayıpları yaşamasına yol açabilir.
* **Sayısal Doğrulama (`0-2` Veri Seti):**
  * Veri setimizde 160 normal e-postanın **16'sı (%10)** yanlışlıkla spam olarak işaretlenmiştir. Her 10 meşru e-postadan 1'inin kaybolması bir üniversite e-posta sistemi için kritik ve kabul edilemez bir risktir.
* **Düzeltilmiş İfade:** *"Normal bir e-postanın yanlışlıkla spam klasörüne gönderilmesi (yanlış pozitif), özellikle üniversite gibi kritik bildirimlerin yapıldığı ortamlarda önemli bilgi ve hak kayıplarına neden olabileceği için oldukça kritiktir."*

---

### İfade 5: *"Yapay zekâ sistemlerinde insan kontrolüne ihtiyaç yoktur."*
* **Değerlendirme:** **YANLIŞ**
* **Neden:** Yapay zekâ sistemleri olasılıksal çalışır; yeni sosyal mühendislik yöntemlerini, bağlama bağlı istisnaları veya gri alanda kalan mesajları her zaman hatasız ayırt edemez. Özellikle orta düzey güven skoruna sahip belirsiz e-postalarda "insan döngüsünde" (Human-in-the-Loop) denetimi hem hatalı kararların önlenmesi hem de modelin geri bildirimlerle güncellenmesi için zorunludur.
* **Düzeltilmiş İfade:** *"Yapay zekâ sistemleri rutin kararları otomatikleştirse de belirsiz durumların incelenmesi, kritik hataların önlenmesi ve modelin sürekli iyileştirilmesi için insan kontrolüne ihtiyaç duyulur."*
