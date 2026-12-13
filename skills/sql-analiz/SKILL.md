---
name: sql-analiz
description: SQL ve Java içindeki sorgularda JOIN, satır çoğalması ve filtre sorunlarını inceler.
---

1. Hedef dosyaysa yalnızca ilgili sorguyu ve gerekli eşlemeleri oku.
   Hedef sorgu metniyse doğrudan incele. SQL çalıştırma ve dosya değiştirme.
2. Bir sonuç satırının neyi temsil ettiğini ve hangi kayıtların korunacağını belirle.
3. JOIN anahtarlarını ve ilişki çokluğunu şema veya mevcut eşlemelerle doğrula.
   Dayanak yoksa varsayımı belirt ve eksik bilgiyi iste.
4. LEFT JOIN sonrasındaki WHERE koşullarını ve toplamları çoğaltan bağları kontrol et.
5. Varsa yürütme planını incele. Ölçüm yoksa performans kazancı iddia etme.
6. Her bulguda kanıtı, iş sonucuna etkisini ve en küçük düzeltmeyi yaz.
   Sonunda düzeltmeyi doğrulayacak bir test ver.
