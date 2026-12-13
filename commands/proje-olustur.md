---
description: Referans projeyi inceleyerek yeni bir Java ve Gradle proje iskeleti oluşturur.
---

Proje adı = $1
Temel Java paketi = $2
Referans adı = $3

1. Proje ve referans adlarında yalnızca harf, rakam, tire ve alt çizgi kabul et. Temel paketin geçerli bir Java paket adı olduğunu kontrol et. Eksik veya geçersiz girdide dosya yazmadan şu kullanımı göster: /proje-olustur siparis-service com.example.siparis stok-servisi
2. Çalışma dizinindeki knowledge/reference-projects/ klasöründen yalnızca referans adıyla eşleşen .md dosyasını oku. Örneğin stok-servisi için knowledge/reference-projects/stok-servisi.md. Belge veya gerekli referans kaynakları yoksa eksik yolu bildir ve dur.
3. Referans projeyi değiştirme. Gradle yapılandırmasını, paket düzenini ve tek bir örnek akışı kaynaklardan doğrula. Doğrulanmayan sürüm veya bağımlılık uydurma.
4. Çalışma dizininde proje adıyla yeni bir alt klasör oluştur. Hedef zaten varsa üzerine yazmadan dur. Doğruladığın yapıyla minimal bir Java projesi ve başlangıç testi hazırla. Eski iş mantığını, gizli bilgileri ve ortama özel ayarları taşıma.
5. Yalnızca yeni projede derleme ve testi mümkünse çalıştır. Hedef yolu, örnek alınan dosyaları, farkları ve doğrulama sonucunu kısaca bildir.
