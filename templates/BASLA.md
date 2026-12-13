# OpenCode • İş analizinden algoritmaya

İlk deneme için yalnızca bir iş metni yeterli. Bütün köşeli parantezleri doldurman gerekmiyor.

## İş bilgisayarında kurulum

1. templates klasörünü ayrı bir çalışma dizinine kopyala. Depodaki commands klasöründen analiz.md, teknik-analiz.md ve planla.md dosyalarını çalışma dizininin .opencode/commands klasörüne koy. Önce bu klasörde OpenCode'u başlat ve kurumun izin verdiği modeli seç. Gerçek kayıt, parola veya bağlantı bilgisi ekleme.
2. `/analiz DEMO-1` yaz. Üretilen dosyayı [örnek çözüm](ornek/beklenen.md) ile karşılaştır. Özellikle miktarlar eşitken ne olduğuna ve sıfır miktar için kural uydurulup uydurulmadığına bak.
3. Projeye geçerken AGENTS.md içeriğini mevcut kurallarla birleştir. .opencode/commands, docs ve tasks altındaki gerekli dosyaları aynı göreli konumlara kopyala. Aynı adlı dosyaları önce karşılaştır. DEMO-1 ve ornek klasörlerini taşımana gerek yok.
4. [Girdi şablonunu](docs/sablonlar/01-is-analizi.md) örneğin `tasks/IS-42/01-is-analizi.md` olarak kaydet. Jira yoksa YEREL-1 gibi bir kod seç. Confluence metnini başlıkları ve tablolarıyla yapıştır. Görsellerdeki kararları metinle belirt.
5. `/analiz IS-42` çalıştır. Sonuç `tasks/IS-42/02-algoritma.md` içine yazılır. Yanıtları kaynak dosyaya tarih ve dayanakla ekle. Tekrar çalıştırınca yeni revizyon oluşur.
6. Gerektiğinde `/teknik-analiz IS-42` ve ardından `/planla IS-42` çalıştır. Bunlar yalnızca Markdown üretir. Her aşamada sonucu gözden geçir.

Komut görünmezse ilgili komut dosyasının ikinci --- satırından sonraki metni sohbete yapıştır ve $ARGUMENTS yerine iş kodunu yaz. Yazma izni yoksa çıktıyı belirtilen adla kendin kaydet.

## Hangi bilgiyi ne zaman eklemeli?

| Bilgi | Dosya | Ne zaman? |
|---|---|---|
| Her görevde geçerli kısa talimatlar | AGENTS.md | İlk kurulum |
| Göreve özgü metin, kararlar, kabul kriterleri | tasks/İŞ-KODU/01-is-analizi.md | Her yeni iş |
| Kurum dilindeki terimler ve istisnalar | [Sözlük](docs/sozluk.md) | Aynı terim farklı yorumlanıyorsa |
| Modülün yeri, Java sürümü, örnek işlem | [Modül haritası](docs/moduller.md) | Teknik analize geçerken |
| Yerel framework ve tablo eşlemeleri | [Modül notu](docs/modul-sablonu.md) | İlgili modül incelenirken |
| Algoritmanın ortak biçimi | [Çıktı şablonu](docs/sablonlar/02-algoritma.md) | Bütün işler için yeni bir bölüm gerektiğinde |

İş metinlerini ve üretilen notları kurumun saklama kurallarına göre yönet. Git'e eklemeden önce kapsamı kontrol et. Bu paket ağ bağlantısı veya model ayarı yapmaz.
