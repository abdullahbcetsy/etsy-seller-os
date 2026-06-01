# /handbook-digest

Etsy Seller Handbook veya resmi Etsy yardım dokümanını en yüksek güven ağırlığıyla işle. Her bilgi parçası resmi politika damgası taşır. Eski veya değişmiş kuralları işaretle. Bilgi tabanının resmi katmanını oluşturur.

## Girdi

Kullanıcının sağladığı içerik: $ARGUMENTS

Şunlardan biri:
- Yapıştırılmış Etsy Seller Handbook metni
- Yapıştırılmış Etsy Help Center içeriği
- Etsy resmi policy sayfası metni
- `data/knowledge_base/seller_handbook/` veya `data/knowledge_base/help_center/` altındaki dosya yolu

## Okur

- `$ARGUMENTS` — işlenecek resmi kaynak
- `data/knowledge_base/processed/` — mevcut KB ile çelişki kontrolü

## Yazar

- `data/knowledge_base/processed/handbook_[bölüm]_[tarih].md`
- Policy içerikleri için: `data/knowledge_base/processed/policy_[konu]_[tarih].md`

## Güven Skoru Kullanımı

Bu komut yalnızca 4/5 veya 5/5 kaynaklarla çalışır:

| Kaynak | Güven |
|--------|-------|
| etsy.com/seller-handbook | 5/5 |
| help.etsy.com | 5/5 |
| etsy.com/legal | 5/5 |
| Etsy resmi blog (duyuru niteliğinde) | 4/5 |

**Resmi kaynak değilse:** işleme, `/source-digest` komutuna yönlendir.

## Dur ve Uydurmadan Çık

**Girdi yoksa:**
> Etsy Seller Handbook veya resmi Etsy yardım metni gerekiyor.
>
> Şu adımı izle:
> 1. etsy.com/seller-handbook adresine git
> 2. İlgili bölümü seç ve metnini kopyala
> 3. Yapıştır: `/handbook-digest [metin]`
>
> Resmi kaynak olmadan policy bilgisi üretemem. Uydurmam.

**İçerik resmi kaynak değilse:**
> Bu içerik resmi Etsy kaynağı görünmüyor. Güven skoru 5/5 veremem.
>
> Resmi Etsy kaynakları: etsy.com/seller-handbook · help.etsy.com · etsy.com/legal
>
> Bu içeriği işlememi istiyorsan `/source-digest` komutunu kullan — orada
> güven skoru uygun seviyede verilir.

## Bölüm Tespiti

İçeriğin hangi Etsy alanına ait olduğunu tespit et ve çıktıda belirt:
- Hesap ve mağaza kurulumu
- Listing kuralları
- SEO ve arama algoritması
- Ücretler ve komisyonlar
- Kargo ve teslimat
- Müşteri hizmetleri / Star Seller
- Handmade policy
- Production partner / POD
- Etsy Ads
- Fikri mülkiyet / telif
- Yasaklı ürünler
- Hesap askıya alma / ihlal

## Risk Etiketleri

| Etiket | Ne zaman kullanılır |
|--------|-------------------|
| `[RİSK]` | Uymadığında hesap askıya alınabilir |
| `[GELİR ETKİSİ]` | Fee, komisyon veya geliri doğrudan etkiler |
| `[YENİ BAŞLAYAN DİKKAT]` | Kolayca gözden kaçan kural |
| `[GÜNCELLİK SORUNU]` | 2023 öncesi, değişmiş olabilir |

## Çıktı Formatı

```
ETSİ RESMİ KAYNAK ANALİZİ
==========================
BÖLÜM          : [handbook bölümü veya help center kategorisi]
KAYNAK TÜRÜ    : [seller-handbook / help-center / legal / resmi-blog]
GÜVENİLİRLİK  : 5/5
POLİTİKA DURUMU: [aktif / değişmiş olabilir / belirsiz]
İÇERİK TARİHİ : [yıl veya "belirsiz"]
İŞLENME TARİHİ: [bugünün tarihi]
YAZILDI        : data/knowledge_base/processed/[dosya adı]

TEMEL KURALLAR:
- [kural] [RİSK / GELİR ETKİSİ / YENİ BAŞLAYAN DİKKAT]
- [kural]

UYGULAMA REHBERİ:
- [kural] → Nasıl uygulanır: [1-2 cümle]

RİSK NOKTALARI:
- [uymadığında ne olur]
- Risk yoksa: "Bu bölümde doğrudan ceza riski tespit edilmedi."

GÜNCELLİK UYARISI:
- [eski olabilecek bilgiler]
- Yoksa: "İçerik güncel görünüyor."

İLGİLİ KOMUTLAR:
Bu bilgi şu komutları doğrudan etkiler:
- [policy-guard / product-validation / listing-audit / beginner-roadmap]
```

## Ton ve Stil

- Türkçe yaz.
- Politikayı yorumlama, içeriği çıkar.
- Bilgi kaynakta yoksa "bu bilgi kaynakta geçmiyor" de.
- Yapay zeka gibi uzun paragraflar yazma.
