# Performans ve kilitlenme önleme

Kapsam — Yavaşlık, yanıt vermeme, thread veya bağlantı havuzu tükenmesi ve deadlock.

## Beklemeyi sınırla

- P01 • İstek için uçtan uca süre bütçesi belirle. Bağlantı edinme, ağ bağlantısı, yanıt, SQL ve kilit beklemelerini kalan süreyle uyumlu sınırla.
- P02 • Timeout sonrası alttaki sorgunun veya görevin gerçekten durup durmadığını kontrol et. Kaynakları serbest bırak. InterruptedException üst katmana aktarılamıyorsa kesme durumunu geri yükleyip işi güvenli sonlandır.
- P03 • Kuyruk ve eşzamanlı iş sayısını sınırla. Kapasite dolduğunda geri basınç, kontrollü ret veya erteleme uygula. Sessiz görev kaybını önle.
- P04 • Aynı sınırlı havuzda çalışan bütün görevlerin o havuza gönderdikleri alt işleri beklemesine engel ol. CPU yoğun işlerle yavaş I/O işlerini ölçüme göre ayır.
- P05 • Virtual thread kullanırken DB bağlantılarını ve dış servis eşzamanlılığını ayrıca sınırla. Tüm uygulama kopyalarının toplam bağlantı bütçesini hesapla.

## Kilit ve transaction

- P06 • Birden çok kilidi veya kaydı tüm akışlarda aynı sırayla edin. Transferde önce küçük hesap kimliğini, sonra büyüğünü kilitlemek buna örnektir.
- P07 • Kritik bölgeyi kısa tut. Kilit altında uzak servis, dosya işlemi, sleep veya başka bir görevin sonucunu bekleme. Açıkça alınan Java kilidini finally içinde bırak.
- P08 • Transaction içinde dış sistem beklemelerini mümkünse ayır. Atomiklik gerekiyorsa önce tutarlılık ve telafi tasarımını belirle.
- P09 • Geçici hatalarda yalnızca güvenle tekrarlanabilen işlemleri sınırlı sayıda, artan bekleme ve rastgele sapmayla tekrarla. Birden çok katmanda çarpan etkisi yaratma.

## Uygulama yanıt vermiyorsa

| Belirti | İlk kontrol |
|---|---|
| CPU yüksek, ilerleme düşük | JFR CPU örnekleri, yoğun döngü, GC ve tekrar denemeler |
| CPU düşük, istekler birikiyor | Aralıklı thread dökümleri, beklenen kilit, I/O ve pool kuyrukları |
| Bağlantı bekleyenler artıyor | Uzun transaction, bloklayan oturum, sızıntı ve sorgu süresi |
| Yük düştüğü halde toparlanmıyor | Bekleyen görevler, iptal edilmeyen işler ve tekrar trafiği |

- P10 • Birden çok zaman noktasında aynı bekleme zincirini izle. Tek bir WAITING kaydını deadlock kanıtı sayma.
- P11 • Değişiklik öncesi ve sonrası aynı yükte işlem/s, p95, p99, hata oranı ve kuyruk derinliğini karşılaştır. Başarısız istekleri ölçüme dahil et.

**Kontrol** — Test ortamında bağımlı servisi yavaşlat. Bekleyen iş sayısı sınırlı kalmalı ve bağımlılık düzeldiğinde sistem yeniden başlatmadan toparlanmalı.

[Java ThreadPoolExecutor](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/ThreadPoolExecutor.html) · [PostgreSQL kilitler](https://www.postgresql.org/docs/current/explicit-locking.html)
