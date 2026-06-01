# NotebookLM Otomasyon Planı — Etsy Seller OS

```
DURUM         : Aşama 1 (Yarı Otomatik MVP) aktif
AŞAMA 2 HEDEFİ: Tam otomasyon — browser automation ile
SON GÜNCELLEME: 2026-05-13
```

---

## 1. Yarı Otomatik MVP Akışı (Aşama 1 — Şu An)

### Claude Code'un ürettiği kaynak listesi formatı

Her çalışmada Claude Code şu formatı üretir:

```
NOTEBOOKLM KAYNAK LİSTESİ
==========================
Tarih        : [bugün]
Hedef konu   : [örn: Etsy SEO kuralları]
Notebook adı : [önerilen isim]

YÜKLENECEK KAYNAKLAR:
─────────────────────
1. [kaynak adı]
   Tür     : [PDF / URL / Metin]
   Kaynak  : [link veya dosya yolu]
   Güven   : [5/5]
   Öncelik : [Yüksek / Orta]

2. [kaynak adı]
   ...

İSTENECEK ÇIKTI TÜRÜ:
text_summary   → [evet / hayır]
video_summary  → [evet / hayır]
infographic    → [evet / hayır]
slides         → [evet / hayır]
podcast        → [evet / hayır]
mind_map       → [evet / hayır]

EXPORT SONRASI KULLANILACAK KOMUT:
[/handbook-digest / /source-digest / /knowledge-synthesizer]
```

### Kullanıcı adımları (Aşama 1)

```
1. Claude Code'un kaynak listesini al
2. notebooklm.google.com adresine git
3. Yeni notebook oluştur — önerilen ismi kullan
4. Kaynakları ekle (URL, PDF veya yapıştır)
5. İstenen çıktı türünü üret
6. Çıktıyı kopyala veya indir
7. Aşağıdaki alt klasöre kaydet:

   text_summary   → notebooklm_exports/text_summaries/[konu]_[tarih].md
   video_summary  → notebooklm_exports/video_summaries/[konu]_[tarih].md
   infographic    → notebooklm_exports/infographics/[konu]_[tarih].md
   slides         → notebooklm_exports/slides/[konu]_[tarih].md
   podcast        → notebooklm_exports/podcasts/[konu]_[tarih].md
   mind_map       → notebooklm_exports/mind_maps/[konu]_[tarih].md

8. Dosyanın başına header bloğunu ekle:

   NOTEBOOKLM EXPORT
   =================
   KONU         : [ne hakkında]
   KAYNAK       : [hangi doküman veya video]
   EXPORT TÜR   : [text_summary vb.]
   GÜVEN SKORU  : [kaynağın skoru]
   EXPORT TARİHİ: [tarih]

9. Claude Code'a bildir — ilgili komut çalıştırılır
```

### Aşama 1'de sınırlar

- Her kaynak manuel eklenir → zaman alır
- Çıktı indirme manuel → hata payı yüksek
- Büyük hacimde kaynak işlemek yorucu
- Podcast ve infografik indir/kopyala zordur

**Aşama 1 ne zaman tıkanır:**
Haftada 10'dan fazla kaynak işlenmeye başlandığında veya video özeti talebi artığında Aşama 2 değerlendirilir.

---

## 2. Tam Otomasyon Hedef Akışı (Aşama 2)

### Hedef akış

```
┌─────────────────────────────────────────────────────┐
│                    Claude Code                       │
│                                                      │
│  1. Kaynakları bulur ve güven skoruna göre seçer     │
│  2. Browser automation scriptini tetikler            │
└──────────────────────┬──────────────────────────────┘
                       ↓
┌─────────────────────────────────────────────────────┐
│               Browser Automation                     │
│                                                      │
│  3. Google hesabına oturum açar (cookie/session)     │
│  4. notebooklm.google.com'a gider                    │
│  5. Yeni notebook oluşturur                          │
│  6. Kaynakları yükler (URL / dosya)                  │
│  7. Çıktı üretimini bekler                           │
│  8. İstenen çıktı türlerini export eder              │
│  9. Dosyaları local klasöre indirir                  │
└──────────────────────┬──────────────────────────────┘
                       ↓
┌─────────────────────────────────────────────────────┐
│                    Claude Code                       │
│                                                      │
│  10. İndirilen dosyaları doğrular                    │
│  11. İlgili komutla işler                            │
│  12. knowledge_base/processed/ klasörüne yazar       │
└─────────────────────────────────────────────────────┘
```

### Otomasyon sürecinde her çıktı türü için beklenen işlem

| Çıktı türü | Otomasyon zorluğu | Neden |
|-----------|-------------------|-------|
| text_summary | Düşük | Kopyala-yapıştır veya metin export |
| video_summary | Düşük | Metin formatında |
| slides | Orta | Format dönüşümü gerekebilir |
| mind_map | Orta | Görsel + metin birlikte |
| infographic | Yüksek | Görsel çıktı, metin açıklama ayrı alınmalı |
| podcast | Yüksek | Ses dosyası — transkript ayrıca istenmeli |

---

## 3. Gerekli Teknik Parçalar (Aşama 2)

### Çekirdek bileşenler

```
browser_automation/
├── notebooklm_client.py       # Ana otomasyon sınıfı
├── auth_manager.py            # Oturum ve cookie yönetimi
├── source_uploader.py         # Kaynak yükleme mantığı
├── output_downloader.py       # Çıktı indirme mantığı
├── file_router.py             # Dosyayı doğru klasöre yönlendirir
└── error_handler.py           # Hata yakalama ve retry
```

### Kullanılabilecek araçlar

| Araç | Kullanım alanı | Not |
|------|---------------|-----|
| Playwright (Python) | Browser automation | Chromium, Firefox, WebKit desteği |
| Puppeteer (Node.js) | Browser automation | Chrome/Chromium odaklı |
| Selenium | Browser automation | Olgun, geniş ekosistem |
| browser-cookie3 | Cookie yönetimi | Mevcut oturumu kullanır |
| yt-dlp | YouTube transkript | Video özetleri için |
| httpx / requests | API çağrıları | Unofficial API tespiti sonrası |

### Tercih edilen stack

```
Playwright (Python) — browser automation
browser-cookie3     — mevcut Chrome oturumunu kullan (manual login bir kere)
yt-dlp             — YouTube video transkripleri için
Pydantic           — veri doğrulama ve dosya şeması
```

### Otomasyon bileşenlerinin sırası

```
Adım 1: Tek kaynak için çalışan prototip yaz
Adım 2: Oturum yönetimini çöz (cookie tabanlı)
Adım 3: text_summary export otomasyon ekle
Adım 4: Tüm çıktı türleri için handler yaz
Adım 5: Hata toleransı ve retry ekle
Adım 6: Claude Code ile entegrasyon noktası kur
Adım 7: Rate limiting ve bekleme süreleri ekle
```

---

## 4. Güvenlik Riskleri

### Birincil riskler

| Risk | Açıklama | Azaltma yöntemi |
|------|----------|----------------|
| Google hesap askıya alınması | Otomasyon tespit edilirse hesap kısıtlanabilir | Gerçek kullanıcı davranışı simüle et, rate limit uygula |
| Cookie süresi dolması | Oturum kesilirse otomasyon patlar | Cookie yenileme mekanizması + uyarı sistemi |
| Hizmet şartları ihlali | NotebookLM ToS'u otomasyon izin vermeyebilir | ToS'u düzenli kontrol et, risk kabul et veya reddet |
| Dosya indirme başarısızlığı | Çıktı format değişebilir | Format doğrulama ve fallback |
| Unofficial API değişikliği | NotebookLM iç yapısı değişirse script bozulur | Versiyon kontrolü, hata bildirimi |
| Kimlik bilgisi sızması | Credential dosyasında açık şifre | Ortam değişkenleri veya system keychain |

### Kritik kural

```
NotebookLM otomasyonu için ayrı bir Google hesabı kullanılması önerilir.
Ana hesap hiçbir zaman otomasyon scriptine bağlanmaz.
```

---

## 5. Ne Zaman Tam Otomasyona Geçilmeli

Aşağıdaki koşulların **tamamı** sağlandığında Aşama 2 başlatılır:

```
□ Aşama 1 (MVP) en az 4 hafta boyunca sorunsuz çalıştı
□ Haftada işlenen kaynak sayısı 10'u geçti
□ Manuel export süreci bottleneck haline geldi (haftada 3+ saat)
□ Playwright ile NotebookLM'in temel işlemleri test edildi
□ Ayrı Google hesabı oluşturuldu (otomasyon için)
□ Cookie tabanlı oturum yönetimi çalışıyor
□ text_summary export otomasyonu test ortamında başarılı
□ Hata toleransı ve retry mekanizması yazıldı
□ ToS riski değerlendirildi ve kabul edildi veya reddedildi
```

**Erken geçme riski:**
Otomasyon kırılırsa tüm KB pipeline durur. Aşama 1 yavaş ama güvenli. Aşama 2 hızlı ama kırılgan.

---

## 6. Bu Otomasyon Hangi Modülleri Besleyecek

```
NotebookLM Otomasyonu
        ↓
        ├── /handbook-digest
        │   text_summaries/ içindeki resmi kaynak özetlerini işler
        │   → knowledge_base/processed/handbook_*.md
        │
        ├── /source-digest
        │   video_summaries/, slides/, podcasts/ içindeki içerikleri işler
        │   → knowledge_base/processed/signal_*.md
        │
        ├── /knowledge-synthesizer
        │   Tüm processed/ çıktılarını çapraz kontrol eder
        │   → knowledge_base/processed/synthesized_*.md
        │
        ├── /policy-guard
        │   policies/ klasöründen gelen işlenmiş bilgiyi kullanır
        │   Otomasyon bu klasörü zenginleştirir
        │
        ├── /beginner-roadmap
        │   Sentezlenmiş KB'den kişisel plan çıkarır
        │   KB ne kadar doluysa plan o kadar güvenilir
        │
        ├── /product-validation
        │   KB'deki fee, SEO, policy bilgilerini kullanır
        │
        └── /listing-audit
            KB'deki listing kurallarını kullanır
```

### Otomasyon öncelik sırası (hangi modüle önce fayda sağlar)

```
1. /handbook-digest   — resmi kaynaklar hızlı yüklenirse KB hızlı dolur
2. /knowledge-synthesizer — KB dolunca sentez kalitesi artar
3. /beginner-roadmap  — KB kaliteli olunca plan güvenilir olur
4. /policy-guard      — policy bilgisi otomatik güncel tutulabilir
5. /product-validation + /listing-audit — en son fayda görür ama en çok değer katar
```

---

## Durum Takibi

```
AŞAMA 1 — Yarı Otomatik MVP
  Başlangıç tarihi : 2026-05-13
  Durum            : Aktif
  Tıkanma sinyali  : Henüz yok

AŞAMA 2 — Tam Otomasyon
  Başlangıç tarihi : Belirlenmedi
  Durum            : Planlama aşamasında
  Geçiş koşulları  : Yukarıdaki 9 koşul
  Tahmini süre     : Aşama 1 stabil olduktan 4-6 hafta sonra değerlendir
```
