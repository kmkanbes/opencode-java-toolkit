# Clean Architecture

Ana kural — Kaynak kod bağımlılıkları iş kurallarına doğru yönelsin. Çalışma anında dış servisi çağıran akışta bile iç katman dış uygulama sınıfını tanımamalı.

## Sorumluluklar

| Bölüm | İçerik | Örnek |
|---|---|---|
| Domain | İş kavramı, değişmezler ve hesaplama | Hesap, Tutar, borç kapama kuralı |
| Application | Kullanım senaryosu ve ihtiyaç duyduğu portlar | TahsilatYap, HesapDeposu |
| Giriş adaptörü | HTTP, mesaj veya batch girdisini komuta dönüştürme | TahsilatController |
| Çıkış adaptörü | Veritabanı, CORBA veya uzak servis bağlantısı | DalHesapDeposu |
| Yapılandırma | Somut nesnelerin birbirine bağlanması | Spring bean tanımları |

## Bağımlılık ve veri sınırları

- C01 • Domain kuralı HTTP, Kafka, JDBC veya Spring olmadan çalışabilsin. İş kararını controller, SQL eşleyicisi veya listener içinde tekrar etme.
- C02 • Kullanım senaryosunu iş fiiliyle adlandır. Girdi, çıktı, hata ve tutarlılık sınırını belirt. Aynı işlem REST ve Kafka üzerinden geliyorsa iş mantığını ortak senaryoda tut.
- C03 • Dış kaynağa ihtiyaç duyan iç katman, ihtiyacını dar bir arayüzle tanımlasın. SQL, DALWrapper Selector ve CORBA ayrıntılarını adaptörde tut.
- C04 • API DTO, persistence entity ve domain nesnesinin farklı değişim sebepleri varsa sınırda dönüştür. İç katmana HTTP yanıtı, ResultSet veya tembel yüklenen proxy taşıma.
- C05 • Transaction kapsamını kullanım senaryosunun tutarlılık gereksinimi belirlesin. Teknik uygulamayı projenin transaction altyapısıyla bağla. Dış çağrının yerel rollback ile geri alınacağını varsayma.
- C06 • Basit salt okunur sorgularda uygun bir okuma modeli kullan. Yalnızca katman sayısını artırmak için boş servisler, arayüzler veya eşleyiciler üretme.
- C07 • Mevcut projede değişikliği ilgili akışla sınırla. Yeni bir modül düzenine geçiş gerekiyorsa gerekçe, etki ve geçiş adımlarını ayrıca sun.

## Örnek akış

TahsilatController isteği TahsilatKomutu nesnesine çevirir. TahsilatYap, HesapDeposu portuyla hesabı yükler. Hesap ödeme kuralını uygular. DalHesapDeposu portu uygular ve kayıt işlemini gerçekleştirir. Böylece TahsilatYap yalnızca HesapDeposu arayüzüne bağımlıdır.

**Kontrol** — TahsilatYap testinde gerçek veritabanı yerine bellek içi HesapDeposu kullan. Adaptörün gerçek SQL ve eşlemelerini ayrı entegrasyon testinde doğrula.

[Robert C. Martin, The Clean Architecture](https://blog.cleancoder.com/uncle-bob/2012/08/13/the-clean-architecture.html)
