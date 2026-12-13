# E-Haciz • Referans proje

Temsili örnek. İş bilgisayarında kök dizini ve aşağıdaki yolları gerçek projeye göre düzelt. Sürümleri ve uygulama kalıplarını kaynak dosyalardan doğrula.

## Kaynak ve kapsam

- Referans kökü (örnek) — D:/projects/e-haciz
- Modül — tek modül varsayılmıştır. Çok modüllü projede ilgili modülün dizinini belirt.
- Amaç — yeni bir Java servisi için Gradle yapılandırmasını, paket düzenini ve örnek bir işlem akışını temel al.
- Kaynağı yalnızca oku. Değişiklikleri kullanıcının belirttiği hedef projede yap.

## Nereden örnek alınır?

Yollar referans köküne göredir. Aşağıdaki Java dosyaları için örnek taban dizin `src/main/java/tr/gov/kurum/ehaciz/` şeklindedir.

| İhtiyaç | Örnek yol | Kontrol edilecek bilgi |
|---|---|---|
| Derleme | settings.gradle, build.gradle | Modüller, Java sürümü, eklentiler, bağımlılıklar ve sürüm yönetimi |
| Uygulama girişi | EhacizApplication.java | Ana paket ve başlatma biçimi |
| REST | controller/HacizController.java | İstek doğrulama, DTO, yanıt ve hata sözleşmesi |
| İş mantığı | service/HacizService.java | Bağımlılıkların verilmesi, transaction sınırı ve hata aktarımı |
| Veri erişimi | repository/HacizRepository.java | Sorgu ve dönüş tipi |
| Mesajlaşma | messaging/HacizConsumer.java | Yalnız Kafka istenirse dinleyici, tekrar işleme ve hata yönetimi |
| Test | src/test/java/tr/gov/kurum/ehaciz/service/HacizServiceTest.java | Kökten itibaren test yolu, test kütüphanesi ve örnek senaryo |

## Yeni proje üretirken

1. Önce Gradle dosyalarını ve yalnızca istenen özelliğe ait örnek akışı incele. Sürümler başka bir dosyada tanımlıysa ilgili tanımı takip et. Kaynağa erişemiyorsan hangi dosyaların gerektiğini söyle.
2. İstenen işlev için kullanılan kütüphaneleri ve sürüm yönetimini koru. Gereksiz modülleri taşıma. Doğrulanan kalıpları ve yeni önerileri ayrı belirt.
3. Hedef proje adı ve temel paketle iskeleti oluştur. E-Haciz iş kurallarını, gerçek adresleri, kimlik bilgilerini, konu ve tablo adlarını taşıma.
4. Hedefte derleme ve test sonucunu bildir. Çalıştıramadıysan eksik doğrulamayı açıkça yaz.
