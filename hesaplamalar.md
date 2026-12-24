Spam E-posta Tespit Sistemi – Hesaplamalar
1. Sistemin Amacı

Spam e-posta tespit sisteminin amacı, gelen e-postaların istenmeyen veya zararlı mesaj olup olmadığını belirlemektir.

Sistem, e-postaları inceleyerek spam olarak değerlendirdiği mesajları spam klasörüne yönlendirir. Normal olduğunu düşündüğü e-postaları ise gelen kutusunda bırakır.

Bu sayede kullanıcıların gereksiz mesajlarla karşılaşma ihtimali azalır ve şüpheli e-postalara karşı daha dikkatli olmaları sağlanır.

2. Sistemin Girdileri ve Çıktıları
Girdiler

Sistemin değerlendirme yapabilmesi için aşağıdaki bilgilere ihtiyacı vardır:

E-postanın gönderen adresi.
E-postanın konu başlığı.
E-posta içeriği.
E-postada bulunan bağlantılar.
Şüpheli kelimeler ve ifadeler.
Kişisel bilgi veya şifre isteyen mesajlar.
Çıktılar

Sistem değerlendirme sonucunda üç farklı çıktı üretebilir:

Spam: E-posta spam klasörüne gönderilir.
Normal: E-posta gelen kutusunda bırakılır.
Şüpheli: E-posta insan kontrolüne yönlendirilir.
3. Kullanılan Veriler

Çalışmada toplam 200 e-posta değerlendirilmiştir.

E-posta türü	Spam işaretlenen	Spam işaretlenmeyen	Toplam
Gerçek spam	30	10	40
Normal e-posta	16	144	160
Toplam	46	154	200

Tablodan görüldüğü üzere 40 gerçek spam e-postanın 30 tanesi doğru şekilde spam olarak işaretlenmiştir. 10 tanesi ise spam olarak tespit edilememiştir.

Normal e-postaların 144 tanesi doğru şekilde normal olarak bırakılmış, 16 tanesi ise yanlışlıkla spam olarak işaretlenmiştir.

4. Sistemin Hata Yaptığı Durumlar

Spam tespit sisteminde iki farklı hata türü bulunmaktadır.

4.1. Yanlış Pozitif (False Positive)

Normal bir e-postanın yanlışlıkla spam olarak işaretlenmesidir.

Bu çalışmada 16 normal e-posta yanlışlıkla spam olarak sınıflandırılmıştır.

Örneğin önemli bir okul duyurusunun spam klasörüne düşmesi bu duruma örnek verilebilir.

4.2. Yanlış Negatif (False Negative)

Gerçek bir spam e-postanın spam olarak işaretlenmemesidir.

Bu çalışmada 10 gerçek spam e-posta sistem tarafından normal olarak değerlendirilmiştir.

Örneğin sahte bir ödül kazanma mesajının gelen kutusuna düşmesi bu duruma örnek olabilir.

5. Olasılık Hesaplamaları
5.1. Rastgele Seçilen Bir E-postanın Spam Olma Olasılığı

Toplam 200 e-posta bulunmaktadır. Bunların 40 tanesi gerçek spam e-postadır.

Formül:

P(Spam) = Gerçek spam sayısı / Toplam e-posta sayısı

Sayıları yerine koyma:

P(Spam) = 40 / 200

P(Spam) = 0,20

Yüzde sonucu:

P(Spam) = 0,20 × 100 = %20

Sonuç olarak rastgele seçilen bir e-postanın spam olma olasılığı %20'dir.

5.2. Gerçek Spam E-postanın Spam Olarak İşaretlenme Olasılığı

Gerçek spam e-posta sayısı 40'tır. Bunların 30 tanesi sistem tarafından spam olarak işaretlenmiştir.

Formül:

P(Spam olarak işaretlenme | Gerçek spam) = Doğru tespit edilen spam / Gerçek spam sayısı

Sayıları yerine koyma:

P = 30 / 40

P = 0,75

Yüzde sonucu:

P = 0,75 × 100 = %75

Sonuç olarak sistem, gerçek spam e-postaların %75'ini doğru şekilde tespit etmektedir.

5.3. Normal E-postanın Yanlışlıkla Spam Olarak İşaretlenme Olasılığı

Toplam 160 normal e-posta bulunmaktadır. Bunların 16 tanesi yanlışlıkla spam olarak işaretlenmiştir.

Formül:

P(Spam olarak işaretlenme | Normal e-posta) = Yanlış işaretlenen normal e-posta / Toplam normal e-posta

Sayıları yerine koyma:

P = 16 / 160

P = 0,10

Yüzde sonucu:

P = 0,10 × 100 = %10

Sonuç olarak normal e-postaların %10'u yanlışlıkla spam olarak işaretlenmektedir.

5.4. Spam Olarak İşaretlenen Bir E-postanın Gerçekten Spam Olma Olasılığı

Sistem toplam 46 e-postayı spam olarak işaretlemiştir. Bunların 30 tanesi gerçekten spamdir.

Bu hesaplama, spam olarak işaretlenen bir e-postanın gerçekten spam olma ihtimalini gösterir.

Formül:

P(Gerçek spam | Spam olarak işaretlenmiş) = Doğru tespit edilen spam / Spam olarak işaretlenen toplam e-posta

Sayıları yerine koyma:

P = 30 / 46

P ≈ 0,6522

Yüzde sonucu:

P = 0,6522 × 100 ≈ %65,22

Sonuç olarak sistemin spam olarak işaretlediği bir e-postanın gerçekten spam olma olasılığı yaklaşık %65,22'dir.

6. Hesaplamaların Genel Özeti
Hesaplama	Sonuç
Rastgele seçilen e-postanın spam olma olasılığı	%20
Gerçek spam e-postayı tespit etme olasılığı	%75
Normal e-postanın yanlışlıkla spam işaretlenme olasılığı	%10
Spam işaretlenen e-postanın gerçekten spam olma olasılığı	%65,22
7. Genel Yorum

Hesaplamalara göre sistem gerçek spam e-postaların %75'ini tespit edebilmektedir. Ancak gerçek spam e-postaların %25'ini kaçırmaktadır.

Diğer taraftan normal e-postaların %10'u yanlışlıkla spam klasörüne gönderilmektedir.

Özellikle son hesaplama önemlidir. Çünkü sistemin spam olarak işaretlediği her e-posta gerçekten spam değildir. Bu sonuç, sistemin kararlarının kesin kabul edilmemesi ve gerektiğinde insan tarafından kontrol edilmesi gerektiğini göstermektedir.
