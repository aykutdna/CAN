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

### Kısıtlar
- iOS Safari, dokunuş olmadan başka uygulama açtırmaz: navigasyon ve harici açılışlar turuncu düğmeyle yapılır, asistan sayfası açık kalır.
- iOS, sesli otomatik oynatmayı engelleyebilir; YouTube çalmazsa oynatıcıya dokunmak gerekir.
- Spotify çalma, telefondaki Spotify uygulamasında gerçekleşir; uygulama yakın zamanda açılmamışsa aktif cihaz bulunamayabilir.
