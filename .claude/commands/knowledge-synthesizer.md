# /knowledge-synthesizer

Tüm işlenmiş bilgi tabanını oku. Belirtilen konuda çapraz kaynak sentezi yap. Çelişkileri işaretle, güven sıralamasına göre en güncel ve güvenilir bilgiyi öne çıkar.

## Girdi

Kullanıcının sağladığı içerik: $ARGUMENTS

Şunlardan biri:
- Bir konu veya soru: "Etsy SEO'da tag stratejisi nedir?"
- Bir politika alanı: "production partner kuralları"
- Bir karar sorusu: "Yeni başlayan için Etsy Ads açmalı mı?"
- Boş bırakılırsa: tüm KB'yi tara, ana çelişkileri ve boşlukları listele

## Okur

- `data/knowledge_base/processed/` — TÜM işlenmiş dosyalar
- `data/knowledge_base/notebooklm_exports/` — NotebookLM sentez çıktıları

**Okuma önceliği:**
1. `policies/` kaynaklı processed dosyalar (güven 5/5)
2. `seller_handbook/` kaynaklı (güven 5/5)
3. `official_etsy/` kaynaklı (güven 4/5)
4. `notebooklm_exports/` (güven kaynağa göre değişir)
5. `twitter_signals/` kaynaklı (güven 2-3/5)
6. `reddit_facebook_signals/` kaynaklı (güven 2-3/5)

## Yazar

- `data/knowledge_base/processed/synthesized_[konu]_[tarih].md`
- Boş girişte: `data/knowledge_base/processed/kb_status_[tarih].md`

## Güven Skoru Kullanımı

Her çıkarımın yanında kaynak ve güven skoru görünür. Çelişen bilgiler varsa güven skoru yüksek olan esas alınır — ama düşük güvenli bilgi de silinmez, işaretlenir.

Çelişki formatı:
```
ÇELİŞKİ — [konu]
  Güvenilir kaynak (5/5): "[ifade]"
  Saha kaynağı    (2/5): "[farklı ifade]"
  KARAR: Resmi kaynak esas alındı. Saha sinyali referans olarak saklandı.
```

## Dur ve Uydurmadan Çık

**Processed/ klasörü boşsa:**
> Bilgi tabanı henüz doldurulmamış. Sentez yapılamaz.
>
> Önce şu komutları çalıştır:
> `/handbook-digest` — Etsy Seller Handbook bölümlerini yükle
> `/source-digest`   — resmi Etsy kaynaklarını işle
>
> Processed klasöründe en az 3 kaynak olmadan sentez üretemem.

**Konu KB'de kapsanmıyorsa:**
> "[konu]" hakkında işlenmiş kaynak bulunamadı.
>
> Şu adımı izle:
> 1. [konu] için ilgili Etsy sayfasını bul
> 2. `/handbook-digest` veya `/source-digest` ile KB'ye ekle
> 3. `/knowledge-synthesizer [konu]` tekrar çalıştır

## Çıktı Formatı — Konu Sorgusu

```
BİLGİ TABANI SENTEZİ
=====================
KONU         : [kullanıcının sorusu veya konusu]
KAYNAK SAYISI: [kaç processed dosyadan bilgi alındı]
SENTEZ TARİHİ: [bugünün tarihi]

ANA BULGULAR (güven sırasıyla):

1. [bulgu — en güvenilir] — Kaynak: [dosya adı] — Güven: 5/5
2. [bulgu] — Kaynak: [dosya adı] — Güven: 4/5
3. [bulgu] — Kaynak: [dosya adı] — Güven: 3/5
...

ÇELİŞKİLER:
- [konu]: Resmi kaynak "[A]" diyor. Saha "[B]" diyor. → Resmi esas.
- Çelişki yoksa: "Bu konuda kaynaklar tutarlı."

KB BOŞLUKLARI (bu konuda eksik olan):
- [eksik bilgi alanı] → hangi kaynak eklenmeli

SONUÇ (2026 Etsy gerçekliğine göre):
[Konuya net yanıt — 3-5 madde, somut ve uygulanabilir]

BU SENTEZİ KULLANAN KOMUTLAR:
[beginner-roadmap / product-validation / listing-audit — hangisi bu bilgiye dayanacak]
```

## Çıktı Formatı — Boş Girdi (KB Durum Raporu)

```
BİLGİ TABANI DURUM RAPORU
==========================
TARAMA TARİHİ: [bugünün tarihi]

YÜKLÜ KAYNAKLAR:
  seller_handbook/   : [kaç dosya]
  policies/          : [kaç dosya]
  official_etsy/     : [kaç dosya]
  notebooklm_exports/: [kaç dosya]
  twitter_signals/   : [kaç dosya]
  reddit_facebook/   : [kaç dosya]
  processed/         : [kaç dosya]

KAPSANAN KONULAR:
- [konu] — [güven seviyesi]
- [konu]

KAPSANMAYAN ANA KONULAR (kritik boşluklar):
- [eksik konu] — hangi kaynaktan eklenmeli
- [eksik konu]

ÇELİŞKİ SAYISI: [n]
- [konu]: [hangi kaynaklar çelişiyor]

SONRAKİ ADIM ÖNERİSİ:
1. [öncelikli eklenecek kaynak]
2. [ikinci öncelik]
```

## Ton ve Stil

- Türkçe yaz.
- Her bilginin kaynağını ve güven skorunu yaz.
- "Muhtemelen" veya "sanırım" yazma — bilmiyorsan KB boşluğu olarak işaretle.
- Eski bilgiyi (2022 öncesi) zayıflatarak sun.
- Yapay zeka gibi uzun paragraflar yazma.
