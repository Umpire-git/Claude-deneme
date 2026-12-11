# Sesli Asistan: iPhone Kurulumu

Telefonun arkasına iki kez dokun, konuş. Kestirme şunları kendisi yapar:

1. Konuşmanı yazıya çevirir ve Gemini'ye (ücretsiz) gönderir.
2. Gemini ne söylediğini ayıklar: duraklar, her durakta alınacaklar, son varış yeri, işler ve tarihler.
3. Her durak için yakınındaki dükkânı bulur ve **o konuma vardığında** "Burada şunları al" diye bildirim veren bir anımsatıcı kurar.
4. Tüm alışveriş listesini Notlar'a kaydeder.
5. İşleri takvime (Google Takvim dahil) ekler ve hatırlatıcı kurar.
6. Google Maps'i bütün duraklar ve en sonda ev olacak şekilde açar.
7. Ekranda kısa bir özet gösterir.

> Alışveriş listesini Google Keep yerine Apple'ın Notlar ve Anımsatıcılar uygulamalarına kaydediyoruz. Çünkü "o konuma varınca haber ver" özelliği iPhone'da yalnızca Anımsatıcılar'da güvenilir çalışıyor. Google Keep'in de kestirmelerin yazabileceği bir bağlantısı yok.

---

## 0. Bir kerelik hazırlık (10 dakika)

**a) Ücretsiz Gemini API anahtarı** (para yüklemen gerekmiyor)
1. Telefondan ya da bilgisayardan `aistudio.google.com` adresine Google hesabınla gir.
2. **Get API key → Create API key** ile bir anahtar oluştur ve kopyala (`AIza...` ile başlar). Ödeme bilgisi girme; ücretsiz kullanım hakkı günlük kişisel kullanım için yeter.
3. Bu anahtar şifre gibidir: kimseyle paylaşma, ekran görüntüsünde gösterme.
4. Bilmen gereken: Google ücretsiz kullanımda gönderilen metinleri ürünlerini geliştirmek için kullanabiliyor. Konuşmalarına çok özel bilgiler koyma.

> Neden Claude ya da Gemini aboneliğin kullanılamıyor? Sohbet aboneliği (Claude Pro, Gemini Advanced vb.) yalnızca kendi uygulamalarında geçiyor. Kestirmeler gibi dışarıdan bağlanan araçlar için ayrı bir API anahtarı gerekiyor. Gemini'nin ücretsiz API hakkı bu yüzden en kolay yol.
>
> İleride Claude'u kullanmak istersen `istek-sablonu.json` ve en alttaki "Claude ile kullanmak" bölümü hazır.

**b) Google Takvim'i iPhone'a bağla** (takvime eklenen işlerin Google'da da görünmesi için)
Ayarlar → Takvim → Hesaplar → Hesap Ekle → Google → Takvimler açık.

**c) Konum izinleri**
Ayarlar → Gizlilik ve Güvenlik → Konum Servisleri:
- **Anımsatıcılar:** "Uygulamayı Kullanırken" ya da daha geniş bir izin ver. Varınca gelen bildirim bu izinle çalışır.
- **Kestirmeler:** "Uygulamayı Kullanırken". Yakındaki dükkânları bulmak için gerekiyor.

**d) Google Maps uygulaması yüklü olsun.** Rota bağlantısı otomatik olarak uygulamada açılır.

**e) Anımsatıcılar'da "Alışveriş" adlı bir liste oluştur.**

---

## 1. Kestirmeyi oluştur

Kestirmeler uygulaması → sağ üstte **+** → adını **Asistan** koy. Aşağıdaki eylemleri sırayla ekle. Eylem adları Türkçe; parantez içinde İngilizce adları var, arama kutusuna ikisinden birini yazarak bulabilirsin. iOS sürümüne göre Türkçe adlar biraz farklı olabilir.

### Bölüm A: Dinle ve Gemini'ye gönder

| # | Eylem | Ayar |
|---|---|---|
| 1 | **Metni Dikte Et** (Dictate Text) | Dil: Türkçe. Dinlemeyi Durdur: *Duraklayınca* (uzun konuşacaksan *Dokununca* seç). |
| 2 | **Metni Değiştir** (Replace Text) | `"` karakterini `'` ile değiştir; girdi: *Dikte Edilen Metin*. (JSON'un bozulmasını önler.) |
| 3 | **Tarihi Biçimlendir** (Format Date) | Tarih: *Geçerli Tarih*. Biçim: Özel, `yyyy-MM-dd HH:mm EEEE`. Dil Türkçe ise gün adı da Türkçe gelir. |
| 4 | **Metin** (Text) | `gemini-istek-sablonu.json` dosyasının **tamamını** buraya yapıştır. Sonra metnin içindeki `«TARIH»` yazısını sil, yerine 3. adımdaki *Biçimlendirilmiş Tarih* değişkenini koy. `«KONUSMA»` yazısını sil, yerine 2. adımdaki *Güncellenmiş Metin* değişkenini koy. |
| 5 | **URL'nin İçeriğini Al** (Get Contents of URL) | URL: `https://generativelanguage.googleapis.com/v1beta/models/gemini-4-hydrogen:generateContent`. Yöntem: **POST**. Başlıklar (Headers) aşağıda. İstek Gövdesi: **Dosya**, değer olarak 4. adımdaki *Metin*. |

5. adımın başlıkları:

| Anahtar | Değer |
|---|---|
| `x-goog-api-key` | senin `AIza...` anahtarın |
| `content-type` | `application/json` |

### Bölüm B: Cevabı aç

Gemini'nin cevabı `candidates → content → parts → text` içinde gelir:

| # | Eylem | Ayar |
|---|---|---|
| 6 | **Sözlük Değerini Al** (Get Dictionary Value) | Anahtar: `candidates`, girdi: *URL'nin İçeriği*. |
| 7 | **Listeden Öğe Al** (Get Item from List) | *İlk Öğe*. |
| 8 | **Sözlük Değerini Al** | Anahtar: `content`. Ardından bir **Sözlük Değerini Al** daha: anahtar `parts`. |
| 9 | **Listeden Öğe Al** | *Son Öğe* (asıl cevap son parçadadır). |
| 10 | **Sözlük Değerini Al** | Anahtar: `text`. |
| 11 | **Girdiden Sözlük Al** (Get Dictionary from Input) | Girdi: 10. adımın sonucu. Sonra **Değişken Ayarla** → `Plan`. |

> Aşağıdaki bölümlerdeki adım numaraları ilk sürümden kaldı. Sırayla eklemen yeterli, numaralar önemli değil.

### Bölüm C: Duraklar → varınca bildirim + rota

| # | Eylem | Ayar |
|---|---|---|
| 9 | **Sözlük Değerini Al** | Anahtar: `duraklar`, girdi: `Plan`. |
| 10 | **Her Biriyle Tekrarla** | 9. adımın sonucu üzerinde. |
| 10a | ↳ **Sözlük Değerini Al** | Anahtar `yer_arama`, girdi *Tekrar Öğesi* → **Değişken Ayarla** `Yer`. |
| 10b | ↳ **Sözlük Değerini Al** | Anahtar `alinacaklar`, girdi *Tekrar Öğesi* → **Değişken Ayarla** `Alinacaklar`. |
| 10c | ↳ **Yerel İşletmeleri Ara** (Search Local Businesses) | Arama: `Yer`, Konum: *Geçerli Konum*, Yarıçap: 5 km. |
| 10d | ↳ **Listeden Öğe Al** (Get Item from List) | *İlk Öğe*. → **Değişken Ayarla** `Dukkan`. |
| 10e | ↳ **Yeni Anımsatıcı Ekle** (Add New Reminder) | Başlık: `🛒 Yer: Alinacaklar`. Liste: *Alışveriş*. "Daha Fazla Göster"e dokun → **Hatırlat / Uyar: Konumda (Varınca)** → konum olarak `Dukkan` değişkenini seç. |
| 10f | ↳ **Konumların Ayrıntılarını Al** (Get Details of Locations) | `Dukkan` → *Enlem* (Latitude). Ayrı bir eylemle *Boylam* (Longitude). |
| 10g | ↳ **Metin** | `Enlem,Boylam` (virgülle, boşluksuz). |
| 10h | ↳ **Değişkene Ekle** (Add to Variable) | Ad: `Duraklar`. |
| 11 | **Sözlük Değerini Al** | Anahtar: `son_varis`, girdi: `Plan`. |
| 12 | **Eğer** | *Sözlük Değeri* **şuna eşit:** `EV` → **Metin**: *ev adresin* (örn. `Atatürk Cad. 12, Kadıköy İstanbul`). **Değilse** → **Metin**: *Sözlük Değeri*. Sonucu **Değişken Ayarla** `Varis`. |
| 13 | **Eğer** | `Duraklar` **değeri var** (has any value): |
| 13a | ↳ **Metni Birleştir** (Combine Text) | `Duraklar`, ayırıcı: *Özel* → `\|` (dik çizgi). |
| 13b | ↳ **URL Kodla** (URL Encode) | 13a'nın sonucu → `AraDuraklar`. `Varis` için de ayrıca **URL Kodla**. |
| 13c | ↳ **Metin** | `https://www.google.com/maps/dir/?api=1&travelmode=driving&destination=` *Varis (kodlu)* `&waypoints=` *AraDuraklar* |
| 13d | ↳ **URL'leri Aç** (Open URLs) | 13c'nin metni. Google Maps rotayla açılır; başlangıç noktası bulunduğun konumdur. |

> `son_varis` boş geldiyse 12. adımı şöyle kur: Varis = son durak. Kolay yolu: ev adresini her zaman varış yap.

### Bölüm D: Liste, takvim, hatırlatıcı

| # | Eylem | Ayar |
|---|---|---|
| 14 | **Sözlük Değerini Al** | Anahtar: `alisveris_listesi`, girdi: `Plan`. |
| 15 | **Eğer** *değeri var* → **Not Oluştur** (Create Note) | İçerik: `🛒 Alışveriş – ` *Geçerli Tarih* + yeni satır + *Sözlük Değeri*. |
| 16 | **Sözlük Değerini Al** | Anahtar: `isler`, girdi: `Plan`. |
| 17 | **Her Biriyle Tekrarla** | |
| 17a | ↳ `baslik`, `tarih_saat`, `hatirlat_dk_once`, `takvime_ekle`, `not` | Her biri için **Sözlük Değerini Al**, sonra **Değişken Ayarla** (aynı adlarla). |
| 17b | ↳ **Tarihi Ayarla** (Adjust Date) | `tarih_saat` değişkeninden `hatirlat_dk_once` **dakika çıkar** → `UyariZamani`. |
| 17c | ↳ **Yeni Anımsatıcı Ekle** | Başlık: `baslik`. Notlar: `not`. Hatırlat: *Zamanında* → `UyariZamani`. |
| 17d | ↳ **Eğer** `takvime_ekle` **açık** (is true) | |
| 17e | ↳↳ **Tarihi Ayarla** | `tarih_saat` + 30 dakika → `Bitis`. |
| 17f | ↳↳ **Yeni Etkinlik Ekle** (Add New Event) | Takvim: **Google takvimin**. Başlık: `baslik`. Başlangıç: `tarih_saat`. Bitiş: `Bitis`. Uyarı: *1 saat önce*. Notlar: `not`. *"Ayrıntıları Göster"* seçeneğini kapat. |
| 18 | **Sözlük Değerini Al** | Anahtar: `ozet`, girdi: `Plan`. |
| 19 | **Bildirim Göster** (Show Notification) | *Sözlük Değeri*. (İstersen **Metni Seslendir** ile sesli de okut.) |

---

## 2. Tek dokunuşla çalıştır

**Arkaya dokunma** (iPhone SE 2020'de var):
Ayarlar → Erişilebilirlik → Dokunma → **Arkaya Dokunma** → *Çift Dokunma* → **Asistan**.
Artık telefonun arkasına iki kez vurman yeterli.

Diğer yollar:
- "Hey Siri, Asistan" demek. Kestirmenin adıyla çalışır.
- Denetim Merkezi'ne kestirme düğmesi eklemek.
- Ana ekrana simge koymak: kestirmenin "Paylaş" menüsünde → *Ana Ekrana Ekle*.

---

## 3. Örnek kullanım

> "Migros'tan iki litre süt, otuzluk yumurta ve deterjan alacağım. Eczaneden Parol ve yara bandı. Bir de iki ekmek. Sonra eve gideceğim. Ayrıca üst yazıyı cuma beşe kadar insan kaynaklarına göndermem lazım, bir gün önceden hatırlat."

Gelen cevabın yapısı için `ornek-cevap.json` dosyasına bak. Sonuç:
- 3 konumlu anımsatıcı: Migros, en yakın eczane, en yakın fırın.
- Notlar'da alışveriş listesi.
- Google Takvim'de cuma 17:00'de "Üst yazıyı İnsan Kaynaklarına gönder" etkinliği ve perşembe 17:00'de bir hatırlatıcı.
- Google Maps'te Migros → eczane → fırın → ev rotası.

---

## Bilinen sınırlar ve ipuçları

- **"En yakın" dükkân** kestirmenin çalıştığı andaki konumuna göre bulunur. Belli bir şube istiyorsan adıyla söyle: "Kadıköy Migros".
- Google Maps mobilde ara durak sayısını sınırlayabilir. 3–4'ten fazla durak varsa rotayı kontrol et.
- Konumlu anımsatıcılar varınca bir kez çalışır. İşin bitince anımsatıcıyı tamamla.
- Kestirmede API anahtarın var. Kestirmeyi **başkasıyla paylaşma**. Paylaşmak istersen önce anahtarı sil.
- Bir şey ters giderse: 5. adımdan sonra geçici olarak **Hızlı Bakış** (Quick Look) eylemi ekle ve gelen cevabı gör. `error` yazıyorsa genelde anahtar ya da başlıklar yanlıştır. `429` ya da `RESOURCE_EXHAUSTED` görürsen ücretsiz günlük hakkın dolmuştur; ertesi gün tekrar dene. Model adının bulunamadığını söyleyen bir hata gelirse URL'deki `gemini-4-hydrogen` yerine `gemini-flash-latest` yaz.

---

## Claude ile kullanmak (ücretli, isteğe bağlı)

`platform.claude.com` adresinden kredi yükleyip API anahtarı alırsan Bölüm A ve B'yi şöyle değiştir:
- 4. adımda `istek-sablonu.json` dosyasını yapıştır.
- 5. adımda URL `https://api.anthropic.com/v1/messages`; başlıklar: `x-api-key` (anahtarın), `anthropic-version: 2026-10-21`, `anthropic-beta: server-side-fallback-2026-07-01`, `content-type: application/json`.
- Cevapta `content` listesinin içinden `type` değeri `text` olan öğenin `text` alanını al (ilk öğe boş bir "düşünme" bloğudur).
- Bir konuşma yaklaşık 1–3 sent tutar.
