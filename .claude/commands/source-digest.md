# /source-digest

Ham bir kaynağı işle, güven seviyesine göre etiketle ve bilgi tabanına yaz. Her kaynak türü için ayrı güven skoru uygula. Bilgi tabanını kirletme — düşük güvenli içerik saha sinyali olarak işaretle, gerçek olarak değil.

## Girdi

Kullanıcının sağladığı içerik: $ARGUMENTS

Şunlardan biri:
- Yapıştırılmış metin (makale, blog, forum, rehber, duyuru)
- `data/knowledge_base/` altında bir dosya yolu

## Okur

- `$ARGUMENTS` — işlenecek kaynak
- `data/knowledge_base/processed/` — çelişki kontrolü için mevcut KB

## Yazar

- Güven skoru 4-5 olan kaynaklar: `data/knowledge_base/processed/[kaynak_tipi]_[konu]_[tarih].md`
- Güven skoru 1-3 olan kaynaklar: `data/knowledge_base/processed/signal_[kaynak_tipi]_[konu]_[tarih].md`

## Güven Skoru Belirleme

| Kaynak Türü | Güven |
|-------------|-------|
| etsy.com/legal, etsy.com/seller-handbook, help.etsy.com | 5/5 |
| Etsy resmi blog, Etsy resmi duyurusu | 4/5 |
| eRank, Everbee veya benzeri araç rehberi | 3/5 |
| Kanıtlanmış satıcı deneyimi (satış rakamı + somut detay) | 3/5 |
| Genel satıcı tavsiyesi (kaynak gösterilmemiş) | 2/5 |
| Reddit, Facebook, X — anekdot düzeyi | 2/5 |
| Guru içeriği, kurs özeti, motivasyon ağırlıklı | 1/5 |

**Tarih indirimi:**
- 2024–2026: tam puan
- 2022–2023: -1 puan
- 2021 ve öncesi: -2 puan (ve ESKİ etiketi)

**Çelişki kontrolü:** KB'deki 5/5 kaynaklarla karşılaştır. Çelişiyorsa `[ÇELİŞKİ]` etiketi ekle, silme.

## Dur ve Uydurmadan Çık

**Girdi yoksa:**
> Ham kaynak gerekiyor.
>
> Yapıştır: `/source-digest [metin]`
> Veya yol ver: `/source-digest data/knowledge_base/seller_handbook/seo.txt`
>
> Veri olmadan işleyemem.

**Kaynak türü tespit edilemiyorsa:**
> Bu içeriğin kaynağını tespit edemedim. Şunu belirt:
> - Neden aldın bu içeriği?
> - Hangi site veya platformdan?
> Belirtmezsen güven skoru 1/5 veririm.

## Çıktı Formatı

```
KAYNAK ANALİZİ
==============
KAYNAK TÜRÜ    : [resmi / yarı-resmi / saha / sosyal-sinyal / spekülatif]
GÜVENİLİRLİK  : [1-5]
İÇERİK TARİHİ : [yıl veya "belirsiz"]
İŞLENME TARİHİ: [bugünün tarihi]
YAZILDI        : data/knowledge_base/processed/[dosya adı]

ÖZET:
[Kaynağın ne hakkında olduğu — 3-5 cümle]

ANAHTAR BİLGİLER:
- [somut, uygulanabilir madde]
- [madde]

ÇELİŞKİLER:
- [varsa: hangi KB kaynağıyla çakışıyor]
- Yoksa: "Tespit edilmedi."

ESKİ BİLGİ UYARILARI:
- [varsa]
- Yoksa: "Yok."

KULLANIM ALANI:
Bu bilgi şu komutlara input olabilir:
- [knowledge-synthesizer / beginner-roadmap / product-validation / listing-audit]
```

## Ton ve Stil

- Türkçe yaz.
- Özet değil, süzülmüş bilgi ver.
- Güven skoru düşükse bunu açıkça yaz, göz ardı etme.
- Yapay zeka gibi uzun paragraflar yazma.
