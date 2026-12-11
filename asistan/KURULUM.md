# Sesli Asistan: Aboneliğinle, API'siz iPhone kurulumu

API anahtarı ya da kredi gerekmiyor. Konuşmanı **Claude uygulaması** (mevcut aboneliğin) anlıyor. Telefondaki **Asistan** kestirmesi de bu sonucu alıp işleri yapıyor.

**Kullanım:**
1. Telefonun arkasına **üç kez** dokun. Claude uygulamasında "Asistan" projesi açılır.
2. Mikrofona dokunup konuş: "Migros'tan süt, yumurta, eczaneden Parol, sonra eve gideceğim. Üst yazıyı cuma beşe kadar İK'ya göndereceğim, bir gün önce hatırlat."
3. Claude kısa bir özet ve **Kestirmeyi çalıştır** bağlantısı verir. Bağlantıya dokun.
   - Bağlantı çalışmazsa: JSON kutusundaki **Kopyala**'ya bas, sonra telefonun arkasına **iki kez** dokun.
4. Kestirme her dükkân için varınca hatırlatan anımsatıcıyı kurar. Listeyi Notlar'a yazar, işleri Google Takvim'e ekler ve Google Maps rotasını açar.

> Tamamen tek tuş olmuyor, çünkü abonelik yalnızca Claude uygulamasının içinde geçiyor. Kestirme Claude'a kendisi bağlanamıyor. Aradaki tek ek adım bağlantıya dokunmak.

---

## 0. Bir kerelik hazırlık

**a) Claude'da "Asistan" projesi**
1. claude.ai'de (ya da uygulamada) **Projeler → Yeni proje**, adı **Asistan**.
2. Projenin **Talimatlar** (Instructions) alanına `PROJE-TALIMATI.txt` dosyasının tamamını yapıştır.
3. Bu projede yeni bir sohbet açıp bir kez dene. Cevap şu üç parçadan oluşmalı: özet, bağlantı ve JSON kutusu.

> Gemini aboneliğin varsa aynı talimatı bir **Gem** olarak da kurabilirsin. Kestirme tarafı hiç değişmez.

**b) Google Takvim'i iPhone'a bağla**
Ayarlar → Takvim → Hesaplar → Hesap Ekle → Google → Takvimler açık.

**c) Konum izinleri**
Ayarlar → Gizlilik ve Güvenlik → Konum Servisleri:
- **Anımsatıcılar:** "Uygulamayı Kullanırken" ya da daha geniş bir izin.
- **Kestirmeler:** "Uygulamayı Kullanırken".

**d)** Google Maps yüklü olsun. Anımsatıcılar'da **Alışveriş** adlı bir liste aç.

---

## 1. "Asistan" kestirmesini oluştur

Kestirmeler → **+** → adı tam olarak **Asistan** olsun (bağlantı bu adla çalışır). Eylemleri sırayla ekle. Parantez içinde İngilizce adlar var; iOS sürümüne göre Türkçe adlar biraz farklı olabilir.

### Bölüm A: Claude'un sonucunu al

| # | Eylem | Ayar |
|---|---|---|
| 1 | Kestirmenin ayrıntılarında (ⓘ) | **Kestirme Girdisi**: *Metin* kabul etsin. Girdi yoksa: *Devam Et*. |
| 2 | **Eğer** (If) | *Kestirme Girdisi* **değeri var** (has any value) |
| 2a | ↳ **Metin** | *Kestirme Girdisi* → **Değişken Ayarla** `Girdi`. |
| 2b | ↳ **Değilse** → **Panoyu Al** (Get Clipboard) | → **Değişken Ayarla** `Girdi`. |
| 3 | **Girdiden Sözlük Al** (Get Dictionary from Input) | Girdi: `Girdi` → **Değişken Ayarla** `Plan`. |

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

> Adım numaraları API'li sürümden kaldı; sırayla eklemen yeterli.

---

## 2. Arkaya dokunma kısayolları (iPhone SE 2020'de var)

1. Kestirmeler'de ikinci bir kestirme oluştur: **Claude'u Aç**, içinde tek eylem olsun: **Uygulamayı Aç** (Open App) → Claude.
2. Ayarlar → Erişilebilirlik → Dokunma → **Arkaya Dokunma**:
   - **Üç Kez Dokunma** → *Claude'u Aç*
   - **Çift Dokunma** → *Asistan* (panodaki JSON ile çalışır)

Claude'u açınca son kullandığın sohbete döner. Asistan projesindeki sohbette kalırsan her seferinde doğrudan konuşabilirsin.

---

## Bilinen sınırlar

- Claude'un ürettiği bağlantı çok uzun olabilir, ya da uygulama `shortcuts://` bağlantılarını açmayabilir. O durumda Kopyala, sonra çift dokunma yolunu kullan; sonuç aynı.
- "En yakın" dükkân, kestirmeyi çalıştırdığın andaki konumuna göre bulunur. Belli bir şube için adıyla söyle: "Kadıköy Migros".
- Google Maps mobilde ara durak sayısını sınırlayabilir; 3–4'ten fazla durakta rotayı kontrol et.
- Kestirme hata verirse **Girdiden Sözlük Al**'dan önce geçici olarak **Hızlı Bakış** (Quick Look) ekle ve gelen metnin düzgün bir JSON olup olmadığına bak.
- İleride API ile tam tek tuş istersen: `KURULUM-API.md` (Gemini ücretsiz ya da Claude ücretli).
