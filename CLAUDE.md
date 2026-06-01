# Etsy Seller OS

## Bu Proje Ne Değildir

Bu proje bir POD t-shirt aracı değildir.
Bu proje bir niş analiz aracı değildir.
Bu proje belirli bir ürün kategorisine özel bir sistem değildir.

## Bu Proje Nedir

Etsy'ye sıfırdan başlamak isteyen kullanıcılar için güven skorlu bilgi kütüphanesi oluşturan, resmi Etsy kaynaklarını süzen, saha sinyallerini resmi bilgiyle karşılaştıran ve kişisel başlangıç yol haritası çıkaran genel amaçlı Etsy Seller OS platformudur.

## Ana Amaç

Etsy Seller Handbook, Etsy Help Center, Etsy policy sayfaları, resmi Etsy duyuruları, NotebookLM exportları, X/Twitter sinyalleri, Reddit/Facebook saha deneyimleri ve case study çıktılarından güven skorlu bir bilgi kütüphanesi oluşturmak. Bu kütüphaneye dayanarak kullanıcıya doğrulanmış, uygulanabilir ve kişiselleştirilmiş Etsy başlangıç rehberi üretmek.

## Kaynak Önceliği ve Güven Seviyeleri

```
1. Resmi Etsy kaynakları (5/5)
   etsy.com/seller-handbook · help.etsy.com · etsy.com/legal
   Etsy resmi blog · Etsy resmi duyuruları

2. NotebookLM exportları (4/5 — kaynağa göre değişir)
   Resmi kaynakların NotebookLM üzerinden sentezlenmiş çıktıları

3. Yarı resmi / veri araçları (3/5)
   eRank · Everbee · doğrulanmış satıcı rehberleri

4. X/Twitter sinyalleri (2-3/5)
   Kanıtlanmış satıcı deneyimleri önce gelir
   Guru ve motivasyon içerikleri filtrelenir

5. Reddit/Facebook saha deneyimleri (2-3/5)
   Kolektif örüntü bireysel anekdottan önce gelir
   Resmi kaynakla çelişenler işaretlenir, silinmez

6. Case study analizleri (3/5)
   Rakip listing ve yorum verileri
   Belirli niş için referans — genel kural olarak sunulmaz
```

Eski bilgi zayıflatılır. 2024–2026 Etsy gerçekliği önceliklidir.
2022 öncesi taktiksel bilgiler `[ESKİ]` etiketiyle işaretlenir.

## Klasör Yapısı

```
data/knowledge_base/          Ana bilgi kütüphanesi
  official_etsy/              Resmi Etsy yazıları ve duyuruları
  seller_handbook/            Handbook bölümleri
  help_center/                help.etsy.com dokümanları
  policies/                   etsy.com/legal sayfaları
  twitter_signals/            X/Twitter ham içerikler
  reddit_facebook_signals/    Reddit/Facebook ham içerikler
  notebooklm_exports/         NotebookLM sentez çıktıları
  processed/                  Tüm kaynaklardan işlenmiş bilgi

data/outputs/
  roadmaps/                   Kişisel 30 günlük planlar
  audits/                     Product validation ve listing audit çıktıları
  content/                    X içerik çıktıları

case_studies/                 Niş analiz örnekleri (ana KB değil)
  [niş_adı]/
    raw/                      Ham listing ve yorum verileri
    processed/                Niş analiz çıktıları
    outputs/                  Niş bazlı karar ve plan çıktıları
```

## Ana Komutlar

```
/source-digest          Ham kaynağı güven skoruyla işle → knowledge_base/processed/
/handbook-digest        Resmi Etsy kaynağını işle (5/5) → knowledge_base/processed/
/policy-guard           Policy uyumunu kontrol et → knowledge_base/policies/ okur
/twitter-signal         X sinyali çıkar → knowledge_base/processed/
/community-signal       Reddit/Facebook sinyali çıkar → knowledge_base/processed/
/knowledge-synthesizer  Tüm KB'yi çapraz kontrol et → processed/synthesized_*
/beginner-roadmap       Kişisel 30 gün planı → outputs/roadmaps/
/product-validation     Ürün fikri değerlendir → outputs/audits/
/listing-audit          Listing'i KB'ye karşı denetle → outputs/audits/
/content-gen            X içeriği üret → outputs/content/
```

## Case Study Komutları (Ana Akışın Parçası Değildir)

```
/review-mining          Niş için rakip yorum analizi → case_studies/[niş]/processed/
/competitor-analysis    Niş için rakip listing analizi → case_studies/[niş]/processed/
```

Case study komutları ana knowledge_base'e yazmaz. Belirli bir niş araştırması için kullanılır. Çıktıları genel kural olarak sisteme dahil edilmez.

## Model Stratejisi

**DeepSeek:**
Uzun kaynak okuma ve sınıflandırma
Ham metin işleme ve chunklama
Sosyal sinyal süzme (X, Reddit, Facebook)
CSV ve piyasa verisi analizi
Knowledge_base dosyalarına yazma
Çelişki tespiti ve etiketleme

**Opus:**
Ürün stratejisi ve konumlandırma kararları
Final yol haritası yazımı (/beginner-roadmap)
İçerik üretimi (/content-gen)
Kullanıcı profili sentezi
Kritik karar noktaları ve kalite kontrolü

**Codex:**
Kod review ve hata yakalama
Modül mantık kontrolü
Çıktı format tutarlılığı denetimi

## Temel Kurallar

**Uydurmama:**
Bilgi tabanında yoksa dur. Hangi kaynağın gerektiğini söyle. Tahmin ediyorsan "tahmin" olarak işaretle.

**Çelişki işaretleme:**
Saha sinyali resmi kaynakla çelişiyorsa `[ÇELİŞKİ]` etiketi ver. Sil değil, işaretle. Resmi kaynak esas alınır.

**Kaynak güveni görünür:**
Her çıktıda kullanılan kaynağın güven skoru belirtilir. Skorsuz bilgi sunulmaz.

**Eski bilgi zayıflatılır:**
2022 öncesi taktiksel bilgiler `[ESKİ - 2026 gerçekliğiyle doğrulanmamış]` etiketiyle sunulur.

## Çıktı Dili ve Stili

Türkçe.
Net.
Uygulanabilir.
Gereksiz teori yok.
Yapay zeka gibi yazma.
Motivasyon cümlesi yok.
Kaynak yoksa dur.
