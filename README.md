# OpenCode Java Toolkit

Java ve Gradle projeleri için seçilebilir Türkçe uzman profilleri, komutlar ve kod inceleme kuralları.

## Hızlı başlangıç

1. [Uzmanlardan](agents/) birini seç. Örneğin `agents/java-developer.md` dosyasını hedef projenin `.opencode/agents/` klasörüne kopyala. Tüm projelerde kullanmak için Windows’ta `%USERPROFILE%\.config\opencode\agents\` klasörünü kullan.
2. Gereken [komutları](commands/) projenin `.opencode/commands/` klasörüne veya global `%USERPROFILE%\.config\opencode\commands\` klasörüne kopyala.
3. [Kural seçme rehberinden](rules/00-BASLA.md) yalnızca ilgili belgeleri hedef projede `docs/kurallar/` altına al. İstersen bir kuralı doğrudan profiline ekle. Mevcut dosyaları üzerine yazmadan önce karşılaştır.
4. OpenCode’u hedef dizinde aç. Profil seçicisinden uzmanı, `/` menüsünden komutu kontrol et. Profil talimatları tek başına teknik erişim kısıtlaması sağlamaz.

[Komut ve Skill oluşturma rehberi](docs/komut-skill-olusturma.md) ile kendi komutunu tanımla ve SQL örneğiyle dene.

## DDL dosyasından doğrudan Entity oluştur

`/entity-olustur` yalnızca yerleşik dosya işlemlerini kullanır. Harici generator, terminal, MCP veya veritabanı bağlantısı gerektirmez.

[Komutu](commands/entity-olustur.md) hedef projede `.opencode/commands/` altına, [Skill klasörünü](skills/entity-olustur/) içindeki iki dosyayla birlikte `.opencode/skills/entity-olustur/` altına kopyala. [FORMAT.md](skills/entity-olustur/FORMAT.md) içindeki tercihleri bir kez düzenle.

```text
/entity-olustur ddl/tablolar.sql src/main/java/tr/ornek/entity
```

İlk yol SQL dosyası, ikinci yol doğrudan Java paket dizinidir. Boşluklu yolları çift tırnak içine al. Hedefteki dosyalar korunur. Komut, dosya okuma ve yazma yetkisi olan bir agent ile kullanılmalıdır. Çıktı model tarafından üretilir, projede derleyerek doğrula.

[Örnek DDL](examples/entity-olustur/tablolar.sql) ile boş bir paket dizininde beklenen sonuç iki Entity ve bir anahtar sınıfıdır. `MusteriHesap.java`, `HesapHareket.java` ve `HesapHareketId.java` oluşmalı. `ANAHTARSIZ_KAYIT` PK içermediği için atlanmalı. Aynı komut tekrarlandığında mevcut dosyalar korunmalı.

### İleride generator ile üretim

[entity-olustur-cg taslağı](drafts/skills/entity-olustur-cg/SKILL.md) ayrı tutulur. Kurulumda `drafts/` dizinini kopyalama. Bu sürümde `/entity-olustur-cg` komutu ve generator bulunmuyor.

## SQL analizini kur

[Komut dosyasını](commands/sql-analiz.md) hedef projede `.opencode/commands/sql-analiz.md` konumuna, [Skill dosyasını](skills/sql-analiz/SKILL.md) ise `.opencode/skills/sql-analiz/SKILL.md` konumuna kopyala. Global kurulum için aynı iki yolu `%USERPROFILE%\.config\opencode` altında kullan.

OpenCode’da `/sql-analiz HesapRepository.java` komutunu kendi dosya yolunla dene. Komut, Skill’i yükleyerek sorguyu çalıştırmadan incelemeyi ister.

## Uzman seçimi

| Profil | Ne zaman kullanılır? |
|---|---|
| [Java Developer](agents/java-developer.md) | Gradle tabanlı bir serviste kod yazarken |
| [SQL Expert](agents/sql-expert.md) | Tablo ilişkilerini bulurken ve SQL oluştururken |
| [Software Architect](agents/software-architect.md) | Modül sınırı, işlem bütünlüğü ve bağımlılıkları değerlendirirken |
| [Security Expert](agents/security-expert.md) | Yetkilendirme, veri kapsamı ve hassas bilgi akışını incelerken |
| [Performance Expert](agents/performance-expert.md) | Yavaşlık, bellek artışı ve kilitlenmeleri araştırırken |
| [Code Reviewer](agents/code-reviewer.md) | Değişiklikleri davranış ve test kapsamı açısından incelerken |

## Örnek çalışmalar

### Analizden kodlama planına

[Deneme rehberini](templates/BASLA.md) izleyerek şablonların bir kopyasını ayrı bir çalışma dizininde aç. [Örnek girdi](templates/tasks/DEMO-1/01-is-analizi.md) için `/analiz DEMO-1` çalıştır. Sonucu [beklenen kararlarla](templates/ornek/beklenen.md) karşılaştır. Gerçek görevlerde kaynak kodu da içeren hedef projede devam et.

| Komut | Çıktı |
|---|---|
| `/analiz IS-42` | İş kuralları, karar tablosu ve testler |
| `/teknik-analiz IS-42` | İş kurallarının koddaki karşılıkları |
| `/planla IS-42` | Değişiklik ve doğrulama planı |
| `/proje-olustur siparis-service com.example.siparis stok-servisi` | Referanstan yeni proje iskeleti |

### Referans projeden iskelet

[Temsili referans dosyasını](knowledge/reference-projects/stok-servisi.md) çalışma dizininde aynı göreli yola kopyala. Kaynak yollarını kendi ortamına göre düzelt. Komut, hedef alt klasörü çalışma dizininde oluşturmayı ister. Kaynak projenin kendisi bu pakete dahil değildir.

## Katkı ve sürümler

Her yeni kural için hangi durumda uygulanacağını ve nasıl doğrulanacağını belirt. Var olan kural kimliklerini koru. Örneklerde yalnızca sentetik veri kullan. Gerçek kurum bilgilerini, yerel ayarları ve çalışma çıktılarını paylaşma.

[Sürüm notları](CHANGELOG.md) · [OpenCode uzmanları](https://opencode.ai/docs/agents/) · [OpenCode komutları](https://opencode.ai/docs/commands/)
