# NotebookLM Entegrasyon Kılavuzu — Etsy Seller OS

## NotebookLM Bu Projede Ne Değildir

NotebookLM bu projede sadece özet çıkarma aracı değildir.
NotebookLM bu projede karar motoru değildir.
NotebookLM çıktıları doğrudan doğru kabul edilmez ve bilgi tabanına ham hâliyle girmez.

## NotebookLM Bu Projede Nedir

Claude Code tarafından seçilen kaynaklardan özet, video özeti, infografik, slayt, podcast ve mind map gibi öğrenme çıktıları üreten **analiz ve içerik üretim katmanıdır**.

Token maliyetini düşürür. Uzun dokümanları taranabilir hâle getirir. Kaynaklı cevap üretir. Ama yorumlar, kararlar ve doğrulama Etsy Seller OS bilgi tabanında yapılır.

---

## Rol Dağılımı

### Claude Code'un Rolü

```
1. Kaynakları bulur ve kaliteye göre seçer
2. NotebookLM'e hangi kaynakların yükleneceğini belirler
3. Kaynak listesini hazırlar (URL, PDF, metin)
4. NotebookLM çıktılarını yerel klasöre alır
5. Çıktıları /source-digest, /handbook-digest veya /knowledge-synthesizer ile işler
6. İşlenmiş bilgiyi knowledge_base/processed/ klasörüne yazar
```

### NotebookLM'in Rolü

```
1. Uzun resmi dokümanları özetler (Seller Handbook, Help Center)
2. YouTube videolarını özetler (Etsy resmi kanalı, güvenilir satıcı içerikleri)
3. Kaynaklı soru-cevap üretir (hangi kaynaktan geldiği görünür)
4. Öğrenme materyalleri üretir:
   - text_summaries/  → yazılı özet ve notlar
   - video_summaries/ → video içerik özetleri
   - infographics/    → görsel bilgi şemaları (açıklamaları ile)
   - slides/          → slayt içerikleri
   - podcasts/        → ses özetleri (Audio Overview)
   - mind_maps/       → konu haritaları
5. Token maliyetini düşürür — Claude Code'un uzun dokümanı baştan sona okuma ihtiyacını azaltır
```

---

## Tam İş Akışı

```
ADIM 1 — Kaynak Seçimi (Claude Code)
─────────────────────────────────────
Claude Code işlenecek kaynağı seçer:
  - Etsy Seller Handbook bölümü
  - help.etsy.com sayfası
  - Etsy resmi YouTube videosu
  - etsy.com/legal policy sayfası
  - Güvenilir satıcı rehberi (eRank, Everbee vb.)

Seçim kriteri: kaynak güven skoru 3/5 veya üstü olmalı.
Sosyal medya ve creator içerikleri NotebookLM'e yüklenmeden önce
Claude Code tarafından elenir. Düşük kaliteli kaynak yüklenmez.

        ↓

ADIM 2 — NotebookLM'e Yükleme (Kullanıcı)
──────────────────────────────────────────
Kullanıcı seçilen kaynakları NotebookLM'e yükler:
  - PDF → direkt yükleme
  - URL → bağlantı olarak ekleme
  - Metin → kopyala-yapıştır veya metin dosyası
  - YouTube → video URL'i ile

Yükleme notu: NotebookLM'deki notebook adı kaynak türünü yansıtmalı.
Örnek: "Etsy Seller Handbook — SEO Bölümü" veya "Etsy Help Center — Fees"

        ↓

ADIM 3 — NotebookLM Çıktısı Üretimi (NotebookLM)
──────────────────────────────────────────────────
NotebookLM şu çıktıları üretir (isteğe göre):

  text_summaries/    → Notebook'taki "Notes" veya soru-cevap çıktıları
  video_summaries/   → YouTube video özetleri
  infographics/      → Görsel açıklamalar (ekran görüntüsü + yazılı içerik)
  slides/            → Slayt içerikleri (metin versiyonu)
  podcasts/          → Audio Overview transkripti veya özeti
  mind_maps/         → Konu haritası metni veya görüntüsü

Her çıktı için kaynak referansları görünür olmalı — NotebookLM bunu otomatik sağlar.

        ↓

ADIM 4 — Çıktıları Yerel Klasöre Kaydetme (Kullanıcı)
───────────────────────────────────────────────────────
Her çıktı türüne göre ilgili alt klasöre kaydet:

  data/knowledge_base/notebooklm_exports/text_summaries/[konu]_[tarih].md
  data/knowledge_base/notebooklm_exports/video_summaries/[video_adı]_[tarih].md
  data/knowledge_base/notebooklm_exports/infographics/[konu]_[tarih].md
  data/knowledge_base/notebooklm_exports/slides/[konu]_[tarih].md
  data/knowledge_base/notebooklm_exports/podcasts/[konu]_[tarih].md
  data/knowledge_base/notebooklm_exports/mind_maps/[konu]_[tarih].md

Dosya başına şu başlık bloğunu ekle:

  NOTEBOOKLM EXPORT
  =================
  KONU         : [ne hakkında]
  KAYNAK TİPİ  : [resmi-handbook / resmi-help / resmi-video / yari-resmi]
  KAYNAK ADI   : [hangi doküman veya video]
  EXPORT TÜR   : [text_summary / video_summary / infographic / slide / podcast / mind_map]
  EXPORT TARİHİ: [tarih]
  HAM GÜVEN    : [kaynağın güven skoru — NotebookLM bu skoru artırmaz]

        ↓

ADIM 5 — Claude Code ile İşleme
─────────────────────────────────
Çıktı türüne göre ilgili komutu çalıştır:

  Resmi Etsy kaynağından gelen özet:
  → /handbook-digest data/knowledge_base/notebooklm_exports/text_summaries/[dosya]

  Genel kaynak veya video özeti:
  → /source-digest data/knowledge_base/notebooklm_exports/video_summaries/[dosya]

  Birden fazla kaynaktan gelen sentez:
  → /knowledge-synthesizer [konu]

        ↓

ADIM 6 — Bilgi Tabanına Yazma (Claude Code)
─────────────────────────────────────────────
İşlenen çıktı → data/knowledge_base/processed/ klasörüne gider.
NotebookLM export klasörü ham hâlde kalır — üzerine yazılmaz.
```

---

## Kaynak Türüne Göre NotebookLM Kullanım Kararı

| Kaynak | NotebookLM'e girer mi? | Neden |
|--------|------------------------|-------|
| Etsy Seller Handbook | Evet — öncelikli | Uzun, resmi, özetlenmesi değerli |
| help.etsy.com dokümanı | Evet | Uzun yardım sayfaları için |
| etsy.com/legal policy | Evet | Policy metinleri için |
| Etsy resmi YouTube videosu | Evet | Video özetleri için |
| eRank / Everbee rehberi | Evet — dikkatli | Yarı resmi, kaynak notu ekle |
| Güvenilir satıcı rehberi (PDF) | Koşullu — Claude Code karar verir | Güven skoru 3/5 üstüyse |
| X/Twitter içeriği | Hayır | /twitter-signal komutu ile işlenir |
| Reddit/Facebook thread | Hayır | /community-signal komutu ile işlenir |
| Bilinmez kaynak / blogger yazısı | Hayır | /source-digest ile önce güven skoru al |

---

## Güven Skoru — NotebookLM Çıktısı için

NotebookLM bir kaynağın güven skorunu artırmaz veya azaltmaz.
Çıktının güven skoru, yüklenen kaynağın güven skorudur.

| Yüklenen kaynak | Export güven skoru |
|----------------|--------------------|
| Etsy Seller Handbook | 5/5 |
| help.etsy.com | 5/5 |
| etsy.com/legal | 5/5 |
| Etsy resmi YouTube | 4/5 |
| eRank / Everbee rehberi | 3/5 |
| Bağımsız satıcı rehberi | 2/5 |
| Birden fazla kaynak karışımı | En düşük kaynağın skoru |

NotebookLM birden fazla kaynaktan sentez üretiyorsa en düşük güvenli kaynağın skoru esas alınır. Resmi + sosyal medya karışık yükleme yapılmaz.

---

## Çıktı Türlerine Göre İşleme Kuralları

**text_summaries/** → `/handbook-digest` veya `/source-digest`
Metin çıktısını direkt işleyebilir. En kolay entegrasyon.

**video_summaries/** → `/source-digest`
Video özeti resmi kaynak da olsa sözlü anlatım kaynaklıdır. Handbook-digest değil, source-digest ile işle ve güven skorunu doğru ayarla.

**infographics/** → Manuel okuma + `/source-digest`
Görsel içerik olduğu için metin açıklamasını çıkar, sonra source-digest ile işle.

**slides/** → `/source-digest`
Slayt içeriği özet niteliğinde — tam metin değil. İşlerken "bu özettir, kaynak doğrulaması gerekir" notu ekle.

**podcasts/** → `/source-digest` — düşük öncelik
Ses formatı transkriptinden gelen içerik. Resmi kaynaktan üretilmiş olsa bile ham döküman değil. 4/5'ten başlama.

**mind_maps/** → `/knowledge-synthesizer` girişi olarak kullan
Konu haritası doğrudan KB'ye girmez. Hangi konuların çalışılacağını belirlemek için kullanılır.

---

## Temel Kurallar

```
1. NotebookLM çıktısı ham hâlde bilgi tabanına girmez.
   Her çıktı /source-digest, /handbook-digest veya /knowledge-synthesizer
   üzerinden geçer.

2. NotebookLM güven skoru üretmez — skoru Claude Code belirler.
   Kaynak resmi ise skor 5/5. Creator içeriği ise 2/5. Değişmez.

3. Resmi Etsy kaynakları her zaman video, blog ve creator içeriklerinden üstündür.
   NotebookLM bu önceliği tersine çeviremez.

4. Resmi + sosyal medya kaynakları aynı notebook'a karıştırılmaz.
   Ayrı notebook, ayrı export, ayrı işleme.

5. NotebookLM çelişki tespit edemez.
   Çelişki tespiti /knowledge-synthesizer görevidir.

6. Export tarihini dosya adına yaz.
   Bilgi tabanı zamanla büyür. Hangisinin güncel olduğu tarihten anlaşılır.
```

---

## Hızlı Başlama Sırası

Etsy Seller OS bilgi tabanını ilk kez oluştururken şu sırayı izle:

```
1. Etsy Seller Handbook → 3-5 bölüm NotebookLM'e yükle
   Önerilen bölümler: SEO, Listing kuralları, Fees, Policy, Handmade

2. NotebookLM'den text_summaries üret, yerel klasöre kaydet

3. /handbook-digest ile her özeti işle → processed/ klasörüne girer

4. /knowledge-synthesizer çalıştır → ilk sentez üretilir

5. /beginner-roadmap artık KB'ye dayanarak plan üretebilir
```

---

## Klasör Referansı

```
data/knowledge_base/notebooklm_exports/
  text_summaries/     → yazılı özetler ve notlar
  video_summaries/    → YouTube ve video içerik özetleri
  infographics/       → görsel şema açıklamaları
  slides/             → slayt içerikleri (metin versiyonu)
  podcasts/           → ses özeti ve transkriptler
  mind_maps/          → konu haritaları

Buradan işlenen çıktılar gider:
data/knowledge_base/processed/
```

---

## İki Aşamalı Entegrasyon Planı

### Aşama 1 — Yarı Otomatik MVP (Şu An Aktif)

```
Claude Code                Kullanıcı                  Claude Code
──────────────             ──────────────             ──────────────
Kaynak listesi     →       NotebookLM'e        →      Çıktıları işler
çıkarır                    manuel yükler
                                ↓
                           Çıktıları manuel
                           export eder
                                ↓
                           notebooklm_exports/
                           klasörüne koyar
```

**Claude Code'un yaptıkları:**
- İşlenecek kaynakları güven skoruna göre sıralar
- Hangi kaynağın NotebookLM'e gireceğini belirler
- Hangi çıktı türünün isteneceğini söyler (özet / video / slayt vb.)
- Export edilen dosyaları `/handbook-digest`, `/source-digest` veya `/knowledge-synthesizer` ile işler

**Kullanıcının yaptıkları:**
- Kaynakları NotebookLM'e manuel yükler
- İstenen çıktı türünü üretir
- Dosyayı indirir veya kopyalar
- Doğru alt klasöre kaydeder

**Neden MVP önce:**
NotebookLM'in resmi bir API'si yok. Tam otomasyon browser automation gerektirir — güvenlik, login, cookie ve dosya indirme sorunları çözülmeden otomasyon güvenilmez. MVP süreci önce doğrula, sonra otomatize et.

---

### Aşama 2 — Tam Otomasyon (İleride)

```
Claude Code kaynak bulur
        ↓
Browser automation başlar
        ↓
NotebookLM'de notebook oluşturur
        ↓
Kaynakları otomatik yükler
        ↓
Çıktı üretimini tetikler
        ↓
Dosyaları local klasöre indirir
        ↓
Claude Code bilgi tabanına işler
```

Detaylar için: `data/knowledge_base/notebooklm_exports/AUTOMATION_PLAN.md`
