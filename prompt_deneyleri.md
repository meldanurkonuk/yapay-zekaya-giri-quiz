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
Konu başlığı: Şüpheli, yanıltıcı veya aşırı dikkat çekici ifadeler bulunup bulunmadığını değerlendir.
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

Deneyde üç farklı özellikte e-posta hazırlanmıştır.

E-posta 1: Açıkça Spam Olan E-posta

Gönderen: odul-kazandin@example.invalid

Konu: TEBRİKLER! Büyük ödülü kazandınız!

İçerik:

Tebrikler! Yapılan çekilişte büyük ödülü kazandınız. Ödülünüzü hemen almak için aşağıdaki bağlantıya tıklayın.

Ödülünüzü bugün almazsanız hakkınızı kaybedeceksiniz. İşlemi tamamlamak için hesap şifrenizi ve kişisel bilgilerinizi girmeniz gerekmektedir.

Şüpheli özellikler:

Gerçekçi olmayan ödül vaadi.
Acil işlem yaptırmaya çalışma.
Şifre ve kişisel bilgi isteme.
Şüpheli bağlantıya yönlendirme.
E-posta 2: Normal ve Güvenilir Görünen E-posta

Gönderen: ogrenci-isleri@universite.example

Konu: YZP105 Dersi Ödev Teslim Hatırlatması

İçerik:

Merhaba,

YZP105 dersi kapsamında hazırlanan quiz ödevinin teslim tarihinin yaklaştığını hatırlatmak isteriz.

Ödev dosyalarınızı ders kapsamında belirtilen GitHub deposuna yükleyerek teslim işleminizi tamamlayabilirsiniz.

Çalışmalarınızda başarılar dileriz.

Şüpheli özellikler:

Belirgin bir şüpheli özellik bulunmamaktadır.
Mesajın amacı açıktır.
Şifre veya kişisel bilgi talep edilmemektedir.
İçerik bilgilendirme amaçlıdır.
E-posta 3: Spam Olup Olmadığı Belirsiz E-posta

Gönderen: bildirim@hesap-guvenlik.example

Konu: Hesabınız için güvenlik kontrolü

İçerik:

Merhaba,

Hesabınızda olağan dışı bir işlem tespit edildi. Hesabınızın güvenliğini sağlamak için güvenlik kontrolünü tamamlamanız önerilmektedir.

İşlemi tamamlamak için aşağıdaki bağlantıyı ziyaret edebilirsiniz.

Hesabınızın korunması için işlemi mümkün olan en kısa sürede gerçekleştirmeniz önemlidir.

Şüpheli özellikler:

Güvenlik uyarısı verilmesi.
Acil işlem yapmaya yönlendirme.
Bağlantı üzerinden işlem istenmesi.
Ancak doğrudan şifre veya kişisel bilgi talep edilmemesi.

Bu örnekte gönderenin gerçekliği ve bağlantının güvenilirliği yalnızca metne bakılarak doğrulanamamaktadır.

5. Üç E-postanın İki Prompt ile Değerlendirilmesi

Aşağıdaki sonuçlar, hazırlanan promptların beklenen değerlendirme çıktılarıdır. Gerçek bir yapay zekâ aracında yapılan canlı test sonuçları olarak düşünülmemelidir.

E-posta örneği	Temel prompt sonucu	Geliştirilmiş prompt sonucu	Sonuçların karşılaştırılması
E-posta 1 – Ödül mesajı	Spam	Spam – %99	İki prompt da spam olduğunu belirler. Geliştirilmiş prompt şifre talebi, ödül vaadi ve aciliyet ifadelerini ayrı ayrı değerlendirir.
E-posta 2 – Üniversite duyurusu	Normal	Normal – %5	İki prompt da normal sonucuna ulaşır. Geliştirilmiş prompt gönderen ve içerik özelliklerini de inceler.
E-posta 3 – Güvenlik uyarısı	Spam	Şüpheli / İnsan kontrolü – %55	Temel prompt acil işlem ifadesi nedeniyle spam diyebilir. Geliştirilmiş prompt ise kesin karar vermek için yeterli bilgi olmadığını belirtir.
6. Prompt Sonuçlarının Karşılaştırılması
Temel Promptun Özellikleri

Temel prompt kısa ve anlaşılırdır. E-postanın genel içeriğine bakarak bir karar vermeye çalışır.

Ancak bazı durumlarda yeterli bilgi sunmayabilir. Örneğin gerçek bir güvenlik uyarısı ile sahte bir güvenlik uyarısını ayırt etmekte zorlanabilir.

Geliştirilmiş Promptun Özellikleri

Geliştirilmiş prompt daha ayrıntılı bir değerlendirme yapar.

Gönderen adresini, konu başlığını, e-posta içeriğini, şüpheli bağlantıları, acil işlem ifadelerini ve kişisel bilgi taleplerini birlikte inceler.

Ayrıca kararsız kaldığı durumlarda doğrudan spam veya normal demek yerine insan kontrolü önerebilir.

7. Hangi Prompt Daha Başarılıdır?

Bence geliştirilmiş prompt daha başarılıdır.

Bunun en önemli nedeni, e-postaları değerlendirirken birden fazla özelliği dikkate almasıdır. Temel prompt yalnızca genel içeriğe odaklandığı için bazı önemli ayrıntıları gözden kaçırabilir.

Örneğin üçüncü e-postada temel prompt spam kararı verirken geliştirilmiş prompt daha dikkatli davranarak insan kontrolü önermektedir.

Bu yaklaşım yanlış karar verme ihtimalini azaltmaya yardımcı olabilir.

Ancak geliştirilmiş promptun da her zaman doğru sonuç vereceği söylenemez. Çünkü sahte gönderen adresleri ve zararlı bağlantılar yalnızca metin üzerinden kesin olarak doğrulanamaz.

8. Genel Değerlendirme

Bu deney sonucunda promptun nasıl yazıldığının yapay zekânın değerlendirmesini etkilediği görülmüştür.

Daha ayrıntılı ve açık talimatlar verilmesi, yapay zekânın daha kapsamlı bir inceleme yapmasına yardımcı olmaktadır.

Bununla birlikte son kararın yalnızca yapay zekâya bırakılmaması gerektiği düşünülmektedir. Özellikle şüpheli e-postaların insan tarafından incelenmesi daha güvenli bir yaklaşım olacaktır.
