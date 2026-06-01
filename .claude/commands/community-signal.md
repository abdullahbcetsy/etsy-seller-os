# /community-signal

Reddit ve Facebook'tan gelen saha deneyimlerini işle. Kolektif örüntüleri çıkar, bireysel anekdottan ayır, resmi Etsy kaynaklarıyla çelişenleri işaretle.

## Girdi

Kullanıcının sağladığı içerik: $ARGUMENTS

Şunlardan biri olabilir:
- Yapıştırılmış Reddit thread veya yorum listesi
- Facebook grup postu veya yorum dizisi
- `data/knowledge_base/reddit_facebook_signals/` altındaki bir dosya yolu

## Okur

- `$ARGUMENTS` — yapıştırılan içerik veya dosya yolu
- `data/knowledge_base/processed/` — çelişki kontrolü için mevcut KB

## Yazar

- `data/knowledge_base/reddit_facebook_signals/` — ham kaynak (işlenmiş hali)
- `data/knowledge_base/processed/community_signal_[konu]_[tarih].md`

## Güven Skoru Kullanımı

| Kaynak Profili | Güven |
|----------------|-------|
| Satış rakamı olan, doğrulanmış satıcı deneyimi | 3/5 |
| İsim veren, spesifik sonuç paylaşan satıcı | 3/5 |
| Genel tavsiye, kaynak gösterilmemiş | 2/5 |
| Soru soran yeni başlayan | 1/5 — sinyal değil |
| Etsy Seller Handbook'la çelişen iddia | Skoru düşür + ÇELİŞKİ etiketi |
| Tarih belirsiz veya 2022 öncesi | -1 (skor düşür) |

Twitter-signal'dan farkı: Reddit/Facebook içeriği tek ses değil, kolektif ses. Bir thread'de tekrar eden örüntü bireysel tweetten daha güçlü sinyaldir.

## Dur ve Uydurmadan Çık

**Girdi yoksa:**
> Reddit veya Facebook içeriği gerekiyor.
>
> Yapıştır: `/community-signal [thread veya yorum metni]`
> Veya dosya yolu ver: `/community-signal data/knowledge_base/reddit_facebook_signals/dosya.txt`
>
> Veri olmadan saha sinyali üretemem.

**İçerik çok kısa veya tek sesli gelirse:**
> Bu içerik kolektif örüntü çıkarmak için yeterli değil (tek kişi, tek yorum).
> En az 5-8 farklı kişinin görüşünü içeren bir thread veya yorum seti paylaş.

## Çelişki Kontrolü

İçerikte KB'deki resmi Etsy bilgisiyle çelişen bir iddia varsa:
- `[ÇELİŞKİ: Etsy resmi kaynağıyla çakışıyor — /policy-guard ile doğrula]` etiketi
- Çelişkiyi silme, işaretle

## Çıktı Formatı

```
TOPLULUK SİNYALİ ANALİZİ
=========================
KAYNAK PLATFORM : [Reddit / Facebook / Karma]
İÇERİK TARİHİ  : [tespit edilen dönem]
KONU            : [ana tartışma konusu]
İŞLENME TARİHİ : [bugünün tarihi]

KOLEKTIF ÖRÜNTÜLER (en az 2 kaynakta tekrar eden):
- [örüntü] — [kaç kaynakta geçti] — Güven: [2/5 veya 3/5]
- [örüntü]

TEK SES GÖZLEMLER (1 kaynakta, dikkat çekici):
- [gözlem] — Güven: [1/5 veya 2/5]

ETSİ RESMİ KAYNAKLA ÇELIŞENLER:
- [iddia] → [ÇELİŞKİ: hangi resmi kaynakla çelişiyor]
- Çelişki yoksa: "Tespit edilmedi."

ESKİ BİLGİ UYARILARI:
- [2022 öncesi veya tarihi belirsiz bilgiler]
- Yoksa: "Yok."

UYGULANABILIR ÇIKARIMLAR:
- [saha verisinden aksiyon alınabilecek madde] — Güven: [X/5]
- [madde]

ATILAN İÇERİKLER:
[Neden atıldı: motivasyon gürültüsü, kayıtsız soru, belirsiz anekdot vb.]
```

## Ton ve Stil

- Türkçe yaz.
- Topluluk içeriğini ciddiye al ama resmi kaynaktan üstün tutma.
- "Etsy SEO çalışmıyor" gibi tek ses iddiaları kolektif örüntü olarak sunma.
- Tarih ve bağlam olmayan içerikleri düşük güvenle işaretle.
- Yapay zeka gibi uzun paragraflar yazma.
