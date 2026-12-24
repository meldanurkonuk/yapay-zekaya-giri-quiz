Üretken Yapay Zekâ ile Spam E-posta Tespiti – Prompt Deneyleri
1. Deneyin Amacı

Bu çalışmanın amacı, üretken yapay zekânın e-postaları spam veya normal olarak değerlendirmesini sağlamak ve farklı promptların sonuçlarını karşılaştırmaktır.

İlk olarak basit bir prompt hazırlanmıştır. Daha sonra e-postanın farklı özelliklerini dikkate alan geliştirilmiş bir prompt oluşturulmuştur.

İki prompt da aynı üç kurgusal e-posta örneği üzerinde değerlendirilmiştir.

2. Birinci Prompt: Temel Prompt

Aşağıdaki prompt, e-postanın genel içeriğine göre spam olup olmadığını değerlendirmek için hazırlanmıştır.

Temel Prompt Metni
Sen bir spam e-posta tespit asistanısın.

Sana verilen e-posta içeriğini incele ve bunun spam olup olmadığını değerlendir.

E-postayı iki kategoriden biriyle sınıflandır:

Spam
Normal

Kararını verirken e-postanın genel içeriğini ve kullanılan ifadeleri dikkate al.

Sonuç olarak e-postanın spam olup olmadığını belirt ve kısa bir açıklama yap.

3. İkinci Prompt: Geliştirilmiş Prompt

İkinci promptta e-postanın yalnızca genel içeriğine değil, farklı özelliklerine de dikkat edilmesi istenmiştir.

Geliştirilmiş Prompt Metni
Sen dikkatli ve güvenlik odaklı bir spam e-posta analiz asistanısın.

Sana verilen e-postayı ayrıntılı şekilde inceleyerek spam olup olmadığını değerlendir.

Değerlendirme yaparken aşağıdaki özellikleri dikkate al:

E-posta göndereni: Gönderen adresinin güvenilir görünüp görünmediğini incele.
Konu başlığı: Şüpheli, yanıltıcı veya aşırı dikkat çekici ifadeleri değerlendir.
E-posta içeriği: Mesajın amacını ve kullanılan ifadeleri incele.
Şüpheli bağlantılar: Güvenilir görünmeyen veya farklı sitelere yönlendirebilecek bağlantılara dikkat et.
Acil işlem ifadeleri: Kullanıcıyı acele karar vermeye zorlayan ifadeleri değerlendir.
Kişisel bilgi ve şifre talepleri: Şifre, banka bilgisi veya kişisel bilgi isteyen mesajları özellikle şüpheli kabul et.

E-postayı şu üç kategoriden biriyle sınıflandır:

Spam
Normal
Şüpheli / İnsan kontrolü gerekli

Sonuçta aşağıdaki bilgileri sun:

Gönderen değerlendirmesi
Konu başlığı değerlendirmesi
İçerik değerlendirmesi
Şüpheli bağlantı ve ifade değerlendirmesi
Spam olma skoru (0-100)
Nihai karar
Kararın kısa gerekçesi

Eksik bilgilerden kesin sonuç çıkarma. Şüpheli durumlarda insan kontrolü öner.

4. Kurgusal E-posta Örnekleri

Deneyde üç farklı özellikte e-posta hazırlanmıştır. Örneklerde gerçek kişi veya gerçek e-posta bilgisi kullanılmamıştır.

E-posta 1: Açıkça Spam Olan E-posta

Gönderen: odul-kazandin@example.invalid

Konu: TEBRİKLER! Büyük ödülü kazandınız!

İçerik:

Tebrikler! Yapılan çekilişte büyük ödülü kazandınız. Ödülünüzü hemen almak için aşağıdaki bağlantıya tıklayın.

Ödülünüzü bugün almazsanız hakkınızı kaybedeceksiniz. İşlemi tamamlamak için hesap şifrenizi ve kişisel bilgilerinizi girmeniz gerekmektedir.

Şüpheli bağlantı: https://odul-dogrula.example.invalid

Şüpheli özellikler:

Gerçekçi olmayan ödül vaadi
