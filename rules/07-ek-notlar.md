# Ek notlar • Test, mesajlaşma ve gözlemlenebilirlik

Bu öneriler özellikle birden fazla servis, Kafka veya zamanlanmış görev kullanan projelere yöneliktir.

## Test

- E01 • Her kritik iş kuralına bir başarılı, bir sınır ve bir başarısız senaryo bağla. Çalıştırılmayan testleri ayrı listele.
- E02 • Eşzamanlılık testinde iki işin aynı kaydı hedeflemesini bariyerle koordine et. Sonucu rastgele bekleme sürelerine bağlama.
- E03 • SQL, transaction ve kilit davranışını hedef veritabanı sürümüyle uyumlu entegrasyon ortamında doğrula.

## Mesajlaşma

- E04 • Aynı mesaj ikinci kez geldiğinde iş etkisinin tekrarlanıp tekrarlanmayacağını tanımla. Gerekirse mesaj kimliğini tüketici kapsamıyla benzersiz yap. Inbox kaydı ile yerel iş değişikliğini aynı transaction içinde tut.
- E05 • Yerel kayıt ve mesaj yayınlama arasında kayıp riski varsa transactional outbox değerlendir. Yayın başarılı olup durum güncellemesi başarısız olduğunda tekrarı hesaba kat.
- E06 • Geçici hata ile kalıcı doğrulama hatasını ayır. Retry sınırı, başarısız mesaj kuyruğu, yeniden işleme yetkisi ve denetim kaydını tanımla.

## İşletim

- E07 • İstek ve mesaj akışına takip kimliği taşı. Metrik etiketlerinde tekil işlem veya müşteri kimliği kullanma.
- E08 • Hata oranı, gecikme, tüketici gecikmesi, kuyruktaki en eski işin yaşı ve bağlantı bekleme süresini izle. Alarmı ilgili müdahale adımıyla eşleştir.
- E09 • Kapanışta yeni iş alımını durdur. Devam eden işlemlere sınırlı süre tanı. Başarısız işlemi tamamlandı olarak işaretleme.

**Kontrol** — Testte yerel kayıt tamamlandıktan sonra mesaj onayı öncesinde tüketiciyi durdur. Yeniden teslimde aynı iş etkisinin oluşmadığını doğrula.
