Spam E-posta Karar Kuralları
1. Karar Sisteminin Amacı

Spam karar sisteminin amacı, e-postalara verilen spam skorlarına göre hangi işlemin yapılacağını belirlemektir.

Her e-posta için 0 ile 100 arasında bir spam skoru oluşturulur.

Skor yükseldikçe e-postanın spam olma ihtimali de yükselir. Ancak bu skor tek başına kesin bir doğruluk garantisi vermez.

Bu nedenle sistemde üç farklı karar kategorisi kullanılmaktadır.

2. Belirlenen Karar Aralıkları
Spam skoru	Karar	Yapılacak işlem
%80–%100	Spam	Doğrudan spam klasörüne gönder
%40–%79	İnsan kontrolü	Kullanıcı veya görevli tarafından incelensin
%0–%39	Normal	Gelen kutusunda bırak
Karar Kurallarının Açıklaması

%80–%100: Doğrudan spam klasörüne gönder

Bu aralıktaki e-postaların spam olma ihtimali yüksek kabul edilir. Bu nedenle doğrudan spam klasörüne gönderilir.

%40–%79: İnsan kontrolüne yönlendir

Bu aralıktaki e-postalar kesin bir karar vermek için yeterince açık değildir. Normal bir e-posta da spam bir e-posta da olabilir. Bu nedenle insan tarafından incelenmesi daha doğru olacaktır.

%0–%39: Gelen kutusunda bırak

Bu aralıktaki e-postaların spam olma ihtimali düşük kabul edilir. Bu nedenle gelen kutusunda bırakılır.

3. E-postalara Karar Kurallarının Uygulanması

Verilen spam skorları:

E-posta	Spam skoru
A	%95
B	%72
C	%42
D	%15
E	%83

Belirlenen karar aralıklarına göre değerlendirme:

E-posta	Spam skoru	Karar kategorisi	Yapılacak işlem
A	%95	Spam	Spam klasörüne gönder
B	%72	İnsan kontrolü	İnsan tarafından incelensin
C	%42	İnsan kontrolü	İnsan tarafından incelensin
D	%15	Normal	Gelen kutusunda bırak
E	%83	Spam	Spam klasörüne gönder
4. Kararların Açıklanması
E-posta A – %95

Bu e-postanın spam skoru oldukça yüksektir. %80 sınırını geçtiği için doğrudan spam klasörüne gönderilir.

E-posta B – %72

Bu e-postanın spam skoru orta seviyededir. Spam olma ihtimali bulunduğu için doğrudan silmek yerine insan kontrolüne gönderilir.

E-posta C – %42

Bu e-posta belirlenen insan kontrolü aralığının alt sınırına yakındır. Bu nedenle kesin karar vermek yerine kontrol edilmesi daha uygundur.

E-posta D – %15

Spam skoru oldukça düşüktür. Bu nedenle normal e-posta olarak kabul edilir ve gelen kutusunda bırakılır.

E-posta E – %83

Bu e-postanın spam skoru %80 sınırını geçtiği için spam klasörüne gönderilir.

5. Eşiklerin Seçilme Nedeni

Karar aralıkları belirlenirken yanlış sınıflandırma ihtimali dikkate alınmıştır.

%80 sınırının seçilmesinin nedeni, yalnızca spam olma ihtimali yüksek görünen e-postaların otomatik olarak spam klasörüne gönderilmesini sağlamaktır.

%40 ile %79 arasındaki e-postaların insan kontrolüne yönlendirilmesi ise yanlış karar verilmesini azaltmayı amaçlamaktadır.

Özellikle önemli bir okul duyurusunun veya iş e-postasının yanlışlıkla spam klasörüne düşmesi istenmeyen bir durumdur.

Bu nedenle orta seviyedeki skorlar için insan kontrolü tercih edilmiştir.

6. Genel Değerlendirme

Bu karar sistemi sayesinde e-postalar yalnızca spam veya normal olarak iki gruba ayrılmamaktadır. Arada şüpheli bir kategori de bulunmaktadır.

Bence bu yöntem daha kullanışlıdır. Çünkü yapay zekânın her zaman doğru sonuç veremeyeceği düşünüldüğünde insan kontrolü önemli bir güvenlik adımıdır.

Ayrıca belirlenen eşikler gerektiğinde sistemin performansına ve kullanım amacına göre yeniden düzenlenebilir.
