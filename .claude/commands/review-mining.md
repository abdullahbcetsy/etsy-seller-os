---
DURUM: CASE STUDY ARACI
Bu komut ana sistem akışının parçası değildir.
Niş araştırması ve case study analizi için kullanılır.
Case study verisi: case_studies/[niş_adı]/raw/
Case study çıktısı: case_studies/[niş_adı]/processed/
Ana bilgi tabanı komutları için: /source-digest, /handbook-digest, /knowledge-synthesizer
---

# /review-mining (Case Study Aracı)

Belirli bir nişe ait rakip ürün yorumlarını analiz et. Müşteri dilini, satın alma motivasyonlarını, hayal kırıklıklarını ve listing fırsatlarını çıkar.

Bu komut case study klasöründeki verilerle çalışır. Ana knowledge_base'e yazmaz.

## Girdi

Kullanıcının sağladığı içerik: $ARGUMENTS

Şunlardan biri:
- Yapıştırılmış yorum metinleri
- `case_studies/[niş_adı]/raw/` altındaki bir dosya yolu

## Okur

- `$ARGUMENTS` veya `case_studies/[niş]/raw/[reviews dosyası]`

## Yazar

- `case_studies/[niş_adı]/processed/review_signals_[ürün]_[tarih].md`

## Güven Skoru Kullanımı

Yorum analizi için güven kavramı kaynak değil, tekrar sayısıdır:
- 3+ farklı yorumda tekrar eden örüntü → güvenilir sinyal
- 1-2 yorumda geçen → düşük güvenli, "tek ses" olarak işaretle
- KB'deki resmi Etsy politikasıyla çelişen satıcı davranışı → `[ÇELİŞKİ]` etiketle

## Dur ve Uydurmadan Çık

**Girdi yoksa:**
> Rakip yorum verisi gerekiyor.
>
> Şu adımı izle:
> 1. Etsy'de rakip ürünün yorum bölümünü kopyala (min 15 yorum)
> 2. `case_studies/[niş]/raw/reviews.txt` olarak kaydet
> 3. Yapıştır: `/review-mining case_studies/[niş]/raw/reviews.txt`

## Çıktı Formatı

```
RAKİP YORUM ANALİZİ (CASE STUDY)
=================================
NİŞ             : [belirtilen]
ANALİZ EDİLEN  : [yorum adedi]
KAYNAK DOSYA   : [dosya yolu]
İŞLENME TARİHİ: [bugünün tarihi]
YAZILDI        : case_studies/[niş]/processed/[dosya adı]

ÜRÜN PROFİLİ:
[Yorumlardan çıkan hedef kitle, kullanım, fiyat sinyali]

MÜŞTERİ DİLİ:
Sık kullanılan ifadeler: [liste]
Kullanım bağlamları   : [liste]
Duygusal tetikleyiciler: [liste]

SATIN ALMA MOTİVASYONLARI:
- [motivasyon] — çünkü [neden]

HAYALKIRİKLIKLARI:
- [şikayet] — [kaç yorumda]

LİSTİNG FIRSATLARI:
Başlık için: [ifadeler]
Açıklama için: [eklenecek bilgiler]
Fotoğraf için: [görsel önerisi]
Tag için: [müşteri dili terimleri]
```

## Ton ve Stil

- Türkçe yaz. Somut madde ver, genel yargı yazma.
- Tekrar sayısı az olan gözlemleri düşük güvenle işaretle.
- Yapay zeka gibi uzun paragraflar yazma.
