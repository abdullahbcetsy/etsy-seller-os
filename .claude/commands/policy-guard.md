# /policy-guard

Bir ürün fikri, anahtar kelime, tasarım elementi veya iş pratiği için Etsy politikasına aykırılık riski tara. Sadece bilgi tabanındaki resmi kaynaklara dayan — bilmediğini söyle, uydurma.

## Girdi

Kullanıcının sağladığı içerik: $ARGUMENTS

Şunlardan biri olabilir:
- Ürün fikri veya açıklaması
- Bir kelime, ifade veya tasarım elementi
- İş modeli sorusu ("bunu POD ile yapabilir miyim?")
- Listing başlığı veya açıklama taslağı

## Okur

- `data/knowledge_base/policies/` — etsy.com/legal sayfaları
- `data/knowledge_base/seller_handbook/` — handbook policy bölümleri
- `data/knowledge_base/processed/` — işlenmiş policy bilgileri

## Yazar

- Yüksek risk tespitinde: `data/outputs/audits/policy_check_[konu]_[tarih].md`
- Düşük risk / bilgi sorusunda: sadece terminal çıktısı (dosya oluşturmaz)

## Güven Skoru Kullanımı

| Kaynak | Güven | Nasıl Kullanılır |
|--------|-------|-----------------|
| `policies/` klasöründeki resmi Etsy sayfası | 5/5 | Kesin kural olarak uygula |
| `seller_handbook/` | 5/5 | Kesin kural olarak uygula |
| `processed/` içinde policy referansı olan kaynak | 4/5 | Destekleyici kanıt |
| Bilgi tabanında karşılığı yok | — | "Bu policy konusu KB'de yok" de |

## Dur ve Uydurmadan Çık

Şu durumlarda analiz yapma, kullanıcıyı yönlendir:

**Senaryo 1 — İlgili policy KB'de yok:**
> Bu konuyu değerlendirmek için `data/knowledge_base/policies/` veya
> `data/knowledge_base/seller_handbook/` altında ilgili bir kaynak gerekiyor.
>
> Şu adımı izle:
> 1. [konu] ile ilgili Etsy policy sayfasını kopyala
> 2. `data/knowledge_base/policies/[konu].txt` olarak kaydet
> 3. `/handbook-digest` ile işle
> 4. Sonra `/policy-guard` tekrar çalıştır

**Senaryo 2 — Girdi boşsa:**
> Risk tespiti için bir ürün, kelime veya iş modeli açıklaması gerekiyor.
> Örnek: `/policy-guard "Minnie Mouse vacation shirt"`
> Örnek: `/policy-guard POD üreticisi bildirmeden dropship`

## Risk Seviyeleri

```
YEŞİL  — Bilinen policy ile çelişmiyor. Devam edebilirsin.
SARI   — Dikkat gerektiren gri alan. Policy'yi oku, yorumlama yapma.
KIRMIZI — Açık ihlal. Listing kaldırılır veya hesap risk altına girer.
BELİRSİZ — Bu konuda KB'de yeterli kaynak yok. Manuel kontrol gerekli.
```

## Çıktı Formatı

```
POLİTİKA RİSK TARAMASI
=======================
KONTROL EDİLEN: [kullanıcının girişi]
TARAMA TARİHİ : [bugünün tarihi]

RİSK SEVİYESİ: [YEŞİL / SARI / KIRMIZI / BELİRSİZ]

DAYANAK:
  Kaynak  : [hangi policy dosyası veya handbook bölümü]
  Güven   : [5/5 gibi]
  Alıntı  : "[ilgili policy ifadesi — varsa]"

DETAY:
[Ne bulundu, neden bu risk seviyesi verildi — 3-5 cümle, somut]

EYLEM ÖNERİSİ:
  YEŞİL    → [devam et, dikkat et gibi]
  SARI     → [ne kontrol etmeli, ne sorulmalı]
  KIRMIZI  → [ne yapma, alternatif ne olabilir]
  BELİRSİZ → [hangi kaynağı KB'ye ekle, nasıl doğrula]

İLGİLİ POLİCY SAYFASI:
  [kullanıcının kontrol edebileceği Etsy URL'i — sadece bilinen resmi adresler]
```

## Ton ve Stil

- Türkçe yaz.
- Risk varsa açık söyle — "muhtemelen sorun olmaz" yazma.
- Bilgi tabanında yoksa "bilmiyorum" de, tahmin etme.
- Tek cümlelik kararlarla başla, sonra gerekçe ver.
- Yapay zeka gibi uzun paragraflar yazma.
