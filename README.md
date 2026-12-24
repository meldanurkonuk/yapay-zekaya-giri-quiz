YZP105 Quiz – Yapay Zekâ ile Spam E-posta Tespiti ve Karar Verme Sistemi
Proje Hakkında

Bu proje, yapay zekâ destekli bir spam e-posta tespit sisteminin nasıl çalıştığını ve nasıl karar verdiğini incelemek amacıyla hazırlanmıştır.

Günümüzde e-posta yoluyla çok sayıda reklam, dolandırıcılık girişimi ve istenmeyen mesaj gönderilmektedir. Spam e-posta tespit sistemleri, bu mesajları normal e-postalardan ayırarak kullanıcıların daha güvenli bir e-posta deneyimi yaşamasına yardımcı olur.

Bu çalışmada, verilen e-posta verileri üzerinden olasılık hesaplamaları yapılmış, spam skorlarına göre karar kuralları oluşturulmuş ve üretken yapay zekâ kullanılarak farklı promptların sonuçları karşılaştırılmıştır.

Projenin Amacı

  
Projenin temel amacı, yapay zekânın spam e-posta tespitinde nasıl kullanılabileceğini anlamak ve doğru karar vermenin önemini incelemektir.

Ayrıca yanlış sınıflandırmaların nedenlerini değerlendirmek ve insan kontrolünün bu sistemlerdeki rolünü açıklamak hedeflenmiştir.
## Sistemin Amacı
Sistem, üniversiteye gelen e-postaları inceleyerek istenmeyen (spam)
olanları tespit etmeyi ve kullanıcıları bunlardan korumayı amaçlar.

## Girdiler ve Çıktılar
**Girdiler:** Gönderen adresi, konu başlığı, e-posta metni,
bağlantılar ve ekler.

**Çıktılar:** Spam skoru (%0–100) ve karar: spam klasörü,
insan kontrolü veya gelen kutusu.

## Hatalı Karar Durumları
- **Yanlış pozitif:** Normal e-postanın spam olarak işaretlenmesidir.
  160 normal e-postanın 16'sında (%10) görülmüştür. Önemli bir
  duyuru gözden kaçabilir.
- **Yanlış negatif:** Spam e-postanın işaretlenmemesidir.
  40 spam e-postanın 10'unda (%25) görülmüştür. Kullanıcı zararlı
  bir bağlantıya tıklayabilir.

Çalışmada Yapılanlar
Spam ve normal e-postalara ait veriler incelenmiştir.
Spam tespit sisteminin başarı ve hata durumları açıklanmıştır.
Dört farklı olasılık hesabı yapılmıştır.
E-postalar için üç farklı karar aralığı belirlenmiştir.
Beş farklı e-postanın spam skorları değerlendirilmiştir.
İki farklı yapay zekâ promptu hazırlanmıştır.
Üç kurgusal e-posta örneği iki prompt ile karşılaştırılmıştır.
Yapay zekânın hata yapma ihtimali ve insan kontrolünün önemi değerlendirilmiştir.
Dosya İçerikleri
Dosya	Açıklama
hesaplamalar.md	Spam tespit sistemine ait veriler ve olasılık hesaplamaları
karar_kurallari.md	Spam skorlarına göre karar aralıkları ve sınıflandırmalar
prompt_deneyleri.md	Temel ve geliştirilmiş promptlarla yapılan değerlendirmeler
sonuc.md	Yapay zekâ, hata payı ve insan kontrolü hakkındaki değerlendirmeler
Kullanılan Yöntem

Çalışmada verilen sayısal veriler kullanılarak matematiksel olasılık hesaplamaları yapılmıştır. Daha sonra belirlenen spam skorları üç farklı karar kategorisine ayrılmıştır.

Son aşamada ise üretken yapay zekânın e-postaları değerlendirmesi için iki farklı prompt hazırlanmış ve kurgusal e-posta örnekleri üzerinden karşılaştırma yapılmıştır.

Genel Değerlendirme

Bu proje sayesinde spam e-posta tespit sistemlerinin yalnızca bir mesajı spam veya normal olarak işaretlemekten ibaret olmadığı görülmüştür.

Doğru karar verebilmek için olasılıkların, spam skorlarının, e-posta içeriğinin ve insan kontrolünün birlikte değerlendirilmesi gerektiği sonucuna ulaşılmıştır.
