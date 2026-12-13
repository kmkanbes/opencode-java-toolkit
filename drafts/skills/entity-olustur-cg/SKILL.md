---
name: entity-olustur-cg
description: Harici generator ile Entity üretimi için henüz etkin olmayan taslak.
---

# Taslak — generator henüz yok

Bu taslak çağrılırsa üretim yapma. Generator entegrasyonunun hazır olmadığını bildir. Dosya yazma ve başka bir Skill'e geçme.

## İleride uygulanacak sözleşme

- Önerilen çağrı — `/entity-olustur-cg <ddl-dosyası> <hedef-paket-dizini>`
- Girdi — SQL dosyasının yolu, hedef dizin ve önceden belirlenen biçim tercihleri.
- Generator sorumluluğu — DDL ayrıştırma, SQL ve Java tiplerini eşleme, PK kontrolü, isim çakışmalarını saptama ve mevcut dosyaları koruyarak Java dosyalarını yazma.
- Skill sorumluluğu — yolları doğrulama, generator çağrısı ve sonuç özeti. DDL'in tamamını sohbete taşıma.
- Çıktı — tablo ve Entity sayıları, anahtar sınıfları, atlanan tablolar ile hata nedenleri.
- Kabul testi — araçsız sürümün örnek DDL'i ile aynı dosya isimlerini ve aynı atlama nedenlerini doğrula. Tekrar çalıştırmada mevcut dosyalara dokunma.

Çağrı yöntemi ve yapılandırma biçimi generator geliştirilirken kararlaştırılacak. Bu taslağın etkin bir komutu yoktur.
