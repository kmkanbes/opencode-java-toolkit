# Java uygulama mimarisi

Kapsam — Java ve Gradle tabanlı servisler. Bunlar kıdemli Java geliştiricileri için derlenmiş önerilerdir. Java Champions topluluğunun resmî standardı değildir.

## Modül sınırları

- J01 • Değişiklikten önce ilgili build.gradle veya build.gradle.kts dosyasını, sürüm kataloğunu ve çalışan bir örnek akışı incele. Hedef JDK ile uyumlu API kullan.
- J02 • Birlikte değişen işlevleri aynı iş modülünde tut. Modüller birbirlerinin yayımlanmış API’lerini kullansın. Başka modülün iç repository sınıfına doğrudan bağlanma.
- J03 • Döngüsel bağımlılık oluştuğunda sorumlulukları yeniden ayır. Her iki modülü geniş bir ortak pakete taşımadan önce ortak kavramın sahibini belirle.
- J04 • Yeni bir bağımlılık eklemeden önce mevcut kütüphaneleri kontrol et. Yeni framework veya mikroservis önerisine somut gereksinim ve işletim maliyeti ekle.

## Kod ve sözleşmeler

- J05 • Controller girdiyi doğrulasın ve yanıtı dönüştürsün. İş akışını uygulama servisi yönetsin. Kalıcı veri erişimini ilgili adaptörde tut.
- J06 • Zorunlu bağımlılıkları constructor ile al. Paylaşılan servislerde isteğe özgü değişkenleri alan olarak saklama.
- J07 • Metot adında amacı belirt. Erken dönüşlerle iç içe koşulları azalt. Döngünün her adımında ağ veya SQL çağrısı varsa toplu işlem seçeneğini değerlendir.
- J08 • Null olabilen değerlerin anlamını sözleşmede tanımla. Zorunlu değerleri girişte doğrula. Boş sonuç ile hata durumunu ayır.
- J09 • Para hesabında tutar, para birimi, ölçek ve yuvarlama kuralını birlikte tanımla. İş kuralı gerektirmedikçe ara adımlarda yuvarlama yapma.

## Hata ve işlem sınırı

- J10 • Hatayı anlamlı yanıta çevirebilen controller, merkezi hata işleyici veya ana iş katmanında karşıla. Alt katmanda yalnızca anlamlı dönüşüm gerekiyorsa yakala. Checked exception için özgül throws imzası kullan ve asıl nedeni koru.
- J11 • Transaction içindeki hatayı yakalayıp başarı dönme. Spring’de checked exception için varsayılan rollback bekleme. Gerekli durumda rollbackFor veya projenin eşdeğer politikasını tanımla ve gerçek veriyle entegrasyon testinde doğrula.
- J12 • Aynı hatayı her katmanda loglama. Tek noktada işlem kimliği ve güvenli hata koduyla kaydet.

**Kontrol** — İki kaydın birlikte yazıldığı akışta ikinci yazmayı başarısız kıl. İlk kaydın kalıp kalmadığını iş kuralına göre doğrula.

[Spring işlem geri alma kuralları](https://docs.spring.io/spring-framework/reference/data-access/transaction/declarative/rolling-back.html)
