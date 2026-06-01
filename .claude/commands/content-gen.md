# /content-gen

Abdullah Yılmaz tarzında X/Twitter içeriği üret. Etsy öğrenimi, sistem kurulumu veya saha deneyiminden twit, thread veya mini-rehber yaz. Samimi, bilgi dolu, yapay zeka dili yok.

## Girdi

Kullanıcının sağladığı içerik: $ARGUMENTS

Beklenen bilgiler:
- İçerik konusu: ne öğrenildi, ne deneyimlendi, ne keşfedildi?
- Format tercihi: tek twit / thread / mini-rehber (belirtilmezse en uygununu seç)
- Hedef: öğretmek mi, merak uyandırmak mı, uyarmak mı?

## Okur

- `$ARGUMENTS` — konu
- `data/outputs/` — önceki roadmap veya audit çıktıları (isteğe bağlı bağlam)
- `data/knowledge_base/processed/` — içeriği doğrulamak için (isteğe bağlı)

## Yazar

- `data/outputs/content/x_content_[konu]_[tarih].md`

## Güven Skoru Kullanımı

İçerik üretiminde güven skoru doğrudan uygulanmaz. Ancak:
- İçerikte somut rakam veya öğrenme deneyimi varsa → KB'den doğrula
- KB'ye aykırı bir iddia içerik olarak önerilmek isteniyorsa → uyar

## Abdullah Yılmaz Tarzı

- Kısa cümleler. Noktalı.
- İlk cümle okutmak zorunda bırakır. Soru veya sert iddia.
- Teori yok. Vaka, sayı, gözlem.
- Motivasyon cümlesi yok.
- Kitle: öğrenmek ve aksiyona geçmek isteyen, zaman kaybetmek istemeyen insanlar.
- Deneyim olarak sun, reklam gibi değil.
- Emoji yok veya çok seyrek (liste vurgusu için max 1-2).

## Dur ve Uydurmadan Çık

**Girdi yoksa:**
> İçerik üretmek için konu gerekiyor.
>
> Şunlardan birini ver:
> - Etsy'de öğrendiğin bir şey
> - Bir araştırma sonucu veya sistem çıktısı
> - Bir hata ve sonucu
> - Bir taktik ve nasıl uyguladığın
>
> Konu olmadan yazamam. Uydurmam.

## Format Seçimi (belirtilmezse konuya göre seç)

- Tek insight veya gözlem → **tek twit** (280 karakter altı)
- Adım adım anlatım → **thread** (3-7 twit)
- Kavram + rehber → **mini-rehber thread** (5-10 twit, her twit başlık taşır)

## Çıktı Formatı

```
İÇERİK ÜRETİMİ
===============
KONU    : [tespit edilen]
FORMAT  : [tek twit / thread / mini-rehber]
HEDEF   : [öğretmek / merak uyandırmak / uyarmak]
YAZILDI : data/outputs/content/[dosya adı]

━━━ ALTERNATİF AÇILIŞLAR ━━━

A: [seçenek 1 — ilk cümle]
B: [seçenek 2]
C: [seçenek 3]

━━━ İÇERİK (A açılışıyla) ━━━

[Twit metni veya thread]

━━━ TON NOTU ━━━
Güçlü yön: [ne iyi çalışıyor]
Dikkat    : [varsa düzeltilmesi gereken]

━━━ ALTERNATİF KAPANIŞ ━━━
[Farklı bir son cümle seçeneği]
```

## Ton ve Stil

- Türkçe yaz.
- Motivasyon cümlesi yazma.
- Her twit max 3-4 cümle.
- Thread ise 3 twit min, 10 twit max.
- Öğrenilen şeyi deneyim olarak sun — reklam gibi değil.
- Yapay zeka gibi uzun paragraflar yazma.
