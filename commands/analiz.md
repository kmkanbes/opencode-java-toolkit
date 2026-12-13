---
description: İş metninden kurallar, algoritma ve kabul testleri çıkar
---

Görev kodu olarak yalnızca şu girdiyi kullan: $ARGUMENTS
Girdi tek bir harf veya rakamla başlamalı ve yalnızca ASCII harf, rakam, tire veya alt çizgi içermeli. Geçersizse dosya işlemi yapmadan örnek kullanım göster.
AGENTS.md kurallarına uy. Tüm görev dosyaları tasks/<görev kodu>/ altındadır.

01-is-analizi.md dosyasını oku. İş metni boşsa veya yalnızca şablon varsa eksik girdiyi bildir ve dur. Gerektiğinde docs/sozluk.md içindeki ilgili tanımları kullan.
docs/sablonlar/02-algoritma.md biçiminde 02-algoritma.md oluştur. Kaynak maddelerini numaralarıyla, numarasızsa başlık ve kısa ifadeyle göster. Mevcut davranış ile talep edilen değişikliği ayır. Önceki revizyonda anlamı korunan kural kimliklerini koru, kaldırılanları yeniden kullanma.
Her kuralı bir koşul ve gözlenebilir sonuçla yaz. Normal, istisnai, çakışan ve tanımsız dalları kontrol et. Eşitlik, boş değer ve tekrar durumlarını yalnızca ilgiliyse değerlendir. Eksik davranışa karar verme. Her kesin kural için en az bir kabul testi ver. Sınıf, SQL veya teknik çözüm üretme.

Çıktı yolunu ve açık kalan kararları kısa özetle. Sonraki aşamayı kendiliğinden başlatma.
