---
description: Teknik analizden değişiklik ve doğrulama planı hazırla
---

Görev kodu olarak yalnızca şu girdiyi kullan: $ARGUMENTS
Girdi tek bir harf veya rakamla başlamalı ve yalnızca ASCII harf, rakam, tire veya alt çizgi içermeli. Geçersizse dosya işlemi yapmadan örnek kullanım göster.
AGENTS.md kurallarına uy. Tüm görev dosyaları tasks/<görev kodu>/ altındadır.

Güncel 01-is-analizi.md, 02-algoritma.md ve 03-teknik-analiz.md girdilerini doğrula. Eksik veya uyumsuzsa yenilenmesi gereken aşamayı bildir ve dur.
04-kodlama-plani.md oluştur. Bağımlılık sırasına göre her adım için BR, hedef dosya/metot, değişiklik, gerekçe, TC ve beklenen sonucu yaz. Açık sorulardan etkilenen adımları ayrı göster. Regresyon risklerini, varsa doğrulanmış yerel test komutlarını ve geri alma yaklaşımını ekle. Sonunda BR → adım → TC eşleme tablosuyla kapsamı kontrol et. Planlanan testleri çalıştırılmış gösterme.

Çıktı yolunu ve açık kalan kararları kısa özetle. Sonraki aşamayı kendiliğinden başlatma.
