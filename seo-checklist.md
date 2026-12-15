# SEO kontrol listesi

Her satır bir kontroldür. "Hata" sütunu, bulgunun ne zaman `findings.csv` dosyasına yazılacağını; "Önem" sütunu ise varsayılan önem derecesini gösterir. Önem derecesi, etkilenen sayfanın değerine göre yükseltilebilir veya düşürülebilir.

## Bölüm 1 – Teknik SEO

| Kontrol | Nasıl | Hata | Önem |
|---|---|---|---|
| 404 sayfaları | Sitemap'teki ve iç linklerdeki URL'lerin durum kodlarına bak; rastgele bir URL'ye istek at | İç linkten 404'e gidiliyor | Yüksek |
| Soft 404 | Var olmayan bir URL 200 dönüyor mu? | Hata sayfası 200 dönüyor | Yüksek |
| 404 sayfa tasarımı | Özel 404 sayfası, arama kutusu, ana linkler var mı? | Boş veya sunucunun varsayılan sayfası | Düşük |
| Yönlendirme türü | http→https, www/non-www, sondaki `/` | Kalıcı taşımada 302 kullanılmış | Orta |
| Yönlendirme zinciri | Atlama sayısını say | 2'den fazla atlama veya döngü | Yüksek |
| Yönlendirilen iç link | İç linkler 3xx'e mi gidiyor? | Yaygın şekilde evet | Orta |
| Canonical varlığı | `<link rel="canonical">` | Önemli sayfada eksik veya birden fazla | Orta |
| Canonical hedefi | Hedef 200 dönüyor mu, indekslenebilir mi, mutlak URL mi? | Hedef 3xx/4xx/noindex | Yüksek |
| Canonical tutarlılığı | Canonical, sitemap ve hreflang aynı URL'yi mi gösteriyor? | Çelişki var | Yüksek |
| Robots.txt | `/robots.txt` dosyasını oku | `Disallow: /` (staging'den kalmış), önemli dizin veya CSS/JS engelli | Kritik |
| Robots.txt sitemap satırı | `Sitemap:` satırı var mı? | Yok | Düşük |
| XML sitemap | Sitemap index ve alt sitemap'leri oku | Ulaşılamıyor veya XML hatası | Yüksek |
| Sitemap URL kalitesi | Sitemap'teki URL'lerin durum kodu ve canonical'ı | 3xx/4xx/noindex/başka sayfaya canonical veren URL'ler > %5 | Orta |
| Sitemap kapsamı | Önemli sayfalar sitemap'te mi? | Önemli sayfa eksik | Orta |
| `lastmod` | Gerçek değişiklik tarihi mi? | Tüm URL'lerde aynı tarih veya hep "bugün" | Düşük |
| Hreflang karşılıklılığı | Her dil sürümü diğerini gösteriyor mu? | Tek yönlü hreflang | Yüksek |
| Hreflang kodları | ISO 639-1 dil kodu + isteğe bağlı ISO 3166-1 ülke kodu | `en-uk`, `tr-TR-x` gibi geçersiz kodlar | Orta |
| Hreflang hedefi | Hedef 200 dönüyor mu, kendi canonical'ı mı? | Hedef yönlendiriliyor veya noindex | Yüksek |
| `x-default` | Var mı? | Yok (çok dilli sitede) | Düşük |
| Meta robots / X-Robots-Tag | HTML ve HTTP başlıklarına bak | Önemli sayfada noindex veya nofollow | Kritik |
| JS'e bağımlı içerik | Ham HTML'de ana içerik ve linkler var mı? | Ana içerik yalnız JS ile geliyor | Yüksek |
| GSC Sayfalar raporu | Hariç tutulma nedenleri | "Tarandı – dizine eklenmedi" veya "Bulundu – dizine eklenmedi" yığılması | Yüksek |
| HTTPS yönlendirmesi | `http://` sürümü | 301 ile https'e gitmiyor | Kritik |
| Karışık içerik | https sayfada `http://` kaynak | Var | Orta |
| URL parametreleri | `?utm`, `?sort`, oturum parametreleri | Parametreli kopyalar indekste | Orta |
| Sayfalama | Sayfalanmış sayfaların her biri kendi canonical'ını taşıyor mu? | Tüm sayfalar 1. sayfaya canonical veriyor | Orta |

## Bölüm 2 – Performans ve hız

| Metrik | İyi | İyileştirilmeli | Kötü | Önem (kötüyse) |
|---|---|---|---|---|
| LCP | ≤ 2,5 sn | 2,5–4 sn | > 4 sn | Yüksek |
| INP | ≤ 200 ms | 200–500 ms | > 500 ms | Yüksek |
| CLS | ≤ 0,1 | 0,1–0,25 | > 0,25 | Orta |
| TTFB | < 0,8 sn | 0,8–1,8 sn | > 1,8 sn | Orta |
| FCP | ≤ 1,8 sn | 1,8–3 sn | > 3 sn | Orta |

Önce saha verisini (CrUX, PageSpeed Insights saha bölümü, 75. yüzdelik) kullan. Saha verisi yoksa Lighthouse laboratuvar değerini al ve "lab" diye etiketle.

**İncelenecek nedenler:**
- **LCP öğesi:** Görselse `fetchpriority="high"`, `preload`, doğru boyut, WebP/AVIF formatı; ilk ekrandaki görselde `loading="lazy"` olmamalı.
- **Render'ı engelleyen kaynaklar:** `<head>` içindeki senkron CSS/JS. Kritik CSS satır içine alınmalı, scriptler `defer`/`async` olmalı.
- **Kullanılmayan CSS/JS:** Coverage oranı > %50 ise "orta".
- **Uzun görevler (> 50 ms):** Üçüncü taraf scriptleri (chat, analytics, reklam, harita); harita gibi öğeler etkileşimde yüklenmeli.
- **CLS nedenleri:** `width`/`height` değeri olmayan görsel ve iframe'ler, geç gelen bannerlar, `font-display` eksikliği.
- **Görseller:** Gereğinden büyük boyut (gösterilenin 2 katından fazla), `srcset` eksikliği, eski format.
- **Cache ve aktarım:** Statik dosyalarda `Cache-Control: max-age ≥ 31536000` + sürümlü dosya adı, Brotli/Gzip sıkıştırma, HTTP/2 veya HTTP/3, CDN.
- **Sayfa ağırlığı:** Mobilde > 3 MB veya > 100 istek ise "orta".

## Bölüm 3 – Mobil uyumluluk

| Kontrol | Hata | Önem |
|---|---|---|
| `<meta name="viewport" content="width=device-width, initial-scale=1">` | Yok | Kritik |
| Yatay kaydırma (360 px) | Var | Yüksek |
| Dokunma hedefleri | < 48×48 px veya birbirine çok yakın | Orta |
| Metin boyutu | Gövde metni < 16 px | Orta |
| Interstitial / pop-up | Mobilde ana içeriği kapatıyor | Yüksek |
| Mobil/masaüstü içerik farkı | Mobilde önemli metin, link veya schema eksik | Yüksek |
| `tel:` ve WhatsApp linkleri | Çalışmıyor veya yanlış numara | Yüksek |
| Mobil PageSpeed | Performans puanı < 50 | Orta |

## Bölüm 4 – İçerik kalitesi (SEO tarafı)

| Kontrol | Nasıl | Hata | Önem |
|---|---|---|---|
| Yinelenen title/H1 | Örneklemdeki title ve H1'leri karşılaştır | Birden fazla sayfada aynı | Orta |
| Yinelenen gövde | Benzerlik > %80 (ör. yalnız şehir adı değişen sayfalar) | Var | Yüksek |
| İnce içerik | Önemli sayfada ana metin < ~300 kelime | Var | Orta |
| H1 | Sayfa başına tek H1 | Yok veya birden fazla | Orta |
| Başlık hiyerarşisi | H2→H3 sırası atlanmıyor | Atlanıyor veya başlık yalnız stil için kullanılmış | Düşük |
| Hedef sorgu | Title, H1, ilk paragraf ve URL'de doğal kullanım | Hiç geçmiyor veya aşırı tekrar | Orta |
| Kannibalizasyon | GSC'de aynı sorguda birden fazla URL | Var | Orta |
| Güncellik | Eski yıl, fiyat veya etkinlik; "son güncelleme" tarihi | Eski bilgi var | Orta |
| E-E-A-T | Yazar, uzmanlık, deneyim kanıtı, iletişim ve şirket bilgisi | Yok | Orta |
| Kalıp metin riski | Örneksiz, yerel ayrıntı içermeyen, tekrar eden cümleler | Yaygın | Orta |

## Bölüm 5 – On-page SEO

| Kontrol | Hedef | Hata | Önem |
|---|---|---|---|
| Title | Benzersiz, ~50–60 karakter, hedef sorgu başta, marka sonda | Eksik veya yinelenen | Yüksek |
| Title uzunluğu | – | < 30 veya > 65 karakter | Düşük |
| Meta description | Benzersiz, ~140–160 karakter, eylem çağrısı içeriyor | Eksik veya yinelenen | Orta |
| URL | Kısa, küçük harf, tireli, anlamlı | Büyük harf, `_`, ID, gereksiz parametre | Düşük |
| Türkçe karakterli URL | Kodlanmış hâli tutarlı mı? | Aynı sayfa iki biçimde erişilebilir | Orta |
| Görsel alt | İçerik görsellerinde açıklayıcı; dekoratif görselde `alt=""` | Eksik | Düşük–Orta |
| İç linkler | Önemli sayfaya ≥ 3 bağlamsal link | Yetim sayfa | Orta |
| Tıklama derinliği | ≤ 3 | Önemli sayfa > 3 tık uzakta | Orta |
| Anchor metni | Açıklayıcı | "tıklayın", "buraya" | Düşük |
| Schema varlığı | Site türüne uygun JSON-LD | Yok | Orta |
| Schema geçerliliği | Rich Results Test / validator.schema.org | Hata var | Orta |
| Schema doğruluğu | İşaretlenen bilgi sayfada görünüyor | Görünmeyen yorum, puan veya fiyat işaretlenmiş | Yüksek |
| Open Graph | `og:title`, `og:description`, `og:image` | Eksik | Düşük |

**Site türüne göre önerilen schema türleri:**
- Yerel hizmet: `LocalBusiness` (veya alt türü, ör. `TaxiService`), `Service`, `FAQPage`, `BreadcrumbList`.
- E-ticaret: `Product`, `Offer`, `AggregateRating` (yalnız gerçek ve sayfada görünen yorumlar için), `BreadcrumbList`.
- Yayın: `Article`/`BlogPosting`, `Person` (yazar), `Organization`.

## Bölüm 10 – Bağlantılar ve dış SEO

| Kontrol | Nasıl | Hata | Önem |
|---|---|---|---|
| Kırık iç link | Örneklemdeki tüm `<a href>` linklerin durum kodu | 4xx/5xx | Yüksek |
| Kırık dış link | Dış linklerin durum kodu | 4xx/5xx | Düşük |
| Kırık kaynak | Görsel, CSS ve JS dosyaları | 4xx | Orta |
| Nofollow iç link | İç linklerde `rel="nofollow"` | Var | Düşük |
| Link sayısı | Sayfa başına link sayısı | > 300 | Düşük |
| Referans alan adları | GSC Bağlantılar, Bing, Ahrefs, Semrush, Moz, DataForSEO | Düşüş trendi veya rakiplerin çok gerisinde | Orta |
| Konu ve ülke uyumu | En güçlü 50 link | Çoğu alakasız | Orta |
| Anchor dağılımı | Marka / URL / genel / tam eşleşme oranları | Tam eşleşme > %30 | Orta |
| Zehirli kalıplar | Link çiftliği, hacklenmiş site, alakasız yabancı dil, sitewide footer linki | Belirgin bir spam saldırısı | Yüksek |
| Sosyal profiller | Sitedeki ikonların hedefleri | Ölü veya yanlış profil | Düşük |
| Link gap | Rakiplere link veren ama size vermeyen siteler | – | Fırsat olarak raporla |
