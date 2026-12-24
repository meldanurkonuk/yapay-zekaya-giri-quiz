# YZP105 Quiz – Yapay Zekâ ile Spam E-posta Tespiti ve Karar Verme Sistemi

## Proje Hakkında
Bu proje, yapay zekâ destekli bir spam e-posta tespit sisteminin nasıl çalıştığını ve nasıl karar verdiğini incelemek amacıyla hazırlanmıştır.

Günümüzde e-posta yoluyla çok sayıda reklam, dolandırıcılık girişimi ve istenmeyen mesaj gönderilmektedir. Spam tespit sistemleri, bu mesajları normal e-postalardan ayırarak kullanıcıların daha güvenli bir e-posta deneyimi yaşamasına yardımcı olur.

## Problem Senaryosu
Bir üniversitede spam e-postaları tespit etmek için yapay zekâ sistemi kullanılmaktadır. Sistem 200 e-posta üzerinde incelenmiştir.

| E-posta türü | Spam işaretlenen | Spam işaretlenmeyen | Toplam |
|---|---:|---:|---:|
| Gerçek spam | 30 | 10 | 40 |
| Normal e-posta | 16 | 144 | 160 |
| **Toplam** | **46** | **154** | **200** |

## Sistemin Amacı
Sistem, üniversitede e-postaları inceleyerek istenmeyen (spam) olanları tespit etmeyi ve kullanıcıları bunlardan korumayı amaçlar.

## Girdiler ve Çıktılar
- **Girdiler:** Gönderen adresi, konu başlığı, e-posta metni, bağlantılar ve ekler.
- **Çıktılar:** Spam skoru (%0–100) ve karar: spam klasörü, insan kontrolü veya gelen kutusu.

## Hatalı Karar Durumları
- **Yanlış pozitif:** Normal e-postanın spam olarak işaretlenmesidir. 160 normal e-postanın 16'sında (%10) görülmüştür. Önemli bir duyuru gözden kaçabilir.
- **Yanlış negatif:** Spam e-postanın işaretlenmemesidir. 40 spam e-postanın 10'unda (%25) görülmüştür. Kullanıcı zararlı bir bağlantıya tıklayabilir.

## Dosya İçerikleri

| Dosya | Açıklama |
|---|---|
| [hesaplamalar.md](hesaplamalar.md) | Olasılık hesaplamaları |
| [karar_kurallari.md](karar_kurallari.md) | Karar aralıkları ve beş e-postaya uygulanması |
| [prompt_deneyleri.md](prompt_deneyleri.md) | Temel ve geliştirilmiş prompt denemeleri |
| [sonuc.md](sonuc.md) | Yapay zekâ, hata payı ve insan kontrolü değerlendirmesi |

## Genel Değerlendirme
Bu proje, spam tespitinin bir mesajı yalnızca spam veya normal olarak işaretlemekten ibaret olmadığını göstermiştir. Doğru karar için olasılıklar, spam skorları, e-posta içeriği ve insan kontrolü birlikte değerlendirilmelidir.
