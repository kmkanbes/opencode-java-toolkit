# Entity biçimi

Bu dosyayı proje için bir kez düzenle. Sonraki üretimlerde aynı kuralları uygula.

## Tercihler

- Paket: otomatik
- Veritabanı: otomatik (DDL belirsizse sadece ortak, güvenilir eşlemeleri kullan)
- Persistence: jakarta.persistence
- Lombok: @Getter ve @Setter
- Üst sınıf: yok
- Bileşik anahtar: @IdClass
- İlişkiler: FK kolonlarını yalnızca temel tip olarak yaz

## Örnek biçim

```java
package tr.ornek.entity;

import jakarta.persistence.Column;
import jakarta.persistence.Entity;
import jakarta.persistence.Id;
import jakarta.persistence.Table;
import java.math.BigDecimal;
import lombok.Getter;
import lombok.Setter;

@Entity
@Table(name = "MUSTERI_HESAP")
@Getter
@Setter
public class MusteriHesap {

    @Id
    @Column(name = "ID", nullable = false)
    private Long id;

    @Column(name = "BAKIYE", precision = 18, scale = 2)
    private BigDecimal bakiye;
}
```

Tercihler örnekten önce gelir. Örneğin paketini, tablo adını ve alanlarını kopyalama. Gereken importları tek tek yaz. Dört boşluk kullan.

## Eşleme

- Tablo adını UpperCamelCase, kolonları lowerCamelCase yap. DDL sırasını koru. Java anahtar sözcüğüne denk gelen alana Value ekle. Fiziksel isimleri @Table ve @Column içinde koru. Şema açıkça verilmişse schema ekle.
- PK ve NOT NULL için nullable = false yaz. Açıkça belirtilen length, precision ve scale değerlerini aktar. Üretim stratejisini yalnızca açıkça bildirilen identity için IDENTITY olarak ekle. Sequence adını tahmin etme.
- Bileşik PK için her anahtar alanına @Id ekle. Aynı pakette <Entity>Id.java oluştur. public, Serializable, parametresiz kuruculu, Entity ile aynı isim ve tipte anahtar alanları ve anahtara dayalı equals/hashCode içersin. PK bulunmazsa tabloyu atla.
- SMALLINT → Short, INTEGER/INT → Integer, BIGINT → Long, DECIMAL/NUMERIC → BigDecimal, CHAR/VARCHAR/TEXT → String, BOOLEAN → Boolean, DATE → LocalDate, BINARY/VARBINARY/BYTEA → byte[].
- PostgreSQL TIMESTAMP WITHOUT TIME ZONE → LocalDateTime, TIMESTAMPTZ → OffsetDateTime. Sybase ASE TIMESTAMP → byte[]. Tek başına TIMESTAMP için veritabanı bilinmiyorsa tahmin etme. Belirsiz türde tabloyu atla ve kolon adını raporla.
- DTO, repository, servis, ilişki nesnesi veya ek iş mantığı üretme.
