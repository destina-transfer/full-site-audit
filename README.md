# full-site-audit

**SEO ve GEO odaklı, 10 başlıklı web sitesi denetim skill'i: Claude için.**

Claude'a "bu siteyi denetle" dediğinizde siteyi 10 başlıkta inceler. Her bulguyu kanıtıyla kaydeder, bölümleri puanlar ve öncelikli bir düzeltme planıyla Türkçe rapor yazar. Klasik SEO'nun yanında **GEO (Generative Engine Optimization)** tarafını da kapsar: Siteniz ChatGPT, Claude, Perplexity, Gemini, Copilot ve Google AI Overviews tarafından taranabiliyor, anlaşılıyor ve alıntılanıyor mu?

> English summary: A Claude skill for full website audits with a strong SEO + GEO (AI search visibility) focus. 10 audit areas, evidence-based findings, scoring and a prioritised fix plan. Reports are written in Turkish; the checklists and scripts work for any site.

---

## Neleri denetler?

| # | Bölüm | Başlıca kontroller |
|---|---|---|
| 1 | Teknik SEO | 404 / soft 404, 301-302 zincirleri, canonical, robots.txt, XML sitemap, hreflang, indekslenebilirlik, HTTPS |
| 2 | Performans | Core Web Vitals (LCP, INP, CLS), TTFB, görsel, CSS/JS ve cache optimizasyonu |
| 3 | Mobil | Responsive tasarım, dokunma hedefleri, mobil hız, mobil kullanılabilirlik |
| 4 | İçerik | Yinelenen/ince içerik, H1-H6, anahtar kelime, güncellik, E-E-A-T, **alıntılanabilir içerik (GEO)** |
| 5 | On-page SEO | Title, meta description, URL, alt metinleri, iç linkler, schema |
| 6 | UX | Menü, navigasyon, okunabilirlik, CTA, formlar, rezervasyon süreci |
| 7 | Güvenlik | SSL, güvenlik başlıkları, zararlı yazılım, spam sayfalar, açıkta kalan dosyalar (yalnız pasif kontrol) |
| 8 | Yerel SEO + GEO | Google Business Profile, NAP, haritalar, dizinler, **AI tarayıcı erişimi, varlık sinyalleri, AI görünürlük testi** |
| 9 | Erişilebilirlik | WCAG 2.2 AA, kontrast, klavye, ekran okuyucu, ARIA, formlar |
| 10 | Bağlantılar | Kırık linkler, dahili link yapısı, backlink kalitesi, anchor text, zehirli linkler, sosyal profiller |

### GEO tarafında ne var?

- **AI tarayıcı erişimi:** robots.txt ve CDN/WAF ayarları OAI-SearchBot, ChatGPT-User, Claude-SearchBot, PerplexityBot, Bingbot gibi arama botlarını engelliyor mu? Eğitim botları (GPTBot, ClaudeBot, Google-Extended, CCBot) için bilinçli bir karar verilmiş mi?
- **Alıntılanabilir içerik:** cevap-önce paragraflar, SSS, somut olgular (fiyat, süre, mesafe), karşılaştırma tabloları, güncellik sinyalleri.
- **Varlık (entity) sinyalleri:** Organization/LocalBusiness schema, `sameAs`, NAP tutarlılığı, üçüncü taraf bahsedilmeler, Bing dizini, IndexNow.
- **AI görünürlük testi:** Hedef sorgularda markanın AI cevaplarında geçip geçmediği, siteye link verilip verilmediği, hangi rakiplerin ve kaynakların alıntılandığı. Sonuçlar `ai_visibility.csv` dosyasına kaydedilir.

---

## Kurulum

### Seçenek 1: Claude Code eklentisi olarak (önerilir)

```bash
/plugin marketplace add destina-transfer/full-site-audit
/plugin install full-site-audit@full-site-audit
```

### Seçenek 2: Claude Code'a elle kopyalama

```bash
git clone https://github.com/destina-transfer/full-site-audit.git
# Tüm projelerde kullanmak için:
cp -r full-site-audit/skills/full-site-audit ~/.claude/skills/
# Yalnız bir projede kullanmak için:
cp -r full-site-audit/skills/full-site-audit <proje>/.claude/skills/
```

### Seçenek 3: Claude uygulaması (claude.ai / masaüstü)

[Releases](../../releases) sayfasından `full-site-audit.skill` dosyasını indirin ve **Ayarlar → Capabilities → Skills** bölümünden yükleyin. Bu seçenek kurumunuzun ayarlarının izin vermesine bağlıdır. Alternatif olarak `skills/full-site-audit` klasörünü zip'leyip yükleyebilirsiniz.

### Scriptlerin gereksinimleri

```bash
pip install -r requirements.txt   # requests, beautifulsoup4
```

---

## Kullanım

Claude'a doğal dille söylemeniz yeterli:

- "https://ornek-site.com için full site audit yap"
- "Sitemin SEO ve GEO denetimini yap, rapor Türkçe olsun"
- "ChatGPT ve Perplexity'de neden çıkmıyoruz? Sadece GEO bölümünü çalıştır"
- "Yalnız teknik SEO ve kırık linkleri kontrol et"

### Scriptleri tek başına çalıştırma

```bash
cd skills/full-site-audit/scripts

# 1) Teknik + on-page SEO ön taraması
python3 site_check.py https://ornek-site.com --max-urls 50 --out ../../../audit/ornek-site

# 2) GEO ön taraması (önemli sayfaları da verin)
python3 geo_check.py https://ornek-site.com \
  --pages https://ornek-site.com/hizmetler https://ornek-site.com/iletisim \
  --out ../../../audit/ornek-site

# 3) Puanlar
python3 score.py ../../../audit/ornek-site/findings.csv
python3 score.py ../../../audit/ornek-site/findings.csv --skip 2 6 9 --weights 8=1.5
```

Örnek çıktı:

```
 #  Bölüm               Puan  K  Y  O  D
 1  Teknik SEO            48  1  2  2  1
 ...
 8  Yerel SEO ve GEO      51  1  2  1  2

SEO puanı:   79.3
GEO puanı:   67.0
Genel puan:  81.8
```

`findings.csv` sütunları: `bolum, alt_baslik, url, kanit, onem, cozum, efor, sorumlu`. Örnek dosya: [`examples/findings-example.csv`](examples/findings-example.csv).

Scriptlerin ürettiği bulgular **ön tespittir.** Claude bunları elle doğrular, performans, UX, erişilebilirlik, backlink ve AI görünürlük gibi scriptin yapamadığı kontrolleri ekler ve raporu yazar.

---

## Puanlama

| Önem | Tanım | Puan |
|---|---|---|
| Kritik | Dizinlemeyi, güvenliği, dönüşümü veya AI tarayıcı erişimini doğrudan bozar | −20 |
| Yüksek | Sıralamayı, AI alıntılanmasını veya kullanıcıyı belirgin şekilde etkiler | −10 |
| Orta | Fark yaratır, acil değil | −5 |
| Düşük | İyileştirme önerisi | −2 |

- **SEO puanı:** 1, 2, 3, 4, 5 ve 10. bölümlerin ortalaması.
- **GEO puanı:** 4, 5 ve 8. bölümlerin ağırlıklı ortalaması (8. bölüm ×1,5).
- **Genel puan:** 10 bölümün ortalaması.

---

## Depo yapısı

```
full-site-audit/
├── .claude-plugin/
│   ├── plugin.json            # Claude Code eklenti tanımı
│   └── marketplace.json       # /plugin marketplace add için
├── skills/full-site-audit/
│   ├── SKILL.md               # Skill'in ana talimatı
│   ├── references/
│   │   ├── seo-checklist.md   # Bölüm 1-5 ve 10 için ayrıntılı kontroller ve eşikler
│   │   ├── geo-checklist.md   # AI botları, alıntılanabilirlik, varlık, AI görünürlük testi
│   │   └── report-template.md # Rapor şablonu
│   └── scripts/
│       ├── common.py
│       ├── site_check.py      # Teknik + on-page SEO ön taraması
│       ├── geo_check.py       # GEO ön taraması
│       └── score.py           # Puan hesabı
├── examples/findings-example.csv
├── .github/workflows/check.yml
├── requirements.txt
├── CHANGELOG.md
└── LICENSE
```

---

## Güvenlik ve etik

- Scriptler yalnız herkese açık sayfaları `GET`/`HEAD` istekleriyle okur. Form göndermez, giriş yapmaz, zafiyet taraması veya yük testi yapmaz.
- Güvenlik bölümünde yalnız pasif kontroller yapılır (başlıklar, sertifika, herkese açık dosyalar).
- Skill; form gönderme, ödeme veya rezervasyon tamamlama gibi işlemleri açık izin olmadan yapmaz.
- Yalnız size ait veya denetleme izniniz olan siteleri tarayın. Büyük sitelerde `--max-urls` değerini makul tutun.

## Katkı

Hata bildirimi ve önerileriniz için issue açabilir veya pull request gönderebilirsiniz. GEO tarafındaki bot listesi ve öneriler hızla değiştiği için güncellemeler özellikle değerlidir; değişikliği `CHANGELOG.md` dosyasına ekleyin.

## Lisans

[MIT](LICENSE)

---

Hazırlayan: [Destina Transfer](https://destinatransfer.taxi)
