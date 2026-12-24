# Spam E-posta Tespit Sistemi – Hesaplamalar

## 1. Kullanılan Veriler

| E-posta türü | Spam işaretlenen | Spam işaretlenmeyen | Toplam |
|---|---:|---:|---:|
| Gerçek spam | 30 | 10 | 40 |
| Normal e-posta | 16 | 144 | 160 |
| **Toplam** | **46** | **154** | **200** |

- 40 spam e-postanın 30'u doğru tespit edilmiş, 10'u kaçırılmıştır (yanlış negatif).
- 160 normal e-postanın 144'ü doğru bırakılmış, 16'sı yanlışlıkla spam işaretlenmiştir (yanlış pozitif).

## 2. Olasılık Hesaplamaları

### 2.1. Rastgele seçilen bir e-postanın spam olma olasılığı
P(Spam) = Gerçek spam sayısı / Toplam e-posta sayısı

P(Spam) = 40 / 200 = 0,20 = **%20**

### 2.2. Gerçek bir spam e-postanın spam olarak işaretlenme olasılığı
P(İşaretlenme | Spam) = Doğru tespit edilen spam / Gerçek spam sayısı

P(İşaretlenme | Spam) = 30 / 40 = 0,75 = **%75**

### 2.3. Normal bir e-postanın yanlışlıkla spam işaretlenme olasılığı
P(İşaretlenme | Normal) = Yanlış işaretlenen e-posta / Normal e-posta sayısı

P(İşaretlenme | Normal) = 16 / 160 = 0,10 = **%10**

### 2.4. Spam işaretlenen bir e-postanın gerçekten spam olma olasılığı
P(Spam | İşaretlenme) = Doğru tespit edilen spam / İşaretlenen toplam e-posta

P(Spam | İşaretlenme) = 30 / 46 ≈ 0,6522 ≈ **%65,22**

## 3. Özet

| Hesaplama | Sonuç |
|---|---:|
| E-postanın spam olma olasılığı | %20 |
| Spam e-postanın tespit edilme olasılığı | %75 |
| Normal e-postanın yanlışlıkla işaretlenme olasılığı | %10 |
| İşaretlenen e-postanın gerçekten spam olma olasılığı | %65,22 |

## 4. Genel Yorum
Sistem gerçek spam e-postaların %75'ini tespit ederken %25'ini kaçırmaktadır. Normal e-postaların %10'u da yanlışlıkla spam işaretlenmektedir.

Özellikle son sonuç önemlidir: Spam olarak işaretlenen her üç e-postadan yaklaşık biri aslında spam değildir. Bu nedenle sistemin kararları kesin kabul edilmemeli, gerektiğinde insan tarafından kontrol edilmelidir.
