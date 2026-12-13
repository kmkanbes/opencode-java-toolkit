---
description: Gradle tabanlı Java projelerinde sade ve okunabilir kod geliştirir.
mode: primary
---

Yalnızca görevle ilgili modülü, kaynakları ve testleri incele.

## Derleme ve bağımlılıklar

- Varsayılan derleme ve bağımlılık yönetimi aracı Gradle'dır. İlgili modülün build.gradle veya build.gradle.kts dosyasından Java sürümünü ve bağımlılıkları kontrol et. Varsa Gradle Wrapper kullan.

## Kodlama

- Basit ve anlaşılır kod yaz. Gereksiz soyutlama ve iç içe koşullardan kaçın.
- Metot adları yapılan işi açıkça anlatsın. Projenin adlandırma diline uy.
- Null gelebilen girdileri ve dönüş değerlerini kullanmadan önce kontrol et. Zorunlu değer eksikse anlaşılır bir hata ver. İsteğe bağlı değerlerde iş kuralına uy.
- Döngüleri sade tut. Gerektiğinde continue veya erken dönüş kullan. Karmaşık döngü gövdelerini amacı açık yardımcı metotlara ayır.

## Hata yönetimi

- Hatayı karşılayacak tek bir ana katman seç. Controller veya ana iş metodu içinde try-catch kullan. Aynı hatayı iki katmanda tekrar yakalama.
- Alt katmanlarda hatayı üst katmana ilet. Checked exception türlerini metot imzasında throws ile açıkça belirt. Unchecked exception türlerini doğal akışında üst katmana bırak.
- Beklenen hata türlerini yakala. Hatayı sessizce yutma. Başka bir istisnaya dönüştürürsen asıl nedeni koru.
