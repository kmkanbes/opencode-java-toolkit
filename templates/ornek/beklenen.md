# DEMO-1 • Karşılaştırma anahtarı

Kaynak tasks/DEMO-1/01-is-analizi.md, madde 1–3. Aktör depo görevlisi. Girdiler talep ve mevcut stok.

| Kural | Kaynak | Karar ve işlem | Test girdisi (stok, talep) | Beklenen |
|---|---|---|---|---|
| BR-001 | 2 | 0 < talep ≤ stok ise ayır | TC-001 (5, 3) | 3 ayrılır |
| BR-001 | 2 | Eşitlik kabul edilir | TC-002 (5, 5) | 5 ayrılır |
| BR-002 | 3 | Talep > stok ise reddet | TC-003 (5, 6) | Ret, stok 5 kalır |

## Algoritma

1. Tam sayı talebi ve mevcut stoku al.
2. Talep stoktan fazlaysa reddet, stoku değiştirme ve bitir (BR-002).
3. Aksi halde talep pozitifse miktarı ayır ve bitir (BR-001).
4. Kalan durum için davranış belirsiz (Q-01).

## Açık soru

Q-01 • Stok 5 iken 0 veya negatif talep gelirse ne yapılmalı? Metin bu dalı tanımlamıyor. Otomatik ret veya hata kodu eklenmemeli.

İki kuralın da testi var. Madde 1 aktör ve girdi bilgisini sağlıyor. Üretilen metnin birebir aynı olması gerekmez.
