---
name: full-site-audit
description: Bir web sitesinin SEO ve GEO (Generative Engine Optimization) odaklı uçtan uca denetimini yapar. 10 başlığı kapsar: teknik SEO, performans, mobil, içerik, on-page SEO, UX, güvenlik, yerel SEO/GEO, erişilebilirlik, bağlantılar/dış SEO. Her başlığı puanlar, kanıtlı bulgular ve öncelikli bir düzeltme planıyla Türkçe rapor üretir. "Site denetimi", "website audit", "full site audit", "SEO denetimi", "GEO analizi", "AI aramalarında görünürlük", "ChatGPT/Perplexity/AI Overviews'ta çıkmıyoruz", "sitemi baştan sona kontrol et", "sitede neler bozuk" gibi isteklerde kullan. Yalnız tek bir başlık istenirse (ör. yalnız GEO, yalnız backlink) yalnız ilgili bölümü çalıştır.
---

# Full Site Audit – SEO + GEO odaklı web sitesi denetimi

Amaç: Siteyi kanıta dayalı biçimde denetlemek. İki soruya cevap vermek:

1. **SEO:** Arama motorları siteyi tarayabiliyor, dizine ekleyebiliyor ve doğru sorgularda üst sıralara koyabiliyor mu?
2. **GEO:** ChatGPT, Claude, Perplexity, Gemini, Copilot ve Google AI Overviews gibi üretken arama sistemleri markayı tanıyor, siteyi kaynak olarak alıntılıyor ve öneriyor mu?

Her bulgu **URL + kanıt + etki + çözüm** biçiminde kaydedilir. Sonuçta site sahibine uygulanabilir, önceliklendirilmiş bir yapılacaklar listesi verilir.

## Dosyalar

| Dosya | Ne zaman okunur |
|---|---|
| `references/seo-checklist.md` | 1, 2, 3, 4, 5 ve 10. bölümlerde ayrıntılı kontrol ve eşik değerleri için |
| `references/geo-checklist.md` | 4 ve 8. bölümlerde ve her GEO analizinde (AI tarayıcıları, alıntılanabilirlik, varlık sinyalleri, AI görünürlük testi) |
| `references/report-template.md` | Raporu yazmadan hemen önce |
| `scripts/site_check.py` | Teknik SEO ön taraması (durum kodları, yönlendirme, canonical, robots, sitemap, hreflang, meta, H1, güvenlik başlıkları) |
| `scripts/geo_check.py` | GEO ön taraması (AI tarayıcı izinleri, llms.txt, schema türleri, sameAs, SSS, tarih sinyalleri) |
| `scripts/score.py` | `findings.csv` dosyasından bölüm puanlarını ve genel puanı hesaplar |

Scriptler yalnız `requests` ve `beautifulsoup4` ister. Ortamda dış sitelere istek engelliyse scriptleri çalıştırmaya zorlama; aynı kontrolleri WebFetch, tarayıcı araçları veya Playwright ile yap.

## 0. Başlamadan önce

1. **Kapsamı netleştir.** Kullanıcı söylemediyse makul bir varsayımla devam et ve varsayımı raporun başına yaz.
   - Alan adı, dil sürümleri, alt alan adları.
   - Site türü: hizmet/rezervasyon, e-ticaret, yayın, yerel işletme. Yerel işletme veya rezervasyon sitesiyse 6. ve 8. bölümler ağırlık kazanır.
   - Hedef pazar ve hedef sorgular: Kullanıcıdan 5–10 ana sorgu al, yoksa siteden çıkar (ana hizmet + şehir, marka adı, karşılaştırma sorguları).
   - Erişilebilen veriler: Google Search Console, GA4, Bing Webmaster, PageSpeed/CrUX, backlink aracı, Google Business Profile. Bağlı bir connector varsa onu kullan. Yoksa açık kaynaklarla devam et ve rapora "veri yok, şu araçla doğrulanmalı" notunu ekle.
2. **Örneklem belirle.** Ana sayfa + her şablon türünden en az 2 sayfa (kategori, hizmet/ürün, blog, iletişim, rezervasyon/sepet) + sitemap'ten rastgele 20–50 URL. Büyük sitelerde şablon bazlı örneklem yeterlidir; raporda bunu belirt.
3. **Ön taramayı çalıştır** (ağ izin veriyorsa):
   ```bash
   python3 scripts/site_check.py https://alanadi.com --max-urls 50 --out audit/alanadi
   python3 scripts/geo_check.py https://alanadi.com --out audit/alanadi
   ```
   Çıktılar: `site_check.json`, `geo_check.json`, `findings.csv` (otomatik bulgular). Bu bulgular başlangıç noktasıdır. Her birini elle doğrula ve gerekirse önem derecesini düzelt.
4. **Kanıt topla, tahmin etme.** Her bulgu için HTTP durum kodunu, ilgili HTML parçasını, ölçüm değerini veya ekran görüntüsünü kaydet. Doğrulayamadığın bulguyu "doğrulanamadı" diye işaretle.

Çalışma klasörü: `audit/<alanadi>/` altında `findings.csv`, `site_check.json`, `geo_check.json`, `screenshots/`.

`findings.csv` sütunları: `bolum,alt_baslik,url,kanit,onem,cozum,efor,sorumlu`
(`bolum` 1–10, `onem` kritik/yuksek/orta/dusuk, `efor` S/M/L, `sorumlu` gelistirici/icerik/pazarlama.)

---

## 1. Teknik SEO

Kontrol et: 404 sayfaları ve soft 404, 301/302 yönlendirmeleri ve zincirler, canonical, robots.txt, XML sitemap, hreflang, indekslenebilirlik (meta robots, X-Robots-Tag, GSC Sayfalar raporu), HTTPS ve karışık içerik.
Ayrıntılar ve hata eşikleri: `references/seo-checklist.md` → Bölüm 1.

## 2. Performans ve hız

Saha verisini (CrUX, 75. yüzdelik) önce kullan. Eşikler: **LCP ≤ 2,5 sn, INP ≤ 200 ms, CLS ≤ 0,1**, TTFB < 0,8 sn. Mobil ve masaüstünü ayrı ölç. LCP öğesini, uzun görevleri, boyutsuz medyayı, görsel formatlarını, kullanılmayan CSS/JS'i, render'ı engelleyen kaynakları ve cache/sıkıştırma ayarlarını incele.
Ayrıntılar: `references/seo-checklist.md` → Bölüm 2.

## 3. Mobil uyumluluk

360, 390 ve 768 px genişliklerde ekran görüntüsü al. Kontrol et: viewport, yatay kaydırma, dokunma hedefleri (≥ 48×48 px), 16 px altı metin, içeriği kapatan pop-up'lar, mobilde gizlenen önemli içerik (mobile-first indeksleme riski), `tel:` ve WhatsApp linklerinin çalışması.
Ayrıntılar: `references/seo-checklist.md` → Bölüm 3.

## 4. İçerik kalitesi (SEO + GEO)

- **SEO tarafı:** yinelenen ve ince içerik, H1–H6 yapısı, hedef sorgu kullanımı, kannibalizasyon, güncellik, E-E-A-T sinyalleri.
- **GEO tarafı:** Cevap-önce paragraflar, alıntılanabilir olgular (sayı, fiyat, süre, mesafe, tarih), SSS blokları, karşılaştırma tabloları, kaynak gösterimi, yazar/uzman bilgisi, düşük kaliteli kalıp metin riski.

Bir içeriğin AI ile yazıldığını kesin hüküm olarak söyleme. "Kalite riski" olarak raporla.
Ayrıntılar: `references/seo-checklist.md` → Bölüm 4 ve `references/geo-checklist.md` → Bölüm B.

## 5. On-page SEO

Kontrol et: title (benzersiz, ~50–60 karakter), meta description (~140–160 karakter), URL yapısı, görsel alt metinleri, iç linkler (yetim sayfa, tıklama derinliği ≤ 3), schema (JSON-LD türleri, zorunlu alanlar, sayfada görünmeyen bilgiyi işaretleme yasağı).
Ayrıntılar: `references/seo-checklist.md` → Bölüm 5.

## 6. Kullanıcı deneyimi (UX)

Kontrol et: menü ve navigasyon, dil değiştiricinin aynı sayfanın karşılığına gitmesi, okunabilirlik, ilk ekranda net CTA, formlar, rezervasyon/sepet akışı.
**Gerçek form gönderme, ödeme veya rezervasyon tamamlama.** Son onay adımından önce dur. Test gönderimi gerekiyorsa site sahibinden izin al.

## 7. Güvenlik

Kontrol et: SSL geçerliliği ve bitiş tarihi, TLS 1.2+, güvenlik başlıkları (HSTS, CSP, X-Content-Type-Options, X-Frame-Options/frame-ancestors, Referrer-Policy, Permissions-Policy), Safe Browsing ve GSC "Güvenlik sorunları", `site:` sorgusunda spam sayfalar, açıkta kalan `.git` / `.env` / yedek dosyaları, sürümü görünen eski CMS.
**Yalnız pasif ve herkese açık kontroller yap.** İstismar, kaba kuvvet, yük testi veya izinsiz zafiyet taraması yapma.

## 8. Yerel SEO ve GEO tutarlılığı

- **Yerel SEO:** Google Business Profile (kategori, saatler, hizmetler, fotoğraflar, yorumlar ve yanıt oranı), NAP tutarlılığı (site, schema, haritalar, dizinler), Apple/Yandex/Bing haritaları, yinelenen kayıtlar.
- **GEO:** AI tarayıcı erişimi, varlık (entity) netliği, `sameAs` bağlantıları, marka bilgisinin internet genelinde tutarlılığı, üçüncü taraf bahsedilmeler (forumlar, listeler, basın, yorum siteleri), Bing dizini (Copilot ve ChatGPT araması için), **AI görünürlük testi**.

AI görünürlük testinin yöntemi ve raporlanması: `references/geo-checklist.md` → Bölüm D. Test sonuçları anlık gözlemdir, model ve konuma göre değişir; raporda tarih ve platformla birlikte ver.

## 9. Erişilebilirlik

Ölçüt **WCAG 2.2 AA**. Otomatik tarama yap (axe-core veya Lighthouse) ve elle kontrol et. Bakılacaklar: renk kontrastı (metin ≥ 4.5:1, büyük metin ve arayüz ≥ 3:1), klavye ile kullanım ve görünür odak, `lang` özniteliği, landmark'lar, anlamlı link metinleri, ARIA'nın doğru kullanımı, form etiketleri ve hata mesajları.

## 10. Bağlantılar ve dış SEO

Kontrol et: kırık iç ve dış linkler, kırık kaynaklar, dahili link yapısı (hub–spoke, bağlamsal linkler), backlink kalitesi ve rakiplere göre fark, anchor text dağılımı, zehirli link kalıpları, sosyal profiller ve Open Graph etiketleri.
Disavow'u yalnız manuel işlem veya belirgin bir spam saldırısı varsa öner.
Ayrıntılar: `references/seo-checklist.md` → Bölüm 10.

---

## Önem derecesi ve puanlama

| Önem | Tanım | Puan etkisi |
|---|---|---|
| Kritik | Dizinlemeyi, güvenliği, dönüşümü veya AI tarayıcı erişimini doğrudan bozar | −20 |
| Yüksek | Sıralamayı, AI alıntılanmasını veya kullanıcıyı belirgin şekilde etkiler | −10 |
| Orta | Fark yaratır, acil değil | −5 |
| Düşük | İyileştirme önerisi | −2 |

Her bölüm 100 puandan başlar ve 0'ın altına inmez. Rapor iki özet puan verir:

- **SEO puanı:** 1, 2, 3, 4, 5 ve 10. bölümlerin ortalaması.
- **GEO puanı:** 4. bölüm (×1), 5. bölümün schema bulguları ve 8. bölüm (×1,5), ayrıca `geo_check.py` bulguları.
- **Genel puan:** 10 bölümün ortalaması.

Hesap için: `python3 scripts/score.py audit/alanadi/findings.csv`.
Site türüne göre ağırlık kullandıysan raporda açıkça yaz. Verisi olmayan bölümü puanlama dışı bırak ve "değerlendirilemedi" yaz.

## Rapor

`references/report-template.md` şablonunu kullan. Rapor Türkçe yazılır; bölüm sırası şablondaki gibidir.
Kullanıcı bir dosya biçimi belirtmediyse raporu paylaşılabilir bir belge olarak teslim et ve `findings.csv` dosyasını ayrıca ver.

## Kurallar

- Her iddiayı bir kanıta bağla. Ölçüm tarihini, cihazı ve aracı yaz.
- Sitede değişiklik yapma, form gönderme, ödeme veya rezervasyon tamamlama. Bunlar için açık izin iste.
- Güvenlik bölümünde yalnız pasif kontroller yap.
- Rakip ve üçüncü taraf siteler hakkında yalnız gözlemlenen olguları yaz; çıkarımları ayrıca belirt.
- Önerileri sitenin gerçek altyapısına göre ver (WordPress, Shopify, Webflow, statik site vb.). Altyapı bilinmiyorsa önce bunu tespit et.
- `llms.txt` gibi standartlaşmamış önerileri "isteğe bağlı, etkisi kanıtlanmamış" diye etiketle. Google'ın bunu kullanmadığını belirt.
