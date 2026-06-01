# RAKİP LİSTİNG ANALİZİ

```
ANALİZ EDİLEN LİSTİNG : 5
KATEGORİ              : Personalized Wooden Tumbler Gift
KAYNAK DOSYA          : data/raw/competitors/listings/test_listings.txt
ÇAPRAZ KAYNAK         : data/processed/competitor_profiles/review_signals_test_wooden_tumbler.md
İŞLENME TARİHİ       : 2026-05-12
```

---

## 1. BAŞLIK PATTERNİ

### İlk Kelime Analizi (En Kritik Alan)

| Listing | İlk Kelime | İlk 40 Karakter |
|---------|------------|-----------------|
| #1 | Personalized | `Personalized Wooden Tumbler, Custom En` |
| #2 | Custom | `Custom Wooden Tumbler \| Personalized G` |
| #3 | Personalized | `Personalized Tumbler for Men, Engraved` |
| #4 | Gifts | `Gifts for Men Who Have Everything — Pe` |
| #5 | Engraved | `Engraved Wooden Tumbler \| Personalized` |

**Pattern:** 4 listing "Personalized", "Custom" veya "Engraved" ile başlıyor. Bunlar standart açılış kelimeleri — rakipler arasında hiç ayrıştırıcı değil.

Tek istisna Listing #4: **"Gifts for Men Who Have Everything"** ile açılıyor. İlk 40 karakterde ürün adı değil, müşteri problemi var. Bu listing tek başına farklı bir strateji izliyor.

### Başlık Yapısı (Genel Format)

```
[Ürün adı], [özellik], [hediye bağlamı 1], [hediye bağlamı 2], [ek bağlam]
```

Rakiplerin çoğu başlığı virgülle ayrılmış anahtar kelime yığını. Okunabilirlik düşük, tarama için optimize edilmiş.

---

## 2. ANAHTAR KELİME DAĞILIMI

### Hedef Kelimelerin Başlıkta Geçme Sıklığı

| Kelime | Başlıkta Geçiyor (# listing) | Tagde Geçiyor (# listing) |
|--------|------------------------------|---------------------------|
| personalized | 4 / 5 | 5 / 5 |
| wooden | 4 / 5 | 5 / 5 |
| tumbler | 5 / 5 | 5 / 5 |
| gift | 4 / 5 | 4 / 5 |
| husband | 3 / 5 | 4 / 5 |
| dad | 3 / 5 | 4 / 5 |
| boyfriend | 2 / 5 | 3 / 5 |
| **hard to shop for men** | **1 / 5** | **1 / 5** |

**Kritik bulgu:** "hard to shop for men" sadece 1 rakipte geçiyor (Listing #4) — ve o rakip bunu doğrudan başlık açılışına koymuş. Diğer 4 rakip bu müşteri problemini tamamen görmezden geliyor.

Review mining çıktısıyla çapraz kontrol: Yorum #6'da müşteri kendi ağzıyla bu ihtiyacı ifade etmişti. Rakiplerin neredeyse tamamı bu sinyali başlıklarına taşımamış.

---

## 3. FİYAT ANALİZİ

| Listing | Fiyat |
|---------|-------|
| #1 | $38.00 |
| #2 | $42.50 |
| #3 | $29.99 |
| #4 | $54.00 |
| #5 | $34.00 |

```
Alt bant     : $29.99  (Listing #3 — özellik odaklı açıklama, düşük fiyat)
Orta bant    : $34–42  (3 listing — geniş orta alan)
Üst bant     : $54.00  (Listing #4 — müşteri problemi ile açılıyor, en güçlü açıklama)
Medyan       : $38.00
```

**Fiyat–Strateji korelasyonu:**

Listing #4, en pahalı fiyatı hem en güçlü müşteri odaklı açıklama hem de "gifts for men who have everything" gibi ayrıştırıcı konumlandırmayla sunuyor. Listing #3, en ucuz fiyatı en teknik ve soğuk açıklamayla sunuyor ("holds 16oz, stainless steel interior").

**Tatlı nokta:** $38–42 arası. Bu aralıkta 3 rakip var, rekabet yoğun ama fiyat kabul edilebilir görünüyor.

**Giriş önerisi (yeni başlayan):** $34–38 ile başla, güçlü paket sunumu ve müşteri odaklı açıklamayla fark yarat. İlk 10 satış ve yorum sonrası $42–45'e çık.

---

## 4. İLK GÖRSEL STRATEJİSİ

| Listing | İlk Görsel Tipi | Boyut Referansı | Paket Görünümü |
|---------|----------------|-----------------|----------------|
| #1 | Düz ürün (beyaz bg) | Yok | Yok |
| #2 | Unboxing / paket | Yok | **Var (birincil görsel)** |
| #3 | Lifestyle (masa) | Kısmi (belirsiz) | Yok |
| #4 | Lifestyle (sabah kahvaltısı) | **Var (hissettiriyor)** | Yok |
| #5 | Düz ürün (beyaz bg) | Yok | İkinci görselde |

**Pattern:**
- 2 listing düz ürün fotoğrafıyla açılıyor → En yaygın ama en sıradan strateji
- 1 listing paket deneyimiyle açılıyor (Listing #2) → Review mining'de paketleme 3 yorumda geçiyordu, bu satıcı bunu ilk görsele taşımış
- 1 listing lifestyle ile açılıyor (Listing #4) → Bağlamı ilk anda kuruyor, boyut hissi veriyor

**Boyut referansı boşluğu:** 5 listing'in 4'ünde boyut referansı yok veya yetersiz. Review mining bulgusunu doğruluyor — bu sistematik bir açık.

**Paket görseli:** Sadece 1 listing birincil görselde paket sunuyor. Yorum analizinde paketleme 3 yorumda kritik satın alma faktörü olarak geçmişti. Listing düzeyinde bu sinyal büyük ölçüde değerlendirilmemiş.

---

## 5. AÇIKLAMA YAPISI ANALİZİ

### Müşteri Motivasyonu mu, Ürün Özelliği mi?

| Listing | Açılış Yaklaşımı | Odak |
|---------|-----------------|------|
| #1 | "Looking for the perfect personalized gift?" | Soru → ürün tanımı → keyword yığını |
| #2 | "Give the gift that keeps on giving — every single morning." | **Günlük kullanım → duygusal bağ → kişisel mesaj** |
| #3 | "Our engraved wooden tumbler is made from premium bamboo..." | Ürün özellikleri → teknik detay → sipariş talimatı |
| #4 | "You know that person who's impossible to shop for?" | **Müşteri problemi → empati → ürün çözüm olarak** |
| #5 | "Celebrate the best dad with a gift he'll actually use." | Duygu → kullanım vaadi → sipariş tarihi |

**Değerlendirme:**

- **#4 en güçlü açılış.** Müşteri problemini birinci cümlede soruyor. Rakibin sesini değil, alıcının zihnindeki sesi kullanıyor.
- **#2 ikinci en güçlü.** "Every single morning" — günlük kullanım = kalıcılık vaadi, daha önce yorumlarda da geçmişti.
- **#3 en zayıf.** İlk paragraf tamamen ürün spesifikasyonu. Satın alma motivasyonu yok, bağlam yok.
- **#1 orta.** Soru ile açıyor ama hemen jenerik ürün açıklamasına düşüyor.

**Bullet point kullanımı:** Hiçbir listing ilk paragrafta bullet kullanmıyor. Genellikle ikinci paragrafta başlıyor (bu veriden görülemiyor).

**Kargo taahhüdü:** Sadece Listing #5 açıklamada tarih vermiş ("Order by June 10"). Bu Babalar Günü sezonuna özel ama güven inşa eden bir taktik.

---

## 6. TAG STRATEJİSİ DERİNLEME

### Her Listingde Tekrar Eden Taglar (Zorunlu Taglar)

```
personalized tumbler     → 5/5
gift for him             → 5/5 (farklı varyantlarda)
wooden tumbler           → 5/5
engraved                 → 4/5
personalized gift        → 4/5
husband gift             → 4/5
```

Bu taglar her rakipte var. Yüksek rekabetli, olması şart ama tek başına görünürlük sağlamaz.

### Düşük Rekabetli Fırsat Taglar (1–2 Listingde Geçiyor)

| Tag | Kaç Listingde | Neden Fırsat |
|-----|---------------|--------------|
| `hard to shop for men` | **1/5** | Review'da müşteri diliyle geçti, rakipler görmezden geliyor |
| `gift from kids` | 1/5 | Babalar Günü alt segmenti — ayrı arama niyeti |
| `meaningful gift men` | 1/5 | Duygusal arama niyeti — jenerik taglardan farklı |
| `groomsmen gift` | 1/5 | Niş ama tekrarlayan satış fırsatı (düğün sezonu) |
| `just because gift` | **0/5** | Review'da geçti ("just because gift"), hiçbir rakip tag'e koymamış |

**"Just because gift" boşluğu:** Listing #6 yorumunda bu ifade açıkça geçmişti. 5 rakibin hiçbirinde bu tag yok. Anlık hediye satın alma davranışını yakalayan boş bir slot.

---

## 7. "HARD TO SHOP FOR MEN" SORUSUNA DOĞRUDAN YANIT

**Soru:** Rakipler bu müşteri problemini kullanıyor mu?

**Yanıt:** Neredeyse hayır.

- Listing #4 başlığını ve açıklamasını bu probleme inşa etmiş. Hem en pahalı hem de açıklama kalitesi en yüksek listing bu.
- Listing #4'ün taglarında `hard to shop for men` geçiyor — tek listing.
- Diğer 4 rakip bu problemi tamamen görmezden geçiyor. Jenerik "gift for him" / "unique gift" ile geçiştiriyor.

**Sonuç:** Bu müşteri problemi Etsy'deki rakiplerin büyük çoğunluğu tarafından değerlendirilmemiş bir konumlandırma açığı. Review mining bulgusunu doğruluyor.

---

## 8. REKABET BOŞLUĞU — SENIN FIRSATIN

| Boşluk | Kanıt | Öneri |
|--------|-------|-------|
| Başlık "hard to shop for men" ile açılmıyor | 4/5 rakip görmezden geliyor | Başlığını bu problem cümlesiyle aç |
| Boyut referanslı görsel yok | 4/5 listing'de eksik | İlk veya ikinci görsele ölçüm infografiği ekle |
| Paket deneyimi ilk görselde değil | 4/5 listing'de yok | Unboxing görselini ana fotoğraf yap |
| "Just because gift" tag boş | 5/5 listingde yok | Bu tagi koy, anlık alım segmentini yakala |
| Kargo taahhüdü sadece birinde | Sadece #5 | Özel gün yaklaşınca "arrives by [tarih]" mesajı ver |
| Açıklama ürün değil müşteri probleminden başlamıyor | 3/5 ürün odaklı açıklıyor | Listing #4 modelini al, kendi sesine uyarla |

---

## 9. KENDİ LİSTİNGİN İÇİN ÖZET STRATEJİ

**Başlık:**
```
Gifts for Men Who Have Everything — Personalized Wooden Tumbler,
Custom Engraved Gift for Husband, Dad, Boyfriend
```
İlk 40 karakterde müşteri problemi. Sonrasında anahtar kelimeler.

**Fiyat:** $38–42 ile başla. Paketle destekle, düşük fiyata değil değere oyna.

**Tag önceliği:**
- Zorunlu: `personalized tumbler`, `wooden tumbler`, `gift for him`, `husband gift`, `engraved gift`
- Fırsat: `hard to shop for men`, `just because gift`, `meaningful gift men`, `gifts for men who have everything`

**Görsel sırası:**
1. Unboxing / paket açılımı (rakiplerin zayıf noktası)
2. Gravür yakın çekim (kalite kanıtı)
3. Lifestyle — sabah kahve bağlamı (boyut hissi)
4. Boyut infografiği (şikayet önleme)
5. Düz ürün — açık gravür (katalog standart)

**Açıklama ilk cümlesi:**
```
"You know that person on your list who's impossible to shop for?
The one who already has everything? This one's for him."
```
Listing #4'ün modelini al, rakibin kopyası olmamak için kendi hikayeni ekle.

---

## SONRAKİ ADIM

```
/product-validate → "Personalized wooden tumbler" ürününü
                    talep + rekabet + karlılık + üretilebilirlik ekseninde değerlendir.
                    Bu analiz dosyasını input olarak kullan.
```
