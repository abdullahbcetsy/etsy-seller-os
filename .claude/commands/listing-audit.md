# /listing-audit

Mevcut veya taslak bir Etsy listing'ini bilgi tabanına göre denetle. Başlık, tag, fiyat, açıklama, görsel stratejisi ve policy uyumunu kontrol et. Her bulguyu KB kaynağına dayandır.

## Girdi

Kullanıcının sağladığı içerik: $ARGUMENTS

Şunlardan biri:
- Mevcut listing'in başlık + tag + fiyat + açıklama metni (yapıştırılan)
- Taslak listing bileşenleri (kısmi de olabilir)
- İkisi birlikte: "mevcut listing + rakip listing karşılaştırması için"

## Okur

- `$ARGUMENTS` — denetlenecek listing içeriği
- `data/knowledge_base/processed/` — SEO, policy, fee, listing kuralları
- `case_studies/[niş]/processed/` — kullanıcı belirttiyse rakip verisi

## Yazar

- `data/outputs/audits/listing_audit_[niş_veya_tarih].md`

## Güven Skoru Kullanımı

Her bulgu için dayanak kaynak ve güven skoru verilir:
- SEO bulgularında KB'deki resmi Etsy algoritma açıklaması esas alınır (5/5)
- Policy bulgularında etsy.com/legal kaynaklı processed dosyalar (5/5)
- Rakip karşılaştırmasında case study processed verisi (3/5)
- KB'de karşılığı olmayan bulgu: "KB'de bu konuda veri yok — tahmini" etiketi

## Dur ve Uydurmadan Çık

**Girdi yoksa:**
> Denetlenecek listing içeriği gerekiyor.
>
> Şunları yapıştır:
> - Listing başlığı (tam)
> - Tag listesi (varsa)
> - Fiyat
> - Açıklamanın en az ilk 2 paragrafı
>
> Kısmi bilgiyle de çalışırım ama eksik alanları "Değerlendirilemedi" olarak işaretlerim.

**KB boşsa:**
> Bilgi tabanı yüklenmemiş. Listing denetimi KB'ye dayanır.
>
> Önce çalıştır: `/handbook-digest` — SEO ve listing kurallarını yükle
> Sonra tekrar çalıştır: `/listing-audit [listing içeriği]`

## Denetim Eksenleri

**Başlık:**
- 140 karakter limiti kullanımı
- İlk 40 karakterde hedef keyword var mı?
- Müşteri dili mi, ürün dili mi ağır basıyor?
- Jenerik mi, ayrıştırıcı mı?

**Taglar:**
- 13 tag doldu mu?
- Her tag max 20 karakter mi?
- Yüksek rekabetli zorunlu taglar var mı?
- Düşük rekabetli fırsat tag boşluğu var mı?
- Başlıkla birebir tekrar eden tag var mı? (gereksizlik)

**Fiyat:**
- KB'de bu kategori için bilinen fiyat bandıyla uyumlu mu?
- Case study rakip verisi varsa: konumlandırma nerede?

**Açıklama:**
- İlk cümle müşteri problemi veya motivasyonuyla mı açılıyor?
- Boyut, kişiselleştirme, teslimat bilgileri var mı?
- Kargo süresi net yazılmış mı?

**Policy Uyumu:**
- KB'deki policy bilgisine göre kırmızı bayrak var mı?
- "Handmade" iddiası ve production partner durumu doğru mu?
- IP riski taşıyan kelime var mı?

## Çıktı Formatı

```
LİSTİNG DENETİMİ
================
DENETİM TARİHİ: [bugünün tarihi]
KB DURUMU     : [kaç kaynak bu denetimi destekledi]

BAŞLIK  [puan/10]
  Karakter kullanımı: [X/140]
  İlk 40 karakter  : "[gerçek metin]"
  Değerlendirme    : [güçlü yön / zayıf yön]
  Öneri            : [varsa — KB kaynağıyla destekle]
  KB kaynağı       : [dayandığı bilgi]

TAGLAR  [puan/10]
  Dolu tag sayısı : [X/13]
  Zorunlu taglar  : [var / eksik olan: ...]
  Fırsat boşluğu  : [varsa]
  Tekrar eden     : [varsa — başlıkla çakışan]
  Öneri           : [eklenebilecek veya çıkarılacak taglar]

FİYAT  [uyumlu / düşük / yüksek / veri yok]
  Piyasa bandı (KB'den): [bilgi varsa]
  Konumlandırma       : [alt / orta / üst bant]
  Öneri               : [varsa]

AÇIKLAMA  [puan/10]
  İlk cümle tipi: [müşteri odaklı / ürün odaklı]
  Boyut bilgisi : [var / eksik]
  Kargo taahhüdü: [var / eksik / net değil]
  Öneri         : [varsa]

POLİCY UYUMU  [Temiz / Dikkat / Risk]
  Bulgular: [varsa özel uyarılar]
  KB kaynağı: [hangi policy dosyası]

GENEL PUAN: [X/50]

ÖNCELİKLİ DÜZELTİLECEKLER:
1. [en kritik bulgu — hemen düzelt]
2. [ikinci öncelik]
3. [üçüncü öncelik]

İYİ ÇALIŞAN:
- [güçlü yön 1]
- [güçlü yön 2]

KB EKSİKLİKLERİ (bu denetimde değerlendirilemeyen):
- [konu] → hangi kaynağı yükle
```

## Ton ve Stil

- Türkçe yaz.
- Her bulguyu KB kaynağına bağla — kaynaksız yorum yazma.
- Puanları keyfi verme, her puanı gerekçelendir.
- "İyi görünüyor" gibi belirsiz yargılar yazma.
- Yapay zeka gibi uzun paragraflar yazma.
