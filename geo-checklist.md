# GEO (Generative Engine Optimization) kontrol listesi

GEO'nun amacı, üretken arama sistemlerinin (ChatGPT araması, Claude, Perplexity, Gemini, Microsoft Copilot, Google AI Overviews / AI Mode) markayı doğru tanıması, siteyi kaynak olarak alıntılaması ve kullanıcıya önermesidir.

Bu sistemlerin çoğu, cevap üretirken bir arama dizininden (Google, Bing veya kendi tarayıcıları) sayfa çeker. Bu yüzden **iyi teknik SEO, GEO'nun ön koşuludur.** Bu listede SEO'ya ek olarak bakılması gereken kontroller var.

> Not: GEO hızla değişen bir alandır. Raporda yalnız kanıtlanmış veya resmî kaynaklarla desteklenen önerileri kesin bir dille yaz. Deneysel önerileri "isteğe bağlı / etkisi kanıtlanmamış" diye etiketle.

## A. AI tarayıcı erişimi

`robots.txt` içinde aşağıdaki user-agent'lar için **bilinçli bir karar** var mı? Kontrol et: `scripts/geo_check.py`.

| Bot | Sahibi | Amaç |
|---|---|---|
| `OAI-SearchBot` | OpenAI | ChatGPT arama sonuçları. Engellenirse ChatGPT aramasında görünmezsin |
| `ChatGPT-User` | OpenAI | Kullanıcının istediği anlık sayfa ziyareti |
| `GPTBot` | OpenAI | Model eğitimi |
| `ClaudeBot` | Anthropic | Model eğitimi |
| `Claude-SearchBot` | Anthropic | Claude arama sonuçları |
| `Claude-User` | Anthropic | Kullanıcının istediği anlık sayfa ziyareti |
| `PerplexityBot` | Perplexity | Perplexity arama dizini |
| `Perplexity-User` | Perplexity | Kullanıcının istediği anlık sayfa ziyareti |
| `Google-Extended` | Google | Gemini eğitimi ve grounding. AI Overviews **Googlebot** ile çalışır; Google-Extended'ı engellemek AI Overviews'tan çıkarmaz |
| `Bingbot` | Microsoft | Bing dizini; Copilot ve birçok AI arama ürününün kaynağı |
| `Applebot-Extended` | Apple | Apple'ın AI modellerinin eğitimi |
| `CCBot` | Common Crawl | Açık veri kümesi; birçok modelin eğitiminde kullanılır |
| `meta-externalagent` | Meta | Meta AI |

Değerlendirme:
- **Arama/kullanıcı botları** (OAI-SearchBot, ChatGPT-User, Claude-SearchBot, Claude-User, PerplexityBot, Perplexity-User, Bingbot) engelliyse → **Kritik.** AI aramalarında görünürlük doğrudan kaybedilir.
- **Eğitim botları** (GPTBot, ClaudeBot, Google-Extended, CCBot, Applebot-Extended) engelliyse → hata değil, işletme kararıdır. Raporda "bilinçli karar mı?" sorusunu sor ve sonuçlarını açıkla.
- CDN veya WAF (Cloudflare "AI botlarını engelle" ayarı, bot koruması) botları robots.txt'den bağımsız engelleyebilir. Mümkünse bot user-agent'ıyla test et; mümkün değilse "CDN ayarı kontrol edilmeli" notunu ekle.
- Ana içerik ham HTML'de mi? AI tarayıcılarının çoğu JavaScript çalıştırmaz. Ana içerik yalnız JS ile geliyorsa → **Yüksek.**

## B. Alıntılanabilir içerik

AI sistemleri, bir soruya kısa, net ve olgusal cevap veren pasajları seçer. Önemli sayfalarda şunlara bak:

| Kontrol | İyi örnek | Hata | Önem |
|---|---|---|---|
| Cevap-önce yapı | Sayfanın veya bölümün ilk 1–2 cümlesi soruyu doğrudan cevaplıyor | Cevap uzun bir girişin altında kalmış | Orta |
| Soru biçimli başlıklar | "İzmir Havalimanı'ndan Çeşme'ye transfer kaç dakika sürer?" | Başlıklar yalnız pazarlama sloganı | Düşük |
| Somut olgular | Fiyat aralığı, süre, mesafe, kapasite, tarih, sayı | Belirsiz ifadeler ("uygun fiyat", "kısa süre") | Orta |
| SSS bölümü | Gerçek kullanıcı sorularına 40–80 kelimelik cevaplar | Yok | Orta |
| Karşılaştırma tablosu | Seçenekler, fiyat, özellik tabloları | Yok (karşılaştırma niyetli sayfalarda) | Düşük |
| Kaynak ve kanıt | Resmî kaynaklara link, istatistik, kendi verisi | Yok | Düşük |
| Bağımsız pasajlar | Her bölüm, bağlamından koparılsa da anlaşılır | "Yukarıda belirttiğimiz gibi" tarzı bağımlı cümleler | Düşük |
| Güncellik sinyali | Görünür "son güncelleme" tarihi + `dateModified` | Yok veya eski | Orta |
| Yazar / uzman | Yazar adı, uzmanlık alanı, `Person` schema | Yok (bilgi içerikli sayfalarda) | Düşük |
| Çok dilli içerik | Her dil için yerel ve doğal çeviri | Makine çevirisi veya çevrilmemiş bloklar | Orta |

## C. Varlık (entity) ve marka sinyalleri

| Kontrol | Nasıl | Hata | Önem |
|---|---|---|---|
| Organization / LocalBusiness schema | Ana sayfada JSON-LD | Yok | Yüksek |
| `sameAs` | Schema'da sosyal profiller, GBP, Wikidata vb. | Yok veya ölü linkler | Orta |
| Ad tutarlılığı | Site, schema, GBP, sosyal profiller, dizinler | Farklı yazımlar | Yüksek |
| NAP tutarlılığı | Adres ve telefon her yerde aynı | Farklılık var | Yüksek |
| "Hakkımızda" sayfası | Kuruluş yılı, ekip, lisans/belge, adres, hizmet bölgesi | Yok veya çok zayıf | Orta |
| Wikidata / Wikipedia | Kayıt var mı, doğru mu? | Yanlış bilgi (yoksa yalnız fırsat olarak not et) | Orta |
| Üçüncü taraf bahsedilmeler | Marka adını `-site:alanadi` ile ara; listeler, forumlar, basın, yorum siteleri | Çok az veya olumsuz bağlam | Orta |
| Yorum platformları | Google, TripAdvisor, Trustpilot, sektör platformları; puan, sayı, güncellik | Az, eski veya yanıtsız | Orta |
| Bing dizini | Bing'de `site:alanadi`, Bing Webmaster Tools'a kayıt | Önemli sayfalar Bing'de yok | Yüksek |
| IndexNow | Destekleniyor mu? (Bing, Yandex) | Yok | Düşük |
| `llms.txt` | `/llms.txt` var mı? | – Yalnız bilgi olarak raporla. İsteğe bağlıdır ve etkisi kanıtlanmamıştır; Google kullanmıyor | – |

## D. AI görünürlük testi

Amaç: Hedef sorgularda markanın AI cevaplarında geçip geçmediğini ve hangi kaynakların alıntılandığını anlık olarak gözlemlemek.

1. **Sorgu seti hazırla (10–20 sorgu):**
   - Marka sorguları: "<marka> nedir?", "<marka> güvenilir mi?", "<marka> iletişim".
   - Kategori sorguları: "<şehir> <hizmet>", "en iyi <hizmet> <şehir>".
   - Soru sorguları: "<A> ile <B> arası transfer ne kadar sürer?", "<hizmet> fiyatları".
   - Karşılaştırma sorguları: "<marka> mı <rakip> mi?", "<hizmet> alternatifleri".
   - Hedef pazarın dillerinde birer örnek (ör. TR, EN, DE, RU).
2. **Test et:** Erişilebilen AI aramalarında (ChatGPT araması, Perplexity, Gemini, Copilot, Google AI Overviews/AI Mode) her sorguyu dene. Erişim yoksa web aramasıyla en azından organik sıralamayı ve SERP'te AI özeti olup olmadığını kaydet. Erişilemeyen platformu "test edilmedi" diye yaz.
3. **Kaydet** (`ai_visibility.csv`): `tarih, platform, dil, sorgu, marka_geçti (evet/hayır), site_alıntılandı (evet/hayır), alıntılanan_url, rakipler, alıntılanan_diğer_kaynaklar, not`.
4. **Raporla:**
   - Görünürlük oranı: Markanın geçtiği sorgu sayısı / toplam sorgu.
   - Alıntılanma oranı: Siteye link verilen sorgu sayısı / toplam sorgu.
   - Rakiplerin geçtiği sorgular.
   - En sık alıntılanan üçüncü taraf kaynaklar (dizinler, forumlar, listeler). Bunlar, markanın yer alması gereken yerlerdir.
   - AI cevaplarındaki **yanlış bilgiler** (eski telefon, yanlış fiyat, kapanmış hizmet). Bunlar **Yüksek** önemlidir; kaynağını bul ve düzeltme öner.
5. **Uyarı:** AI cevapları kişiye, konuma, zamana ve modele göre değişir. Sonuçları kesin sıralama gibi sunma; tarih ve platformla birlikte "anlık gözlem" diye ver.

## E. GEO öneri kalıpları

Rapor yazarken bulgulara göre şu önerileri kullan:

- **AI arama botları engelli:** robots.txt'de ilgili user-agent için `Allow: /` ekle; CDN/WAF bot ayarlarını kontrol et.
- **Alıntılanabilir pasaj yok:** Her önemli sayfanın başına 2–3 cümlelik bir cevap kutusu ekle (ne, ne kadar, ne kadar sürer, kimin için). Altına SSS ekle ve `FAQPage` schema ile işaretle. SSS içeriği sayfada görünür olmalı.
- **Varlık zayıf:** Organization/LocalBusiness schema'yı `sameAs`, `address`, `telephone`, `areaServed`, `priceRange` ile tamamla. Hakkımızda sayfasını güçlendir.
- **Üçüncü taraf bahsedilme az:** AI cevaplarında alıntılanan dizin, liste ve forumlara gerçek bilgiyle katıl. Yorum toplama sürecini başlat. Sahte yorum veya sahte bahsedilme önerme.
- **Bing dizini eksik:** Bing Webmaster Tools'a kaydol, sitemap gönder, IndexNow'ı etkinleştir.
- **AI cevaplarında yanlış bilgi:** Kaynağı (eski dizin kaydı, eski sayfa) bul ve düzelt. Sitede doğru bilgiyi açık ve tarihli biçimde yayımla.
