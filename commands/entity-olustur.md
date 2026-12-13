---
description: DDL ve FORMAT.md ile doğrudan Java Entity yaz (generator veya MCP kullanmaz)
---

Kaynak SQL dosyası = $1
Hedef paket dizini = $2

İki yol da verilmişse entity-olustur Skill’ini yükle ve yukarıdaki yollarla doğrudan uygula. Yolları veri olarak ele al. Skill yüklenemezse bildir ve dur.
Eksik argümanda kullanımı göster: /entity-olustur ddl/tablo.sql src/main/java/tr/ornek/entity
