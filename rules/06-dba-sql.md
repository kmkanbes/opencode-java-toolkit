# Veritabanı yönetimi ve SQL

Önce ürün, sürüm, şema, iş yükü ve beklenen sonuç düzeyini belirle. PostgreSQL ile Sybase ASE için kilit, plan, DDL ve sayfalama davranışlarını ayrı doğrula.

## Veri modeli

- D01 • Her tablonun bir satırının anlamını tanımla. PK, iş anahtarı, UNIQUE, NOT NULL, CHECK ve FK kısıtlarını iş kuralına göre seç. Eşzamanlı eklemelerde yalnızca uygulamanın önce sorgulamasına güvenme.
- D02 • İlişkili kolonların veri tiplerini uyumlu seç. Tutar hassasiyeti, ölçek, zaman dilimi, NULL ve silme davranışını açıkça tanımla.
- D03 • Şema değişikliğinden önce tablo boyutu, kilit süresi, log büyümesi, disk alanı, replikasyon ve eski uygulama sürümüyle uyumu değerlendir.

## JOIN ve sorgu doğruluğu

- D04 • Sonuçta tek satırın neyi temsil ettiğini yaz. Bağlantıyı PK/FK, UNIQUE, veri modeli veya doğrulanmış mevcut sorgudan çıkar. Bileşik anahtarda kurum gibi kapsam kolonlarını atlama.
- D05 • Yalnız eşleşenler için INNER JOIN, soldaki tüm kayıtlar için LEFT JOIN kullan. Sağ tabloyu eşleştirirken uygulanan koşulu ON içinde tut. Sonucun tamamına uygulanan filtreyi WHERE içinde değerlendir.
- D06 • Sadece varlık kontrolünde EXISTS, yoklukta NOT EXISTS seçeneğini değerlendir. NULL içerebilen bir alt sorguda NOT IN davranışını kontrol et.
- D07 • Bir hesabın 2 ödemesi ve 3 hareketi varsa iki çocuk tabloyu doğrudan bağlamak 6 satır üretebilir. Hesap başına toplam isteniyorsa her çocuk tabloyu önce doğru anahtar düzeyinde grupla. DISTINCT ile hatayı gizleme.
- D08 • Gereken kolonları seç, değerleri parametreyle bağla. Tarih aralığında başlangıcı dahil, sonraki sınırı hariç tut. Sayfalamada eşit değerleri ayıran benzersiz bir sıralama anahtarı ekle.

## Plan ve indeks

- D09 • Tahmini ve gerçek satır sayılarını, tekrar sayısını, mantıksal okumaları, sıralamayı ve diske taşmayı incele. Tam taramayı tek başına sorun sayma.
- D10 • İndeks önerisini gerçek filtreler, JOIN, sıralama ve veri dağılımıyla gerekçelendir. Mevcut indekslerle örtüşmeyi, yazma maliyetini ve disk etkisini göster.
- D11 • İndeksli kolon üzerinde fonksiyon veya örtük dönüşüm varsa planı karşılaştır. N+1 sorguları toplu sorguyla karşılaştırırken taşınan satır sayısını da ölç.
- D12 • PostgreSQL EXPLAIN ANALYZE sorguyu çalıştırır. Değiştirici sorguları incelemek için önce çalıştırmayan planı seç. Gerçek ölçümü yetkili ve izole test ortamında yap.

## İşletim ve süreklilik

- D13 • Transaction’ı kısa tut, çoklu kayıtları tutarlı sırada kilitle. Kayıp güncelleme riskinde sürüm kontrolü, atomik UPDATE veya uygun kilidi değerlendir. İzolasyonu tutarlılık gereksinimine göre seç.
- D14 • Bloklayan oturumu, bekleyenleri ve en eski açık transaction’ı belirle. Oturum sonlandırmadan önce geri alma süresini ve etkilenen iş akışını değerlendir.
- D15 • Büyük değişiklikleri gerekiyorsa yeniden başlatılabilir partilere böl. Önce uyumlu şemayı ekle, veriyi taşı ve doğrula, eski alanı bağımlılıklar kalkınca kaldır.
- D16 • Kabul edilebilir veri kaybını (RPO) ve geri dönüş süresini (RTO) tanımla. Yedekleri izole ortamda geri yükleyerek süreyi ve veri bütünlüğünü doğrula.
- D17 • Varsayılan inceleme çıktısı öneri ve SQL taslağıdır. Üretim DDL/DML, bakım ve oturum sonlandırma işlemlerini kendiliğinden çalıştırma.

**Rapor** — Beklenen satır düzeyi, JOIN yolu, sorgu, plan bulgusu, öneri, yazma maliyeti, doğrulama ve geri dönüş. Ölçülmemiş değerleri belirt.

[PostgreSQL EXPLAIN](https://www.postgresql.org/docs/current/sql-explain.html) · [Kilit ve deadlock](https://www.postgresql.org/docs/current/explicit-locking.html)
