# JVM ve uygulama belleği

Amaç — Hedef yükte bellek kullanımının sınırlarını bil ve gereksiz nesne tutmayı azalt. Ölçüm yoksa değişikliği hipotez olarak bildir.

## Bellek bütçesi

- B01 • JDK sürümü, süreç veya container limiti, heap sınırı ve eşzamanlı iş sayısını belirle. Heap yanında metaspace, thread stack, direct buffer, kod önbelleği ve diğer native tüketimi hesaba kat.
- B02 • Büyük işlerin yaklaşık tepe maliyetini eşzamanlı iş sayısı × iş başına tutulan veri ile tahmin et. Kuyruk, cache ve serileştirme kopyalarını ayrıca ekle. Gerçek tüketimi ölç.
- B03 • Sabit bir Xmx yüzdesini her servise uygulama. RSS, GC sonrası canlı veri ve native tüketim için gözlenen tepeye göre pay ayır.

## Veri yaşam süresi

- B04 • Büyük sonuçlarda gereken kolonları seç. Parçalı okuma veya sürücünün desteklediği cursor kullan. Akışın sonunda tüm veriyi tekrar listeye toplama.
- B05 • JPA toplu yazmalarında kontrollü parçalarda flush ve clear seçeneğini değerlendir. clear sonrası nesnelerin ayrıldığını hesaba kat. Transaction bütünlüğünü koru.
- B06 • Dosya, HTTP ve JSON işlemlerinde bütün içeriği aynı anda byte dizisi, metin ve nesne ağacı olarak tutma. Akış kullan ve boyut sınırı koy.
- B07 • Cache için adet veya ağırlık sınırı, geçerlilik süresi ve tahliye davranışı belirle. Kuyruklarda bekleyen büyük görevlerin tuttuğu referansları hesaba kat.
- B08 • Kendi açtığın JDBC ve I/O kaynaklarını try-with-resources ile kapat. Framework tarafından yönetilen kaynağın yaşam döngüsüne uy.
- B09 • Uzun ömürlü static koleksiyon, listener, callback ve ThreadLocal referanslarını incele. Havuz thread’lerinde kendi ThreadLocal değerini finally içinde temizle.

## Teşhis

- B10 • Benzer yük döngülerinde GC sonrası canlı veri, allocation hızı, RSS, GC duraklamaları ve p99 gecikmesini birlikte karşılaştır. Tek bir yüksek heap ölçümünden sızıntı sonucu çıkarma.
- B11 • Canlı veri sürekli artıyorsa JFR ile nesne türlerini ve tutan referansları araştır. Heap sabitken RSS yükseliyorsa native bellek ve thread sayısını incele.
- B12 • Heap dump hassas veri içerebilir ve uygulamayı duraklatabilir. Yetkili ortamda disk alanını, erişimi ve saklama süresini planla. Rutin çözüm olarak System.gc() ekleme.

**Kontrol** — Büyük bir raporu art arda üret. Her turdan sonra açık bağlantıları, cache boyutunu ve benzer GC evrelerindeki canlı veriyi karşılaştır.

[Oracle bellek sızıntısı teşhisi](https://docs.oracle.com/en/java/javase/21/troubleshoot/troubleshooting-memory-leaks.html)
