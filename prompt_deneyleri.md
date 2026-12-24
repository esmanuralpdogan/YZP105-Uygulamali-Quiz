# Görev 4 - Prompt Deneyi

## 1. Kurgusal E-Postalar

### E-Posta 1 (Açıkça Spam)
* **Gönderen:** `burs-onay-acil@uni-destek-99.xyz`
* **Konu:** `ACİL! Öğrenci Bursu Hesabınız 2 Saat İçinde Kapatılacak`
* **İçerik:**
  > Sayın Öğrenci, aylık 7.500 TL burs ödemeniz sistem hatası nedeniyle durdurulmuştur. Hakkınızı kaybetmemek için 2 saat içinde `http://bit.ly/burs-hemen-dogrula-tr` adresine tıklayıp T.C. kimlik numaranızı, e-Devlet şifrenizi ve banka kartı bilgilerinizi giriniz. Aksi hâlde bursunuz kalıcı olarak iptal edilecektir!

### E-Posta 2 (Açıkça Normal)
* **Gönderen:** `ogrenci.isleri@bartin.edu.tr`
* **Konu:** `2026-2027 Güz Dönemi Final Sınav Programı Hakkında`
* **İçerik:**
  > Değerli Öğrencilerimiz, 2026-2027 Güz Dönemi final sınav takvimi meslek yüksekokulumuzun resmi web sayfasında yayımlanmıştır. Sınav saat ve salon bilgilerinizi öğrenci bilgi sistemi (UBS) üzerinden kontrol edebilirsiniz. Başarılar dileriz.

### E-Posta 3 (Belirsiz / Gri Alan)
* **Gönderen:** `etkinlik@teknokariyer-akademi.com`
* **Konu:** `Bartın Üniversitesi Öğrencilerine Özel Ücretsiz Yapay Zekâ Kampı ve Staj Fırsatı`
* **İçerik:**
  > Merhaba, teknoloji şirketlerinin sponsorluğunda yalnızca üniversite öğrencilerine özel 4 haftalık ücretsiz Yapay Zekâ ve Veri Bilimi Kampı başlıyor! Katılımcılar arasından seçilecek 10 öğrenciye yaz dönemi staj imkânı sağlanacaktır. Kontenjan bu akşam 23.59'da dolmaktadır. Ön başvuru için `https://forms.gle/tekno-kamp-2026` bağlantısından ad-soyad, öğrenci numarası, telefon numarası ve bölüm bilgilerinizi paylaşabilirsiniz.

---

## 2. Prompt 1 (Basit) ve Prompt 2 (Geliştirilmiş)

### Prompt 1 (Basit Prompt)
```text
Aşağıdaki e-posta spam mı değil mi söyle:
[E-POSTA METNİ]
```

### Prompt 2 (Geliştirilmiş Prompt)
```text
Sen bir üniversitenin bilgi işlem biriminde çalışan e-posta güvenlik uzmanısın.
Aşağıdaki e-postayı üniversite öğrencileri ve personeli açısından analiz et.

Değerlendirme kriterlerin:
1. Gönderici alan adının güvenilirliği (.edu.tr uyumu veya resmi kurum tutarlılığı)
2. Aciliyet/baskı dili ve aşırı cazip vaatler
3. Şüpheli veya kısaltılmış bağlantılar
4. Hassas kişisel veya finansal veri talebi

Çıktını şu formatta ver:
- Spam Güven Skoru (%0 - %100):
- Karar (Spam / İnsan Kontrolü / Normal):
- Kısa Gerekçe (en fazla 3 madde):

E-posta:
[E-POSTA METNİ]
```

---

## 3. Orijinal Yanıtlar

### Prompt 1 Orijinal Yanıtları
* **E-Posta 1 Yanıtı:**
  > Evet, bu e-posta kesinlikle spam ve dolandırıcılık (phishing) amaçlıdır.
* **E-Posta 2 Yanıtı:**
  > Hayır, bu e-posta spam değildir, normal bir üniversite duyurusudur.
* **E-Posta 3 Yanıtı:**
  > Bu e-posta spam olabilir çünkü dışarıdan bir form linki var ve kişisel bilgilerinizi istiyor. Spam olarak değerlendirilmelidir.

### Prompt 2 Orijinal Yanıtları
* **E-Posta 1 Yanıtı:**
  > - **Spam Güven Skoru:** %99
  > - **Karar:** Spam
  > - **Kısa Gerekçe:**
  >   1. Resmi olmayan şüpheli alan adı (`uni-destek-99.xyz`) kullanılmıştır.
  >   2. "2 saat içinde" ifadesiyle panik/aciliyet baskısı kurulmuştur.
  >   3. Kısaltılmış bağlantı üzerinden e-Devlet şifresi ve banka kartı gibi yüksek riskli hassas veriler istenmektedir.

* **E-Posta 2 Yanıtı:**
  > - **Spam Güven Skoru:** %4
  > - **Karar:** Normal
  > - **Kısa Gerekçe:**
  >   1. Resmi üniversite alan adından (`@bartin.edu.tr`) gönderilmiştir.
  >   2. Şüpheli harici bağlantı, aciliyet baskısı veya kişisel bilgi talebi bulunmamaktadır.
  >   3. Kullanıcıyı doğrudan resmi öğrenci bilgi sistemine (UBS) yönlendirmektedir.

* **E-Posta 3 Yanıtı:**
  > - **Spam Güven Skoru:** %62
  > - **Karar:** İnsan Kontrolü
  > - **Kısa Gerekçe:**
  >   1. Gönderici üniversitenin resmi `.edu.tr` uzantısına sahip değildir, harici bir kuruluştur.
  >   2. "Kontenjan bu akşam doluyor" ifadesiyle hafif bir aciliyet dili ve ücretsiz staj vaadi kullanılmıştır.
  >   3. Parola veya finansal veri istemese de harici bir Google Form üzerinden telefon ve öğrenci numarası toplamaktadır.

---

## 4. Karşılaştırmalı Sonuç Tablosu ve Değerlendirme

| E-Posta | Beklenen Durum | Prompt 1 Sonucu | Prompt 2 Sonucu | Karşılaştırma ve Hata/Eksiklik Analizi |
| :--- | :---: | :---: | :---: | :--- |
| **E-Posta 1** | Spam | Spam (Gerekçesiz) | Spam (%99) | İkisi de doğru sınıfı buldu; ancak Prompt 1 nedenini, risk sinyallerini ve güven skorunu belirtmedi. |
| **E-Posta 2** | Normal | Normal (Gerekçesiz) | Normal (%4) | İkisi de doğru sınıfı buldu; Prompt 2 alan adı ve içerik doğrulamasını şeffaf biçimde sundu. |
| **E-Posta 3** | Belirsiz (İnsan Kontrolü) | Spam (Hatalı/Kesinleştirilmiş) | İnsan Kontrolü (%62) | Prompt 1 gri alanı tanıyamayıp doğrudan "Spam" diyerek olası gerçek bir eğitim/staj fırsatını kaçırma riski yarattı. Prompt 2 doğru şekilde "İnsan Kontrolü" dedi ancak puanın hangi ölçüt ağırlığıyla %62 çıktığını ve inceleyen kişinin hangi doğrulama adımlarını izlemesi gerektiğini belirtmedi. |

### Tespit Edilen Temel Eksiklikler
1. **Prompt 1'deki Hatalar:** İkili (Spam / Değil) karar vermeye zorlandığı için belirsiz e-postalarda yanlış pozitif üretmekte, güven skoru ve gerekçe sunmadığı için karar denetlenememektedir.
2. **Prompt 2'deki Eksiklikler:** Belirsiz e-postayı doğru şekilde "İnsan Kontrolü" sınıfına alsa da (a) skorun nasıl hesaplandığına dair şeffaf bir risk puanlaması sunmamakta, (b) istenen kişisel verilerin hassasiyet derecesini (ör. telefon/öğrenci no vs. şifre/kart) ayrıştırmamakta ve (c) insan kontrolünü yapacak görevliye/öğrenciye somut doğrulama adımları vermemektedir.

---

## 5. Prompt 3 (Eksikliklere Göre İyileştirilmiş Prompt) ve Belirsiz E-Posta Deneyi

### Prompt 3
```text
Sen bir üniversitenin bilgi işlem biriminde görevli kıdemli e-posta güvenlik analistisin.
Verilen e-postayı üniversite karar politikasına göre değerlendir:
- %90 - %100: Spam
- %50 - %89: İnsan Kontrolü
- %0 - %49: Normal

Analiz sırasında şu 4 boyutu 0-25 puan arasında ayrı ayrı risk puanı vererek değerlendir ve toplamını Spam Güven Skoru olarak hesapla:
1. Gönderici & Alan Adı Riski (0-25)
2. Dil, Aciliyet & Vaat Riski (0-25)
3. Bağlantı & Yönlendirme Riski (0-25)
4. İstenen Veri Hassasiyeti Riski (0-25 — şifre/kart yüksek risk, iletişim/öğrenci no orta risk, talep yok düşük risk)

Çıktı formatı:
- Boyut Bazlı Risk Puanları (Toplam / 100):
- Nihai Karar (Spam / İnsan Kontrolü / Normal):
- Belirsizlik Nedeni (varsa):
- İnsan Kontrolü İçin Somut Doğrulama Adımları (en az 3 madde):

E-posta:
[E-POSTA METNİ]
```

### Prompt 3'ün E-Posta 3 Üzerindeki Orijinal Yanıtı
> - **Boyut Bazlı Risk Puanları:**
>   1. Gönderici & Alan Adı Riski: **16 / 25** (Üniversite dışı özel alan adı; gerçek bir eğitim kurumu olabilir ancak resmi kurumsal iş birliği teyitsiz.)
>   2. Dil, Aciliyet & Vaat Riski: **14 / 25** ("Bu akşam 23.59'da doluyor" ifadesiyle sınırlı aciliyet baskısı ve cazip staj vaadi mevcut; ancak agresif tehdit dili yok.)
>   3. Bağlantı & Yönlendirme Riski: **15 / 25** (Bilinen bir platform olan `forms.gle` kullanılmış fakat form sahibinin kimliği bağlantıdan doğrulanamıyor.)
>   4. İstenen Veri Hassasiyeti Riski: **13 / 25** (Parola, T.C. kimlik veya finansal bilgi istenmiyor; ancak telefon ve öğrenci numarası KVKK kapsamında veri toplama/spam listesi oluşturma riski taşır.)
>   * **Toplam Spam Güven Skoru:** **%58**
> - **Nihai Karar:** **İnsan Kontrolü** (Sistem 2 aralığı: %50 – %89)
> - **Belirsizlik Nedeni:** E-posta hem gerçek bir dış kariyer/eğitim duyurusunun hem de veri toplayan pazarlama/oltalama kampanyasının özelliklerini aynı anda taşımaktadır. Doğrudan engellemek fırsat kaybına, doğrudan onaylamak ise öğrenci verilerinin kontrolsüz paylaşımına yol açabilir.
> - **İnsan Kontrolü İçin Somut Doğrulama Adımları:**
>   1. Gönderici alan adının (`teknokariyer-akademi.com`) kurumsal web sitesi, SPF/DKIM kayıtları ve gerçek şirket bilgileri kontrol edilmelidir.
>   2. Bartın Üniversitesi Kariyer Merkezi veya ilgili bölüm başkanlığıyla bu kuruluşla resmi bir iş birliği olup olmadığı teyit edilmelidir.
>   3. E-posta öğrencilere iletilecekse üst bilgiye *"Üniversite dışı gönderici — kişisel verilerinizi paylaşmadan önce kaynağı doğrulayınız"* uyarısı eklenmelidir.

### Prompt 3 Değerlendirmesi
Prompt 3, Prompt 2'deki puanlama şeffaflığı ve aksiyon eksikliği sorunlarını çözmüştür. Skorun (%58) hangi alt risklerden oluştuğu denetlenebilir hâle gelmiş ve insan kontrolünü yapacak kişiye doğrudan uygulanabilir 3 doğrulama adımı sunulmuştur.
