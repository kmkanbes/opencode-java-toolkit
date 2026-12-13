# Uygulama güvenliği

Kapsam — HTTP, mesaj tüketicileri, dosya işleme ve veri erişimi. Her giriş noktasında güven sınırını belirle.

## Kimlik ve yetki

- G01 • Kimliği doğrulanmış güvenlik bağlamından al. İstemcinin gönderdiği kullanıcı, rol veya kurum numarasını tek başına yetki kanıtı sayma.
- G02 • Her işlemde eylem ve nesne düzeyinde yetki denetle. Açıkça izin verilmemiş erişimi reddet. Liste, detay, dışa aktarma ve toplu güncellemede aynı kapsamı uygula.
- G03 • Çok kiracılı sistemlerde veri sorgusunu yetkili kurumla sınırla. Önbellek anahtarına sonuçları etkileyen erişim kapsamını kat. Yetki değiştiğinde eski sonuçların kullanımını engelle.
- G04 • Uygulama, raporlama ve şema geçişi için gereken izinleri ayır. Çalışma hesabına yalnızca yaptığı işlemlerin yetkisini ver.

## Girdi ve çıktı

- G05 • Tür, uzunluk, aralık, biçim ve izin verilen durum geçişlerini sunucuda doğrula. Yazılabilir alanları DTO ile sınırla.
- G06 • SQL değerlerini parametreyle bağla. Dinamik kolon, tablo ve sıralama yönünü sabit bir izin listesinden eşleştir.
- G07 • Dosya boyutunu, açılmış arşiv boyutunu ve içerik türünü sınırla. Hedef yolun izinli kökte kaldığını doğrula. Dosya adını sunucuda üret.
- G08 • Harici istek hedeflerini izinli servislerle sınırla. TLS sertifika ve ana makine doğrulamasını açık tut. Yönlendirmelerde hedefi yeniden doğrula.
- G09 • Tarayıcı çıktısını kullanıldığı bağlama göre kodla. Çerez tabanlı oturumlarda durum değiştiren işlemler için CSRF korumasını uygula.

## Sırlar ve kayıtlar

- G10 • Parola, token, özel anahtar ve bağlantı sırrını kaynak koduna, örnek ayara, test verisine veya model girdisine koyma. Kurumun sır yönetimini kullan.
- G11 • İstemciye güvenli hata kodu ve takip kimliği dön. Ham SQL, stack trace, istek gövdesi ve kişisel bilgileri açığa çıkarma. Log alanlarını izin listesiyle seç.
- G12 • Bağımlılık değişikliğinde kurumun onaylı taramasını çalıştır. Çalıştırılamadıysa sonucu belirsiz olarak kaydet.

**Kontrol** — Sentetik verili testte aynı rolü taşıyan iki farklı kurum kullan. Diğer kurumun kaydı detay, liste, güncelleme ve önbellek üzerinden erişilememeli.

[OWASP yetkilendirme](https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html) · [OWASP SQL güvenliği](https://cheatsheetseries.owasp.org/cheatsheets/SQL_Injection_Prevention_Cheat_Sheet.html)
