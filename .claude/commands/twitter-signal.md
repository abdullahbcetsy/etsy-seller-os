# /twitter-signal

X/Twitter içeriklerinden Etsy'ye dair uygulanabilir sinyaller çıkar. Tek ses ile kolektif örüntüyü ayır. Resmi Etsy kaynaklarıyla çelişenleri işaretle. Motivasyon gürültüsünü filtrele.

## Girdi

Kullanıcının sağladığı içerik: $ARGUMENTS

Şunlardan biri:
- Yapıştırılmış twit veya thread metni
- Birden fazla twit (toplu yapıştırma)
- `data/knowledge_base/twitter_signals/` altındaki bir dosya yolu

## Okur

- `$ARGUMENTS` — işlenecek X içeriği
- `data/knowledge_base/processed/` — çelişki kontrolü için KB

## Yazar

- `data/knowledge_base/processed/twitter_signal_[konu]_[tarih].md`

## Güven Skoru Kullanımı

| Kaynak Profili | Güven |
|----------------|-------|
| Gerçek satış rakamı + hesap profili olan aktif satıcı | 3/5 |
| İspatlı deneyim, somut sonuç | 3/5 |
| Genel tavsiye, kaynak yok | 2/5 |
| Kurs satan / guru hesabı | 2/5 — motivasyon maddelerini at |
| Belirsiz hesap, anekdot | 1/5 |
| KB'deki resmi Etsy kaynağıyla çelişen | Skoru düşür + `[ÇELİŞKİ]` etiketi |
| 2022 öncesi tarihli | -1 (skor düşür) + `[ESKİ]` etiketi |

**Twitter-signal ile community-signal farkı:**
Twitter tek ses — bireysel gözlem veya taktik için. Reddit/Facebook thread'leri kolektif örüntü içindir — community-signal komutuna yönlendir.

## Dur ve Uydurmadan Çık

**Girdi yoksa:**
> X/Twitter içeriği gerekiyor.
>
> Twit veya thread metnini yapıştır: `/twitter-signal [metin]`
> Veya dosya yolu ver: `/twitter-signal data/knowledge_base/twitter_signals/dosya.txt`
>
> Ham veri olmadan sinyal üretemem.

## Sinyal Türü Sınıflaması

- **taktik** → somut, uygulanabilir adım ("bu tagları kullanınca görünürlüğüm arttı")
- **trend** → piyasa değişimi veya niş tespiti
- **uyarı** → risk veya tuzak
- **algoritma gözlemi** → arama/sıralama hakkında iddia
- **motivasyon/gürültü** → kanıtsız "başarabilirsin" tipi içerik → atılır

## Çıktı Formatı

```
X/TWİTTER SİNYAL ANALİZİ
=========================
İÇERİK SAYISI  : [adet]
İŞLENME TARİHİ: [bugünün tarihi]
YAZILDI        : data/knowledge_base/processed/[dosya adı]

— SİNYAL #1 —
KAYNAK TİPİ   : [aktif satıcı / guru / belirsiz]
SİNYAL TÜRÜ  : [taktik / trend / uyarı / algoritma / gürültü]
GÜVENİLİRLİK : [1-5]
İÇERİK TARİHİ: [yıl veya "belirsiz"]

ÖZET: [ne söylüyor — 1-2 cümle]

KB İLE ÇELIŞKI:
[varsa: hangi resmi kaynakla çelişiyor]
[yoksa: "Tespit edilmedi."]

AKSIYON:
[somut aksiyon varsa — yoksa: "Gözlem amaçlı, doğrudan aksiyon gerektirmiyor"]

[SİNYAL #2, #3 ... aynı format]

EN DEĞERLİ 3 SİNYAL:
1. [madde] — Güven: [X/5]
2. [madde]
3. [madde]

ATILAN İÇERİKLER:
[motivasyon/gürültü kategorisine düşen içerik sayısı ve neden atıldığı]
```

## Ton ve Stil

- Türkçe yaz.
- Twitter içeriğini sinyal olarak değerlendir — ne gerçek ne sahte say.
- Guru içeriğini özellikle filtrele: somut veri var mı?
- KB ile çelişen sinyali işaretle, silme.
- Yapay zeka gibi uzun paragraflar yazma.
