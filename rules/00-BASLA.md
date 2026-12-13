# Java projeleri için seçilebilir kurallar

Her dosya bağımsızdır. Bunlar isteğe bağlı başvuru metinleridir. Mevcut agent profilini değiştirmezler. Kodlar yalnızca kural seçimini kolaylaştırır.

- [Java uygulama mimarisi](01-java-mimari.md)
- [Uygulama güvenliği](02-uygulama-guvenligi.md)
- [JVM ve uygulama belleği](03-jvm-bellek.md)
- [Performans ve kilitlenme önleme](04-performans-kilitlenme.md)
- [Clean Architecture](05-clean-architecture.md)
- [Veritabanı yönetimi ve SQL](06-dba-sql.md)
- [Ek notlar • Test, mesajlaşma ve gözlemlenebilirlik](07-ek-notlar.md)

## OpenCode’da kullanım

1. İstediğin dosyaları projede docs/kurallar altına koy. Klasör adı isteğe bağlıdır.
2. Sürekli uygulanacak birkaç maddeyi doğrudan kendi agent profiline kopyala. Kodunu tek başına kopyalarsan model içeriğini bilemez.
3. Diğerlerini gerektiğinde dosya yoluyla çağır. Örneğin OpenCode’da @ ile dosyayı seçip aşağıdaki isteği yaz.

> @docs/kurallar/04-performans-kilitlenme.md kurallarını kullanarak ödeme akışını incele. Önce bağlantı bekleme ve kilit sırasına bak. Kodu değiştirme. Her bulgu için dosya, metot, kanıt ve doğrulama testi ver.

## Hızlı seçim

| Durum | Başlangıç maddeleri |
|---|---|
| Java Developer profili | J05–J08, J10–J12 |
| Yeni servis tasarımı | J01–J04, C01–C05 |
| Yetki ve veri kapsamı | G01–G06, G11 |
| Belleği artan rapor | B02, B04–B07, B10–B12 |
| Uygulama yanıt vermiyor | P01–P08, P10, D14 |
| SQL sonucunda tutar fazla | D04–D07 |
| Kafka mesajı tekrar geliyor | E04–E06, E09 |

**Uyarlama notu** — Projenin gerçek sürümlerini ve yerel kurallarını önce kontrol et. Ölçmeden JVM, havuz veya indeks ayarlarını değiştirme. Bir kural mevcut tasarımla çelişirse etkilenen davranışı ve önerilen istisnayı yaz.
