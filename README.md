# YZP105 Quiz – Yapay Zekâ ile Spam E-posta Tespiti ve Karar Verme Sistemi

## Proje Hakkında
Bu proje, yapay zekâ destekli bir spam e-posta tespit sisteminin nasıl çalıştığını ve nasıl karar verdiğini incelemek amacıyla hazırlanmıştır.

Günümüzde e-posta yoluyla çok sayıda reklam, dolandırıcılık girişimi ve istenmeyen mesaj gönderilmektedir. Spam tespit sistemleri, bu mesajları normal e-postalardan ayırarak kullanıcıların daha güvenli bir e-posta deneyimi yaşamasına yardımcı olur.

## Projenin Amacı
Projenin temel amacı, yapay zekânın spam tespitinde nasıl kullanılabileceğini anlamak ve doğru karar vermenin önemini incelemektir. Ayrıca yanlış sınıflandırmaların nedenlerini değerlendirmek ve insan kontrolünün rolünü açıklamak hedeflenmiştir.

## Sistemin Amacı
Sistem, üniversitede e-postaları inceleyerek istenmeyen (spam) olanları tespit etmeyi ve kullanıcıları bunlardan korumayı amaçlar.

## Girdiler ve Çıktılar
- **Girdiler:** Gönderen adresi, konu başlığı, e-posta metni, bağlantılar ve ekler.
- **Çıktılar:** Spam skoru (%0–100) ve karar: spam klasörü, insan kontrolü veya gelen kutusu.

## Hatalı Karar Durumları
- **Yanlış pozitif:** Normal e-postanın spam olarak işaretlenmesidir. 160 normal e-postanın 16'sında (%10) görülmüştür. Önemli bir duyuru gözden kaçabilir.
- **Yanlış negatif:** Spam e-postanın işaretlenmemesidir. 40 spam e-postanın 10'unda (%25) görülmüştür. Kullanıcı zararlı bir bağlantıya tıklayabilir.

## Çalışmada Yapılanlar
- Spam ve normal e-postalara ait veriler incelenmiştir.
- Sistemin başarı ve hata durumları açıklanmıştır.
- Dört farklı olasılık hesabı yapılmıştır.
- Üç farklı karar aralığı belirlenmiş ve beş e-postanın spam skoru değerlendirilmiştir.
- İki farklı yapay zekâ promptu hazırlanmış ve üç kurgusal e-posta üzerinde karşılaştırılmıştır.
- Yapay zekânın hata yapma ihtimali ve insan kontrolünün önemi değerlendirilmiştir.

## Dosya İçerikleri

| Dosya | Açıklama |
|---|---|
| [hesaplamalar.md](hesaplamalar.md) | Veriler ve olasılık hesaplamaları |
| [karar_kurallari.md](karar_kurallari.md) | Karar aralıkları ve sınıflandırmalar |
| [prompt_deneyleri.md](prompt_deneyleri.md) | Temel ve geliştirilmiş prompt denemeleri |
| [sonuc.md](sonuc.md) | Yapay zekâ, hata payı ve insan kontrolü değerlendirmesi |

## Kullanılan Yöntem
Verilen sayısal verilerle olasılık hesaplamaları yapılmış, ardından spam skorları üç karar kategorisine ayrılmıştır. Son aşamada üretken yapay zekâ için iki prompt hazırlanmış ve kurgusal e-posta örnekleri üzerinden karşılaştırma yapılmıştır.

## Genel Değerlendirme
Bu proje, spam tespitinin bir mesajı yalnızca spam veya normal olarak işaretlemekten ibaret olmadığını göstermiştir. Doğru karar için olasılıklar, spam skorları, e-posta içeriği ve insan kontrolü birlikte değerlendirilmelidir.
