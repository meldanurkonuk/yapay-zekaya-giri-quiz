# Spam E-posta Karar Kuralları

## 1. Karar Sisteminin Amacı
Amaç, e-postalara verilen spam skorlarına göre hangi işlemin yapılacağını belirlemektir. Skor yükseldikçe e-postanın spam olma ihtimali de artar, ancak bu skor tek başına kesin bir doğruluk garantisi vermez.

## 2. Belirlenen Karar Aralıkları

| Spam skoru | Karar | Yapılacak işlem |
|---|---|---|
| %80 ve üzeri | Spam | Doğrudan spam klasörüne gönder |
| %40 ve üzeri, %80'den az | İnsan kontrolü | Kullanıcı veya görevli incelesin |
| %40'tan az | Normal | Gelen kutusunda bırak |

## 3. Kuralların E-postalara Uygulanması

| E-posta | Spam skoru | Karar | Açıklama |
|---|---:|---|---|
| A | %95 | Spam klasörü | Skor oldukça yüksek, %80 sınırını geçiyor. |
| B | %72 | İnsan kontrolü | Spam ihtimali var ama otomatik karar için yeterli değil. |
| C | %42 | İnsan kontrolü | Alt sınıra yakın, kesin karar verilemiyor. |
| D | %15 | Gelen kutusu | Skor oldukça düşük. |
| E | %83 | Spam klasörü | %80 sınırını geçiyor. |

## 4. Eşiklerin Seçilme Nedeni
- **Üst eşik (%80):** Yalnızca spam ihtimali yüksek e-postaların otomatik olarak spam klasörüne gitmesi için seçilmiştir. Böylece önemli bir okul duyurusunun yanlışlıkla spam klasörüne düşme riski azalır.
- **Alt eşik (%40):** Bu değerin altındaki e-postalarda spam ihtimali düşük kabul edilmiştir. Eşiğin daha düşük olması insan kontrolüne gereğinden fazla e-posta gönderir, daha yüksek olması ise spam mesajların gelen kutusuna düşme riskini artırır.
- **Ara bölge (%40–%80):** Kararın belirsiz olduğu e-postalar insana yönlendirilerek hatalı kararların azaltılması amaçlanmıştır.

## 5. Genel Değerlendirme
Bu sistemde e-postalar yalnızca spam veya normal olarak ikiye ayrılmaz, arada şüpheli bir kategori de bulunur. Bence bu yöntem daha kullanışlıdır, çünkü yapay zekâ her zaman doğru sonuç veremez ve insan kontrolü önemli bir güvenlik adımıdır. Eşikler, sistemin performansına ve kullanım amacına göre yeniden düzenlenebilir.
