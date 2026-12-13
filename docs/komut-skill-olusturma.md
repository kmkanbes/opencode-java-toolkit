# OpenCode’da komut ve Skill oluşturma

Bu örnekte `/sql-analiz HesapRepository.java` yazdığında komut, hedefi asistana iletir. Asistan `sql-analiz` Skill’ini yükleyip JOIN ilişkilerini ve sorgunun doğruluğunu inceler.

Komutu kısa tut. Ayrıntılı adımları ve rapor biçimini Skill’e yaz. Böylece aynı yöntemi farklı profiller kullanabilir ve uzun talimatları her sohbetin başında yüklemen gerekmez.

## 1. Dosyaların yerini seç

İki dosyayı aşağıdaki satırlardan birine göre oluştur. Eksik klasörleri aç.

| Kapsam | Komut | Skill |
|---|---|---|
| Tek proje | `.opencode/commands/sql-analiz.md` | `.opencode/skills/sql-analiz/SKILL.md` |
| Windows’ta tüm projeler | `%USERPROFILE%\.config\opencode\commands\sql-analiz.md` | `%USERPROFILE%\.config\opencode\skills\sql-analiz\SKILL.md` |

Bu depoda paylaşacağın örnekleri `commands/` ve `skills/` altında saklayabilirsin. Kullanacağın dosyaları yukarıdaki hedef konumlara kopyala. Bu rehber tek başına komut kurmaz.

## 2. Komutu yaz

**Dosya** — `commands/sql-analiz.md`

```markdown
---
description: Verilen SQL sorgusunu veya Java dosyasındaki sorguları incele
---

Hedef boşsa bir SQL sorgusu veya dosya yolu iste ve dur.
Skill aracını kullanarak sql-analiz kimlikli Skill’i yükle.
Yükleyemezsen bunu bildir ve dur.
Yüklediğin talimatları aşağıdaki hedefe uygula.

Hedef
$ARGUMENTS
```

Dosyanın adı komutu belirler. `$ARGUMENTS` komuttan sonra yazılan metnin tamamını alır. Ayrı parametreler için `$1` ve `$2` kullanabilirsin. Örneğin `/karsilastir eski.sql yeni.sql` için şablonda `$1` ilk dosyayı, `$2` ikinci dosyayı alır. En yüksek numaralı yer tutucu kalan metni de alır.

## 3. Yöntemi Skill’e yaz

**Dosya** — `skills/sql-analiz/SKILL.md`

```markdown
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
```

Klasör adı, `name` ve komutta geçen Skill kimliği aynı olsun. OpenCode 2’de kimlik dosya yolundan türetilir ve büyük/küçük harfe duyarlıdır. Ayrıntılı örnekleri gerekirse Skill klasöründeki `references/` altına koy ve hangi durumda okunacaklarını belirt.

## 4. Veritabanı olmadan dene

OpenCode’u hedef proje dizininde aç. `/` menüsünde `sql-analiz` komutunu seç ve şu örneği gönder.

```text
/sql-analiz Tüm hesaplar listelensin, yalnız aktif ödemeler eşleşsin. SELECT h.id, o.id FROM hesap h LEFT JOIN odeme o ON o.hesap_id = h.id WHERE o.aktif = 1
```

**Beklenen bulgu** — Aktif ödemesi bulunmayan hesaplar sonuçtan düşer. Tüm hesapları korumak için aktiflik filtresini eşleşme koşuluna taşı.

```sql
SELECT h.id, o.id
FROM hesap h
LEFT JOIN odeme o ON o.hesap_id = h.id AND o.aktif = 1
```

Ödemesi olmayan hesap ile yalnız pasif ödemesi olan hesap sonuçta kalmalı. İki aktif ödemesi olan hesap iki satır üretir. Hesap başına tek satır gerekiyorsa hangi ödeme bilgisinin gösterileceğini netleştir.

Komut gövdesi modele verilen bir talimattır. Skill’in gerçekten yüklendiğini araç çağrılarından kontrol et. Doğru SQL yanıtı tek başına yükleme kanıtı değildir.

## 5. Kendi işine uyarla

Örneğin `/kilitlenme-incele` için dosya adını, Skill klasörünü, kimliğini ve açıklamalarını değiştir. Adımlar bölümüne thread dökümlerini karşılaştırma, havuz beklemelerini inceleme ve bulguları ölçümlerle doğrulama yöntemini yaz. Komut kısa kalır.

| Sorun | İlk kontrol |
|---|---|
| Komut görünmüyor | Doğru proje kökü, `commands/` yolu ve gerçek dosya uzantısı. Windows’ta dosya `.md.txt` olabilir. |
| Komut var, Skill bulunmuyor | `skills/sql-analiz/SKILL.md` yolu, harf büyüklüğü, kimlik ve izinler. |
| Uzun belgeler her sohbete geliyor | `AGENTS.md` ve genel `instructions` ayarlarında bu belgelerin topluca eklenip eklenmediği. |

## Resmî belgeler

[OpenCode komutları](https://opencode.ai/docs/commands/) · [OpenCode Skills](https://opencode.ai/docs/skills/)
