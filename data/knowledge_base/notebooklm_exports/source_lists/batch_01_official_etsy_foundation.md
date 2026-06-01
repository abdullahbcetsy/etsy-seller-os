# NotebookLM Kaynak Listesi — Batch 01
# Etsy Seller OS Temel Bilgi Kütüphanesi

```
BATCH NO      : 01
KAPSAM        : Etsy temel bilgi paketi — resmi kaynaklar
HAZIRLANMA    : 2026-05-13
DURUM         : Kullanıcı yüklemesi bekleniyor
KAYNAK TÜRÜ   : Yalnızca resmi Etsy kaynakları (5/5 güven)
NOTEBOOK ADI  : "Etsy Seller OS — Temel Kaynak Paketi 01"
```

---

## NASIL KULLANILIR

1. notebooklm.google.com adresine git
2. Yeni bir notebook oluştur: **"Etsy Seller OS — Temel Kaynak Paketi 01"**
3. Aşağıdaki her kaynağı sırayla ekle (URL veya kopyala-yapıştır)
4. Tüm kaynaklar yüklendikten sonra her bölümdeki soruyu NotebookLM'e sor
5. Yanıtı kopyala ve belirtilen klasöre kaydet
6. Dosya başına header bloğunu ekle (aşağıda şablon var)
7. İlgili Claude Code komutunu çalıştır

---

## EXPORT DOSYASI BAŞLIK ŞABLONU

Her export dosyasının başına şunu koy:

```
NOTEBOOKLM EXPORT
=================
BATCH        : 01
KONU         : [bu kaynağın konusu]
KAYNAK       : [hangi Etsy sayfası]
KAYNAK TÜRÜ  : resmi-etsy
GÜVEN SKORU  : 5/5
EXPORT TARİHİ: [tarih]
ÇALIŞTIRILACAK KOMUT: [aşağıda belirtiliyor]
```

---

## KATEGORİ 1 — ETSİ'YE BAŞLAMA

---

### Kaynak 1.1

```
BAŞLIK   : Etsy Seller Handbook — Getting Started
TÜR      : seller-handbook
URL/YOL  : etsy.com/seller-handbook adresine git
           Sol menüde veya ana içerikte "Getting Started" veya
           "Starting Your Shop" bölümünü bul
```

**Neden gerekli:**
Yeni başlayan kullanıcının ilk 7 gününde atacağı adımların resmi dayanağı. Shop adı kuralları, ödeme kurulumu, ilk listing gereksinimleri burada. Yanlış başlangıç sonradan düzeltilmesi zor sorunlara yol açıyor.

**NotebookLM'e sorulacak soru:**
> "Etsy'de yeni bir mağaza açarken hangi adımlar zorunludur? Shop adı seçiminde hangi kısıtlamalar var? İlk listing yayınlamadan önce ne tamamlanmış olmalı?"

**Beklenen çıktı:**
Adım adım mağaza açma süreci, kısıtlamalar ve zorunlu kurulum adımları listesi.

**Kaydet:**
`notebooklm_exports/text_summaries/getting_started_handbook_[tarih].md`

**Claude Code komutu:**
`/handbook-digest data/knowledge_base/notebooklm_exports/text_summaries/getting_started_handbook_[tarih].md`

---

### Kaynak 1.2

```
BAŞLIK   : Etsy Help Center — Selling on Etsy (Başlangıç)
TÜR      : help-center
URL/YOL  : help.etsy.com adresine git
           "Selling on Etsy" veya "Getting Started as a Seller" kategorisini bul
           İlk mağaza kurulumu, hesap gereksinimleri makalelerini aç
```

**Neden gerekli:**
Handbook genel rehber verir, Help Center spesifik "nasıl yapılır" adımlarını gösterir. Ödeme yöntemi kurulumu, kimlik doğrulama, banka bilgisi gibi operasyonel detaylar burada.

**NotebookLM'e sorulacak soru:**
> "Etsy satıcı hesabı açmak için hangi belgeler veya bilgiler gerekir? Ödeme yöntemi kurulumu zorunlu mu, mağaza yayınlamadan önce mi yapılmalı? Coğrafi kısıtlama var mı?"

**Beklenen çıktı:**
Operasyonel gereksinimler listesi, ödeme ve kimlik kurulum adımları.

**Kaydet:**
`notebooklm_exports/text_summaries/getting_started_helpcenter_[tarih].md`

**Claude Code komutu:**
`/handbook-digest data/knowledge_base/notebooklm_exports/text_summaries/getting_started_helpcenter_[tarih].md`

---

## KATEGORİ 2 — LİSTİNG OLUŞTURMA

---

### Kaynak 2.1

```
BAŞLIK   : Etsy Seller Handbook — Listings / Creating Great Listings
TÜR      : seller-handbook
URL/YOL  : etsy.com/seller-handbook
           "Listings" veya "Creating Your Listings" bölümünü bul
           Başlık, açıklama, fotoğraf, fiyat, kategori, tag konularını kapsa
```

**Neden gerekli:**
Listing'in her alanının nasıl doldurulacağı, karakter limitleri, fotoğraf gereksinimleri ve kategori seçimi resmi kurallarla burada. Bu bilgi /listing-audit komutunun temel kaynağı.

**NotebookLM'e sorulacak soru:**
> "Etsy listing başlığı için karakter limiti nedir ve Etsy'nin önerdiği başlık yapısı nedir? Tag sayısı ve tag başına karakter limiti nedir? Fotoğraf için minimum boyut ve maksimum adet nedir? Kategori seçimi SEO'yu etkiliyor mu?"

**Beklenen çıktı:**
Her listing alanı için teknik sınırlar, Etsy'nin önerdiği en iyi pratikler.

**Kaydet:**
`notebooklm_exports/text_summaries/listing_creation_handbook_[tarih].md`

**Claude Code komutu:**
`/handbook-digest data/knowledge_base/notebooklm_exports/text_summaries/listing_creation_handbook_[tarih].md`

---

### Kaynak 2.2

```
BAŞLIK   : Etsy Help Center — Creating and Managing Listings
TÜR      : help-center
URL/YOL  : help.etsy.com
           "Creating & Editing Listings" veya "Managing Your Listings" kategorisi
           Personalization alanı, varyasyon kurulumu, listing yenileme makaleleri
```

**Neden gerekli:**
Kişiselleştirme alanının nasıl açılacağı, varyasyonların nasıl kurulacağı ve listing'in 4 ayda bir yenileme mekanizması operasyonel detaylar içeriyor. Yeni başlayan bu adımları atlarsa kişiselleştirme siparişlerinde sorun çıkıyor.

**NotebookLM'e sorulacak soru:**
> "Listing'e personalization (kişiselleştirme) alanı nasıl eklenir? Varyasyon kurulumu nasıl yapılır, fiyat farkı varyasyona eklenebilir mi? Listing 4 ayda bir otomatik mi yenileniyor, yoksa manuel mi? Yenileme ücreti var mı?"

**Beklenen çıktı:**
Personalization kurulum adımları, varyasyon yapısı, yenileme mekanizması.

**Kaydet:**
`notebooklm_exports/text_summaries/listing_management_helpcenter_[tarih].md`

**Claude Code komutu:**
`/handbook-digest data/knowledge_base/notebooklm_exports/text_summaries/listing_management_helpcenter_[tarih].md`

---

## KATEGORİ 3 — SELLER POLİCY / HESAP RİSKİ

---

### Kaynak 3.1

```
BAŞLIK   : Etsy Seller Policy (Tam Metin)
TÜR      : legal
URL/YOL  : etsy.com/legal/sellers
           Sayfanın tamamını kopyala — hiçbir bölümü atlama
           Bu sayfa "Seller Policy" veya "Etsy Seller Agreement" başlığı taşır
```

**Neden gerekli:**
Hesap askıya alınma sebeplerinin büyük çoğunluğu bu politikanın ihlalinden kaynaklanıyor. /policy-guard komutunun birincil kaynağı. Yeni başlayan bu sayfayı okumadan listing açarsa risk altında.

**NotebookLM'e sorulacak soru:**
> "Etsy satıcı hesabının askıya alınmasına neden olan ihlaller nelerdir? Uyarı sistemi var mı yoksa doğrudan hesap kapatma mı yapılıyor? İtiraz süreci nasıl işliyor? Bekleyen ödemeler hesap askıya alınırsa ne olur?"

**Beklenen çıktı:**
Risk matrisi — hangi ihlal hangi sonucu doğurur, ceza ve itiraz süreci.

**Kaydet:**
`notebooklm_exports/text_summaries/seller_policy_legal_[tarih].md`

**Claude Code komutu:**
`/handbook-digest data/knowledge_base/notebooklm_exports/text_summaries/seller_policy_legal_[tarih].md`

---

### Kaynak 3.2

```
BAŞLIK   : Etsy Help Center — Policy Violations & Account Issues
TÜR      : help-center
URL/YOL  : help.etsy.com
           "Policy Violations" veya "Account Suspension" veya
           "Seller Protection" kategorisini bul
           İhlal bildirimi, hesap yönetimi makaleleri
```

**Neden gerekli:**
Legal sayfası kuralları koyar, Help Center ne olacağını ve nasıl çözüleceğini açıklar. İkisi birlikte tam resmi ortaya çıkarır.

**NotebookLM'e sorulacak soru:**
> "Etsy bir listing'i veya hesabı kaldırdığında satıcıya nasıl bildirim yapılır? Satıcı itiraz edebilir mi, süresi var mı? En yaygın policy ihlali sebepleri nelerdir?"

**Beklenen çıktı:**
İhlal bildirim süreci, itiraz yolu, yaygın ihlal listesi.

**Kaydet:**
`notebooklm_exports/text_summaries/policy_violations_helpcenter_[tarih].md`

**Claude Code komutu:**
`/handbook-digest data/knowledge_base/notebooklm_exports/text_summaries/policy_violations_helpcenter_[tarih].md`

---

## KATEGORİ 4 — HANDMADE POLİCY

---

### Kaynak 4.1

```
BAŞLIK   : Etsy Handmade Policy (Tam Metin)
TÜR      : legal
URL/YOL  : etsy.com/legal/sellers adresinde "Handmade" bölümü
           veya etsy.com/legal/handmade (varsa ayrı sayfa olabilir)
           "What can be sold on Etsy" veya "Handmade Policy" başlığı altındaki
           tam metni kopyala
```

**Neden gerekli:**
POD ve dış üretim modelleri için en kritik policy. "Designed by seller" ile "made by seller" arasındaki fark burada netleşiyor. Production partner zorunluluğu buradan kaynaklanıyor. /policy-guard komutunun ikinci birincil kaynağı.

**NotebookLM'e sorulacak soru:**
> "Etsy'nin 'handmade' tanımı nedir? Tasarım satıcıya ait ama üretim dışarıda yapılıyorsa bu handmade sayılır mı? Production partner olmadan dış üretim mümkün mü? POD (Print on Demand) modeli Etsy'nin handmade politikasına uyuyor mu?"

**Beklenen çıktı:**
Handmade tanımı, tasarımcı vs. üretici ayrımı, POD için geçerli kurallar.

**Kaydet:**
`notebooklm_exports/text_summaries/handmade_policy_legal_[tarih].md`

**Claude Code komutu:**
`/handbook-digest data/knowledge_base/notebooklm_exports/text_summaries/handmade_policy_legal_[tarih].md`

---

### Kaynak 4.2

```
BAŞLIK   : Etsy Help Center — Production Partners
TÜR      : help-center
URL/YOL  : help.etsy.com
           "Production Partners" veya "Using a Production Partner" makalesini bul
           Production partner ekleme adımları, zorunluluk koşulları
```

**Neden gerekli:**
Handmade policy'nin operasyonel uygulaması. Production partner'ı listing'e nasıl ekleyeceğin, ne zaman eklemen gerektiği ve eklememenin sonuçları burada. POD satıcısı için zorunlu bilgi.

**NotebookLM'e sorulacak soru:**
> "Production partner Etsy listing'ine nasıl eklenir? Eklenmezse ne olur? Birden fazla production partner olabilir mi? Production partner bilgisi müşteriye görünür mü?"

**Beklenen çıktı:**
Production partner kurulum adımları, zorunluluk koşulları, müşteri görünürlüğü.

**Kaydet:**
`notebooklm_exports/text_summaries/production_partner_helpcenter_[tarih].md`

**Claude Code komutu:**
`/handbook-digest data/knowledge_base/notebooklm_exports/text_summaries/production_partner_helpcenter_[tarih].md`

---

## KATEGORİ 5 — FEES VE PRİCİNG

---

### Kaynak 5.1

```
BAŞLIK   : Etsy Fees & Payments Policy (Tam Metin)
TÜR      : legal
URL/YOL  : etsy.com/legal/fees
           Sayfanın tamamını kopyala
           Listing fee, transaction fee, payment processing, offsite ads
           bölümlerinin tamamı dahil
```

**Neden gerekli:**
/product-validation komutunun kar marjı hesabının tek güvenilir kaynağı. Transaction fee'nin kargo dahil mi hesaplandığı, offsite ads zorunluluk eşiği, payment processing oranları — bunlar yanlış bilinirse tüm fiyatlandırma hatalı kurulur.

**NotebookLM'e sorulacak soru:**
> "Etsy'nin listing ücreti nedir ve ne zaman alınır? Transaction fee yüzde kaçtır ve hangi tutara uygulanır — sadece ürün fiyatına mı, kargo dahil toplam tutara mı? Payment processing ücreti nedir? Offsite Ads ne zaman zorunlu hale gelir ve komisyon oranı nedir?"

**Beklenen çıktı:**
Her ücret kaleminin tam tanımı, hesaplama mantığı, zorunluluk koşulları.

**Kaydet:**
`notebooklm_exports/text_summaries/fees_policy_legal_[tarih].md`

**Claude Code komutu:**
`/handbook-digest data/knowledge_base/notebooklm_exports/text_summaries/fees_policy_legal_[tarih].md`

---

### Kaynak 5.2

```
BAŞLIK   : Etsy Help Center — Fees & Billing
TÜR      : help-center
URL/YOL  : help.etsy.com
           "Fees & Billing" kategorisini bul
           "Understanding Your Fees", "Payment Account", "Bill" makaleleri
```

**Neden gerekli:**
Legal sayfası ücretleri tanımlar, Help Center'da gerçek hesap görünümü ve fatura mantığı açıklanıyor. Payment Account bakiyesi nasıl çalışır, ödeme ne zaman yapılır, fatura döngüsü ne.

**NotebookLM'e sorulacak soru:**
> "Etsy Payment Account nasıl çalışır? Satış geliri ne zaman ödeme hesabına geçer, ne zaman banka hesabına transfer edilebilir? Aylık fatura dönemi var mı? Negatif bakiye oluşursa ne olur?"

**Beklenen çıktı:**
Payment Account mekanizması, transfer süresi, fatura döngüsü.

**Kaydet:**
`notebooklm_exports/text_summaries/fees_billing_helpcenter_[tarih].md`

**Claude Code komutu:**
`/handbook-digest data/knowledge_base/notebooklm_exports/text_summaries/fees_billing_helpcenter_[tarih].md`

---

## BATCH 01 ÖZET TABLOSU

| # | Kaynak | Tür | Klasör | Komut |
|---|--------|-----|--------|-------|
| 1.1 | Handbook — Getting Started | seller-handbook | text_summaries/ | /handbook-digest |
| 1.2 | Help Center — Selling on Etsy | help-center | text_summaries/ | /handbook-digest |
| 2.1 | Handbook — Listing Creation | seller-handbook | text_summaries/ | /handbook-digest |
| 2.2 | Help Center — Listings | help-center | text_summaries/ | /handbook-digest |
| 3.1 | Seller Policy (tam metin) | legal | text_summaries/ | /handbook-digest |
| 3.2 | Help Center — Policy Violations | help-center | text_summaries/ | /handbook-digest |
| 4.1 | Handmade Policy (tam metin) | legal | text_summaries/ | /handbook-digest |
| 4.2 | Help Center — Production Partners | help-center | text_summaries/ | /handbook-digest |
| 5.1 | Fees Policy (tam metin) | legal | text_summaries/ | /handbook-digest |
| 5.2 | Help Center — Fees & Billing | help-center | text_summaries/ | /handbook-digest |

**Toplam:** 10 kaynak · Hepsi resmi Etsy · Hepsi 5/5 güven · Hepsi /handbook-digest ile işlenecek

---

## BATCH 01 TAMAMLANDIKTAN SONRA

Tüm 10 kaynak işlendikten sonra şunu çalıştır:

```
/knowledge-synthesizer
```

Boş bırakarak çalıştır — KB durum raporu üretir. Hangi konuların kapandığını, hangi boşlukların kaldığını gösterir. Batch 02 planı bu rapora göre hazırlanır.

---

## BATCH 02 ADAYI (HENÜZ HAZIRLANMADI)

Batch 01 tamamlandıktan sonra şu kategoriler için Batch 02 hazırlanacak:
- Etsy SEO ve arama algoritması
- Etsy Ads
- Shipping politikaları
- Customer service ve Star Seller kriterleri
- Intellectual property / trademark

Batch 02 listesi `/knowledge-synthesizer` durum raporu çıktısına göre oluşturulacak.
