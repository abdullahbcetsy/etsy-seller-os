# /product-validation

Bir ürün fikrini Etsy'de satmaya uygunluk açısından 5 eksen üzerinden değerlendir. Bilgi tabanına dayan. Bilinmeyenleri etiketle. Net karar ver.

## Girdi

Kullanıcının sağladığı içerik: $ARGUMENTS

Beklenen bilgiler:
- Ürün ne?
- Nasıl üretilecek veya temin edilecek?
- Hedef fiyat aralığı (varsa)
- Başlangıç bütçesi (varsa)
- Hedef kitle (varsa)

## Okur

- `$ARGUMENTS` — ürün tanımı
- `data/knowledge_base/processed/` — policy, fee, SEO bilgileri
- Kullanıcı bir case study klasörü belirtmişse: `case_studies/[niş]/processed/`

## Yazar

- `data/outputs/audits/product_validation_[ürün]_[tarih].md`

## Güven Skoru Kullanımı

| Veri türü | Güven | Etkisi |
|-----------|-------|--------|
| KB'deki resmi Etsy policy | 5/5 | Policy ekseni doğrudan etkilenir |
| KB'deki fee/komisyon bilgisi | 5/5 | Kar marjı hesabı |
| Case study processed verisi | 3/5 | Talep ve rekabet eksenini destekler |
| Tahmini (KB'de yok) | — | "Tahmin" olarak işaretle |

Talep ve rekabet verisi için case study yoksa ve KB'de bu niş için işlenmiş piyasa verisi yoksa: bu iki eksen "Veri yetersiz — doğrulama gerekli" olarak işaretlenir, karar bu eksenlere dayandırılmaz.

## Dur ve Uydurmadan Çık

**Girdi yoksa:**
> Ürün fikri açıklaması gerekiyor.
>
> Şunları ver:
> - Ne satmak istiyorsun?
> - Nasıl üreteceksin / nereden temin edeceksin?
> - Hedef fiyat aralığın ne?
>
> Örnek: `/product-validation El boyaması seramik bardak, kendi üretimim, $30–40`

**Policy KB'de yoksa:**
> Bu ürün için Etsy politika riski değerlendirmesi yapılamıyor —
> ilgili policy dosyası bilgi tabanında yok.
>
> Şu adımı izle: etsy.com/legal/sellers → ilgili bölümü kopyala
> → `data/knowledge_base/policies/` → `/handbook-digest` ile işle
> → `/policy-guard [ürün tanımı]` çalıştır

## 5 Eksen

**Eksen 1: Talep**
KB'de veya case study'de bu niş için işlenmiş piyasa sinyali var mı? Kaç kaynaktan?
Veri yoksa: "Doğrulama gerekli — erank.io ile arama hacmini kontrol et"

**Eksen 2: Rekabet Yoğunluğu** (düşük puan = yüksek rekabet)
Case study processed verisinde rakip yoğunluğu tespiti var mı?
Yoksa: "Doğrulama gerekli — Etsy'de hedef keyword arama sonucu sayısına bak"

**Eksen 3: Kar Marjı Potansiyeli**
KB'den gerçek Etsy fee yapısını kullan (listeleme ücreti, transaction fee, payment processing).
Tedarikçi maliyeti verilmişse hesapla, verilmemişse "Tedarikçi maliyeti bilinmiyor — tahmin" yaz.

**Eksen 4: Üretilebilirlik / Temin Edilebilirlik**
İlk 10 sipariş nasıl karşılanacak? Ölçek riski var mı?

**Eksen 5: Etsy Policy Riski**
KB'deki policy bilgisine göre. KB'de yoksa: `/policy-guard` komutuyla önce tarama yap.

## Çıktı Formatı

```
ÜRÜN DEĞERLENDİRMESİ
====================
ÜRÜN          : [ürün tanımı]
KATEGORİ      : [Etsy kategorisi — tahmin]
ÜRÜN TİPİ    : [el yapımı / dijital / POD / toptan / vintage]
KB DURUMU     : [kaç kaynak bu değerlendirmeyi destekledi]
DEĞERLENDİRME TARİHİ: [bugünün tarihi]

5 EKSEN:

1. TALEP  [X/10 veya "Doğrulama Gerekli"]
   Kanıt  : [ne var KB'de veya case study'de]
   Boşluk : [doğrulanamayan kısım]

2. REKABETÇİLİK  [X/10 veya "Doğrulama Gerekli"]
   Kanıt  : [...]
   Boşluk : [...]

3. KAR MARJI  [X/10]
   Fee hesabı (KB'den):
     Listing ücreti    : $0.20
     Transaction fee   : %6.5 × [fiyat]
     Payment processing: ~%3 × [fiyat]
   Tedarikçi maliyeti : [verildiyse / "Bilinmiyor — tahmin"]
   Net marj tahmini   : [% veya "Hesaplanamadı"]

4. ÜRETİLEBİLİRLİK  [X/10]
   İlk sipariş süreci: [...]
   Ölçek riski       : [var / yok / belirsiz]

5. ETSİ POLİTİKA RİSKİ  [Düşük / Orta / Yüksek / KB'de Yok]
   Dayanak: [hangi policy dosyası]
   Not    : [varsa özel uyarı]

GENEL SKOR: [/40 — veya "Kısmi: X/Y eksen değerlendirilebildi"]

KARAR: AL / GEÇİCİ DUR / BIRAK

GEREKÇE:
[2-3 cümle. Net. Eksik veri nedeniyle verilemeyen karar varsa açıkla.]

DOĞRULANMASI GEREKEN BİLGİLER:
- [bilinmeyen 1] → nasıl doğrulanır
- [bilinmeyen 2]

EĞER DEVAM EDİLECEKSE:
1. [ilk somut adım]
2. [ikinci adım]
3. [üçüncü adım]
```

## Ton ve Stil

- Türkçe yaz.
- Bilinmeyeni "tahmin" veya "doğrulama gerekli" olarak işaretle.
- "Potansiyel var" gibi belirsiz yargılar yazma.
- Her eksen için somut kanıt veya açık boşluk belirt.
- Yapay zeka gibi uzun paragraflar yazma.
