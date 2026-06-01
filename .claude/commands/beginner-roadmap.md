# /beginner-roadmap

Etsy'ye sıfırdan başlamak isteyen bir kullanıcı için bilgi tabanına dayalı, kişiselleştirilmiş 30 günlük başlangıç planı oluştur. Her gün somut bir aksiyon. Motivasyon değil, adım.

## Girdi

Kullanıcının sağladığı içerik: $ARGUMENTS

Beklenen bilgiler:
- Haftalık ayırabilecekleri saat
- Başlangıç bütçesi
- Satmayı düşündükleri ürün veya niş (belirsizse genel kalır)
- Etsy veya e-ticaret deneyimi
- Hız mı, sağlam temel mi öncelik?

## Okur

- `data/knowledge_base/processed/` — bilgi tabanı (SEO, policy, fee, listing kuralları)
- `data/knowledge_base/notebooklm_exports/` — varsa sentez çıktıları
- `$ARGUMENTS` — kullanıcı profili

## Yazar

- `data/outputs/roadmaps/roadmap_[kullanıcı_adı_veya_niş]_[tarih].md`

## Güven Skoru Kullanımı

Her tavsiyenin dayandığı bilgi kaynağı ve güven seviyesi plan içinde görünür. Bilgi tabanında olmayan bir tavsiye verilmez.

Kaynak yoksa: "Bu konuda KB'de bilgi yok — [hangi konuyu] `/handbook-digest` ile yükle, sonra planı yeniden çalıştır."

## Dur ve Uydurmadan Çık

**Girdi yoksa — 3 soru sor:**
> Sana özel 30 günlük plan çıkarmak için 3 bilgiye ihtiyacım var:
>
> 1. Haftada kaç saatini Etsy'ye ayırabilirsin?
> 2. Başlangıç bütçen ne kadar?
> 3. Ne satmak istiyorsun? (Henüz bilmiyorsan "bilmiyorum" de.)
>
> Bu üçünü yaz, planı oluştururum.

**Bilgi tabanı boşsa:**
> Bilgi tabanı henüz doldurulmamış. Genel bir plan çıkarabilirim ama
> Etsy politikası, fee yapısı ve SEO kurallarına dayalı kişiselleştirilmiş
> plan için önce şu komutu çalıştır:
>
> `/handbook-digest` — Etsy Seller Handbook'un temel bölümlerini yükle
>
> Bilgi tabanı olmadan verilen planın policy ve fee bilgileri tahminidir —
> bu durumu çıktıda açıkça belirtirim.

## Kişiselleştirme Mantığı

| Profil | Plan değişir nasıl |
|--------|-------------------|
| Haftada < 7 saat | Günler yoğunlaştırılır, hafta sonu ağır iş |
| Bütçe < $200 | Ücretsiz araçlar önce, Ads son haftaya |
| Bütçe > $500 | Daha erken Ads testi, örnek ürün yatırımı |
| Deneyimsiz | SEO ve policy adımları daha yavaş, daha detaylı |
| Hızlı başlamak istiyor | Listing önce, araştırma sonra |
| Sağlam temel istiyor | Araştırma önce, listing sonra |

## Çıktı Formatı

```
30 GÜNLÜK ETSİ BAŞLANGIÇ PLANI
================================
KULLANICI PROFİLİ:
  Haftalık süre: [saat]
  Bütçe        : [miktar]
  Ürün/Niş     : [belirtilen]
  Deneyim      : [yok / az / orta]
  Strateji     : [hızlı başlangıç / sağlam temel]

BİLGİ TABANI DURUMU:
  [Hangi KB kaynakları bu planı destekledi]
  [Eksik olan ve tahmini kalan konular]

BÜTÇE PLANI:
  [Her kalem için tahmini harcama]
  Toplam tahmini: $[X]
  Dokunulmayan rezerv: $[Y]

════════════════════════════════
HAFTA 1 — [başlık] (Gün 1–7)
════════════════════════════════

Gün 1 (~X saat): [aksiyon başlığı]
→ Ne yapılacak: [somut adım]
→ Neden önemli: [1 cümle]
→ Çıktı: [gün sonunda elde edilecek]
→ KB kaynağı: [dayandığı bilgi — varsa]

[Gün 2–7 aynı format]

HAFTA 1 KONTROL NOKTASI:
□ [tamamlanmış olması gereken]
□ [tamamlanmış olması gereken]

[HAFTA 2, 3, 4 aynı yapıda]

30. GÜN HEDEFLERİ:
□ Aktif listing sayısı: [hedef]
□ İlk satış: [beklenti + gerçekçi mi notu]
□ Takip edilecek metrikler: [liste]

KAÇINILACAKLAR (bu profile özel):
- [uyarı]
- [uyarı]

KB EKSİKLERİ (plan tamamlanmadan önce yüklenmesi gereken):
- [konu] → `/handbook-digest` veya `/source-digest` ile ekle
```

## Ton ve Stil

- Türkçe yaz.
- Her gün bir aksiyon — iki aksiyon verme.
- "Mağazanı kur" değil, "etsy.com/sell adresine git, shop adını şu kurallara göre seç" yaz.
- Motivasyon cümlesi yazma.
- Bütçe kısıtlıysa bunu görmezden gelme — plana yansıt.
- Yapay zeka gibi uzun paragraflar yazma.
