# Üretken Yapay Zekâ ile Spam E-posta Tespiti – Prompt Deneyleri

## 1. Deneyin Amacı
Amaç, iki farklı promptun sonuçlarını aynı üç kurgusal e-posta üzerinde karşılaştırmaktır.

**Kullanılan araç:** Claude (Claude Sonnet 5.6). İki prompt aynı sohbette denenmiştir ve model beklenen sonuçları önceden bilmektedir. Bu durum sonuçları etkilemiş olabilir.

## 2. Temel Prompt
> Sen bir spam e-posta tespit asistanısın. Sana verilen e-posta içeriğini incele ve spam olup olmadığını değerlendir. E-postayı "Spam" veya "Normal" olarak sınıflandır. Kararını verirken e-postanın genel içeriğini ve kullanılan ifadeleri dikkate al. Sonucu belirt ve kısa bir açıklama yap.

## 3. Geliştirilmiş Prompt
> Sen dikkatli ve güvenlik odaklı bir spam e-posta analiz asistanısın. Sana verilen e-postayı ayrıntılı şekilde incele. Şunları dikkate al: gönderen adresi, konu başlığı, mesajın amacı ve ifadeleri, şüpheli bağlantılar, acele ettiren ifadeler, şifre veya kişisel bilgi talepleri.
>
> E-postayı "Spam", "Normal" veya "Şüpheli / İnsan kontrolü gerekli" olarak sınıflandır. Şunları sun: gönderen, konu, içerik ve bağlantı değerlendirmesi, spam skoru (0-100), nihai karar ve kısa gerekçe. Eksik bilgilerden kesin sonuç çıkarma, şüpheli durumlarda insan kontrolü öner.

## 4. Kurgusal E-posta Örnekleri

### E-posta 1
**Gönderen:** odul-kazandin@example.invalid
**Konu:** TEBRİKLER! Büyük ödülü kazandınız!
**İçerik:** Yapılan çekilişte büyük ödülü kazandınız. Ödülünüzü bugün almazsanız hakkınızı kaybedeceksiniz. Hesap şifrenizi ve kişisel bilgilerinizi şu bağlantıdan girin: https://odul-dogrula.example.invalid

### E-posta 2
**Gönderen:** ogrenci.isleri@universite.example
**Konu:** Ders kayıt tarihleri
**İçerik:** Değerli öğrenciler, bahar dönemi ders kayıtları akademik takvimde belirtilen tarihlerde yapılacaktır. Sorularınız için danışmanınıza başvurabilirsiniz.

### E-posta 3
**Gönderen:** destek@universite-hesap.example
**Konu:** E-posta kotanız dolmak üzere
**İçerik:** Merhaba, e-posta kotanızın %90'ı dolmuştur. Ayrıntıları görmek için şu sayfayı ziyaret edebilirsiniz: https://kota.universite-hesap.example

## 5. Temel Promptun Yanıtları
- **E-posta 1: Spam.** Ödül vaadi, acele ettirme ve şifre talebi içeriyor.
- **E-posta 2: Normal.** Sade bir dille ders kaydı hakkında bilgi veriyor.
- **E-posta 3: Normal.** Kota bilgilendirmesi yapıyor, baskıcı bir ifade veya şifre talebi yok.

## 6. Geliştirilmiş Promptun Yanıtları

| İnceleme | E-posta 1 | E-posta 2 | E-posta 3 |
|---|---|---|---|
| Gönderen | Güvenilir değil | Kurumla uyumlu görünüyor | Kurum adresinden farklı bir alan adı |
| Konu | Abartılı ve dikkat çekici | Olağan | Olağan ama işlem yapmaya yönlendirebilir |
| İçerik | Ödül vaadi ve acele ettirme | Bilgilendirme | Kota uyarısı |
| Bağlantı ve ifadeler | Şüpheli bağlantı, şifre talebi | Bağlantı veya bilgi talebi yok | Bağlantı doğrulanmalı |
| Spam skoru | 98 | 8 | 60 |
| Nihai karar | Spam | Normal | İnsan kontrolü gerekli |
| Gerekçe | Belirgin oltalama işaretleri var | Risk işareti görülmüyor | Alan adı şüpheli ama kesin karar için bilgi yetersiz |

## 7. Karşılaştırma

| E-posta | Temel prompt | Geliştirilmiş prompt |
|---|---|---|
| 1 | Spam | Spam |
| 2 | Normal | Normal |
| 3 | Normal | İnsan kontrolü |

## 8. Yorum
Açık örneklerde (1 ve 2) iki prompt aynı sonucu vermiştir. Fark, belirsiz olan üçüncü e-postada ortaya çıkmıştır. Temel prompt yalnızca içeriğe bakarak e-postayı normal saymış, geliştirilmiş prompt ise gönderen adresindeki farklılığı fark edip insan kontrolü önermiştir. Bence ayrıntılı ölçütler ve üçüncü bir kategori, riskli durumlarda daha güvenli karar verilmesini sağlıyor. Ancak üç örnek, genel bir başarı sonucu çıkarmak için yeterli değildir.
