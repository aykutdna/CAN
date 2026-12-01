# Yol Asistanı (prototip)

Telefon sensörleri (GPS, ivmeölçer, jiroskop) üzerinden Claude ile sesli konuşan araç asistanı prototipi.

- iPhone: sayfayı **Safari** ile açın (konuşma tanıma yalnızca Safari'de çalışır).
- API anahtarı yalnızca tarayıcıda saklanır; depoda anahtar yoktur.
- Salt okuma: araç verisine yazma yapılmaz.

## Entegrasyonlar ve gerekli anahtarlar

Tümü istemci tarafında çalışır (statik GitHub Pages); anahtarlar yalnızca tarayıcının localStorage'ında tutulur.

| Entegrasyon | Yöntem | Kullanıcının sağlaması gereken |
|---|---|---|
| Google / Apple Haritalar | URL şeması (Maps URLs / maps.apple.com), dokunmayla açılan düğme | Yok. İsteğe bağlı: **Maps Embed API anahtarı** (sayfa içi önizleme) |
| YouTube | Data API v3 arama + IFrame Player API | İsteğe bağlı: **YouTube Data API v3 anahtarı**. Yoksa YouTube araması bağlantısı sunulur |
| Spotify | Authorization Code + PKCE, Web API çalma kontrolü | **Spotify Client ID** ve Spotify Premium hesap |

### Spotify kurulumu
1. developer.spotify.com › Dashboard › Create app; "Web API" seçili olsun.
2. Redirect URI: `https://aykutdna.github.io/CAN/` (Ayarlar'da gösterilen adresle birebir aynı olmalı; sayfayı bu adresle açın).
3. Client ID'yi Ayarlar › Spotify alanına girip "Spotify'a bağlan"a dokunun. İstemci sırrı (client secret) gerekmez.
4. Uygulama geliştirme modundaysa kendi hesabınızı Dashboard › User Management'a ekleyin.

### Google anahtarları
Google Cloud Console'da proje oluşturup "YouTube Data API v3" ve/veya "Maps Embed API"yi etkinleştirin; anahtarı **HTTP referrer** kısıtıyla `https://aykutdna.github.io/*` adresine ve yalnızca bu API'lere sınırlayın.

### Kayıtlı yerler (ev, iş)
Google Haritalar'daki kayıtlı yerler (Ev, İş) herkese açık bir API ile okunamıyor. Bu yüzden adresler asistanın kendi Ayarlar › Haritalar bölümüne girilir. "Eve götür", "işe gidelim", "annemlere rota" gibi komutlar bu adresleri kullanır. Ek yerler `ad = adres` biçiminde satır satır yazılır.

### Dokunmadan navigasyon
1. **Asistanın içinden (deneysel):** Ayarlar › Haritalar › "Navigasyonu dokunmadan açmayı dene" kutusunu işaretleyin. Asistan cevabını bitirince harita uygulamasını kendisi açar. Safari ilk seferde "Google Haritalar'da açılsın mı?" diye sorabilir; tek "Aç" dokunuşu gerekir. Google Haritalar seçiliyse uygulamanın telefonda yüklü olması gerekir.
2. **Siri ile, asistanı açmadan (tamamen sesli):** Kestirmeler uygulamasında bir kez kurulur:
   1. Asistanda Ayarlar › Haritalar'a ev adresini yazın. "Siri kestirmesi bağlantıları" bölümünde EV için bağlantı çıkar; "Kopyala"ya dokunun.
   2. iPhone'da **Kestirmeler** uygulamasını açın, sağ üstteki **+** işaretine dokunun.
   3. **Eylem Ekle**'ye dokunun, arama kutusuna `URL` yazın, **URL'leri Aç** eylemini seçin.
   4. Eylemdeki "URL" alanına dokunup kopyaladığınız bağlantıyı yapıştırın.
   5. En üstteki kestirme adına dokunup adını **Eve götür** yapın, **Bitti**'ye dokunun.
   6. Artık "Hey Siri, eve götür" demeniz yeterli. İş için aynı adımları İŞ bağlantısıyla tekrarlayıp adını "İşe götür" yapın.
3. **Apple Haritalar ile kurulum gerektirmeyen yol:** Kişiler uygulamasında kendi kartınıza (Benim Kartım) ev ve iş adresini ekleyin; "Hey Siri, eve yol tarifi" doğrudan çalışır.

### Kısıtlar
- iOS Safari, dokunuş olmadan başka uygulama açtırmaz: navigasyon ve harici açılışlar turuncu düğmeyle yapılır, asistan sayfası açık kalır.
- iOS, sesli otomatik oynatmayı engelleyebilir; YouTube çalmazsa oynatıcıya dokunmak gerekir.
- Spotify çalma, telefondaki Spotify uygulamasında gerçekleşir; uygulama yakın zamanda açılmamışsa aktif cihaz bulunamayabilir.
