---
DURUM: CASE STUDY ARACI
Bu komut ana sistem akışının parçası değildir.
Niş araştırması ve case study analizi için kullanılır.
Case study verisi: case_studies/[niş_adı]/raw/
Case study çıktısı: case_studies/[niş_adı]/processed/
Ana bilgi tabanı komutları için: /source-digest, /knowledge-synthesizer, /listing-audit
---

# /competitor-analysis (Case Study Aracı)

Belirli bir nişteki rakip listing'leri başlık, tag, fiyat, görsel ve açıklama pattern'i açısından analiz et. Konumlandırma boşluklarını tespit et.

Bu komut case study klasöründeki verilerle çalışır. Ana knowledge_base'e yazmaz.

## Girdi

Kullanıcının sağladığı içerik: $ARGUMENTS

Şunlardan biri:
- Yapıştırılmış listing verileri (başlık + fiyat + tag + açıklama)
- `case_studies/[niş_adı]/raw/` altındaki listings dosyası yolu

## Okur

- `$ARGUMENTS` veya `case_studies/[niş]/raw/[listings dosyası]`
- `case_studies/[niş]/processed/` — varsa review_signals dosyası (çapraz kontrol için)

## Yazar

- `case_studies/[niş_adı]/processed/listing_analysis_[niş]_[tarih].md`

## Güven Skoru Kullanımı

Listing analizi için güven kavramı örneklem büyüklüğüdür:
- 10+ listing → güvenilir pattern
- 5-9 listing → yeterli, not düş
- 5 altı listing → "örneklem yetersiz" uyarısı ver

## Dur ve Uydurmadan Çık

**Girdi yoksa:**
> Rakip listing verisi gerekiyor. Min 5, ideal 10-15 listing.
>
> Her listing için şunları ekle: başlık, fiyat, taglar (varsa), açıklama ilk paragrafı.
> Kaydet: `case_studies/[niş]/raw/listings.txt`
> Çalıştır: `/competitor-analysis case_studies/[niş]/raw/listings.txt`

## Çıktı Formatı

```
RAKİP LİSTİNG ANALİZİ (CASE STUDY)
====================================
NİŞ                   : [belirtilen]
ANALİZ EDİLEN LİSTİNG: [adet]
KAYNAK DOSYA          : [dosya yolu]
İŞLENME TARİHİ       : [bugünün tarihi]
YAZILDI               : case_studies/[niş]/processed/[dosya adı]

BAŞLIK PATTERNİ:
Ortak yapı            : [format]
İlk 40 karakter trendi: [ne koyuyorlar]
En sık kelimeler      : [liste]
Konumlandırma açığı   : [kimsenin yapmadığı]

TAG STRATEJİSİ:
Her listingde olan (zorunlu): [liste]
1-2 listingde olan (fırsat) : [liste]
Hiçbirinde olmayan          : [liste]

FİYAT ANALİZİ:
Alt / orta / üst bant: [aralıklar]
Tatlı nokta          : [öneri]

GÖRSEL STRATEJİSİ:
[Veri varsa: ilk görsel tür dağılımı]

AÇIKLAMA YAPISI:
Baskın yaklaşım: [müşteri / ürün odaklı]

REKABET BOŞLUĞU:
- [somut fırsat 1]
- [somut fırsat 2]
```

## Ton ve Stil

- Türkçe yaz. Pattern ve sayı ver, genel yargı yazma.
- Her öneriyi gerekçeyle yaz.
- Yapay zeka gibi uzun paragraflar yazma.
