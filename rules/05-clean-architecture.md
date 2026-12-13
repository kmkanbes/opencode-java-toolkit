# Clean Architecture

Ana kural — Kaynak kod bağımlılıkları iş kurallarına doğru yönelsin. Çalışma anında dış servisi çağıran akışta bile iç katman dış uygulama sınıfını tanımamalı.

## Sorumluluklar

| Bölüm | İçerik | Örnek |
|---|---|---|
| Domain | İş kavramı, değişmezler ve hesaplama | Ürün, miktar, stok ayırma kuralı |
| Application | Kullanım senaryosu ve ihtiyaç duyduğu portlar | StokAyir, UrunDeposu |
| Giriş adaptörü | HTTP, mesaj veya batch girdisini komuta dönüştürme | StokAyirmaController |
| Çıkış adaptörü | Veritabanı veya uzak servis bağlantısı | JdbcUrunDeposu |
| Yapılandırma | Somut nesnelerin birbirine bağlanması | Spring bean tanımları |

## Bağımlılık ve veri sınırları

- C01 • Domain kuralı HTTP, Kafka, JDBC veya Spring olmadan çalışabilsin. İş kararını controller, SQL eşleyicisi veya listener içinde tekrar etme.
- C02 • Kullanım senaryosunu iş fiiliyle adlandır. Girdi, çıktı, hata ve tutarlılık sınırını belirt. Aynı işlem REST ve Kafka üzerinden geliyorsa iş mantığını ortak senaryoda tut.
- C03 • Dış kaynağa ihtiyaç duyan iç katman, ihtiyacını dar bir arayüzle tanımlasın. SQL, JDBC ve HTTP ayrıntılarını adaptörde tut.
- C04 • API DTO, persistence entity ve domain nesnesinin farklı değişim sebepleri varsa sınırda dönüştür. İç katmana HTTP yanıtı, ResultSet veya tembel yüklenen proxy taşıma.
- C05 • Transaction kapsamını kullanım senaryosunun tutarlılık gereksinimi belirlesin. Teknik uygulamayı projenin transaction altyapısıyla bağla. Dış çağrının yerel rollback ile geri alınacağını varsayma.
- C06 • Basit salt okunur sorgularda uygun bir okuma modeli kullan. Yalnızca katman sayısını artırmak için boş servisler, arayüzler veya eşleyiciler üretme.
- C07 • Mevcut projede değişikliği ilgili akışla sınırla. Yeni bir modül düzenine geçiş gerekiyorsa gerekçe, etki ve geçiş adımlarını ayrıca sun.

## Örnek akış

StokAyirmaController isteği StokAyirmaKomutu nesnesine çevirir. StokAyir, UrunDeposu portuyla ürünü yükler. Ürün stok ayırma kuralını uygular. JdbcUrunDeposu portu uygular ve kayıt işlemini gerçekleştirir. Böylece StokAyir yalnızca UrunDeposu arayüzüne bağımlıdır.

**Kontrol** — StokAyir testinde gerçek veritabanı yerine bellek içi UrunDeposu kullan. Adaptörün gerçek SQL ve eşlemelerini ayrı entegrasyon testinde doğrula.

[Robert C. Martin, The Clean Architecture](https://blog.cleancoder.com/uncle-bob/2012/08/13/the-clean-architecture.html)
