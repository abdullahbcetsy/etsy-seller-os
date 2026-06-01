ETSİ RESMİ KAYNAK ANALİZİ
==========================
BÖLÜM          : Policy, Fees ve Hesap Riski
KAYNAK TÜRÜ    : NotebookLM sentezi — Etsy Seller Policy + Creativity Standards + Handmade Policy + Fees Policy + Help Center
GÜVENİLİRLİK  : 4/5
NOT            : Kaynaklar 5/5 resmi Etsy; NotebookLM sentezi olduğu için 1 basamak düşürüldü.
                 Ham kaynak doğrulaması için: etsy.com/legal/sellers · etsy.com/legal/fees · help.etsy.com
POLİTİKA DURUMU: Aktif (2026-05-13 itibarıyla)
İÇERİK TARİHİ : 2026
İŞLENME TARİHİ: 2026-05-13
YAZILDI        : data/knowledge_base/processed/policy_and_fees_2026-05-13.md

---

KAPSANAN BÖLÜMLER:
- Handmade policy / Production partner / POD
- Yasaklı ürünler
- Fikri mülkiyet / telif
- Ücretler ve komisyonlar
- Hesap askıya alma / ihlal
- Müşteri hizmetleri standardı

---

KB ÇELIŞKI KONTROLÜ:
- 0.20 USD listing ücreti → handbook_getting_started + handbook_listing_basics ile tutarlı ✓
- %6.5 transaction fee → handbook_listing_basics ile tutarlı; bu dosyada "kargo dahil toplam tutar" ifadesiyle daha net belirtilmiş ✓
- Production partner zorunluluğu → handbook_getting_started ile tutarlı ✓
- Platform dışı işlem yasağı → handbook_getting_started ile tutarlı ✓
- Dropshipping yasağı → handbook_getting_started ile tutarlı ✓
- Stok fotoğraf yasağı → handbook_listing_basics ile tutarlı ✓
- Çelişki tespit edilmedi.

---

TEMEL KURALLAR:

HANDMADE / ÜRETİM
- Satılan her ürün: yapılmış (handmade), tasarlanmış, vintage veya malzeme olmalı
- Handmade: fiziksel olarak satıcı tarafından üretilmeli — 3D yazıcı, CNC gibi bilgisayarlı araçlar kabul edilir
- Başkasının ürettiği hazır ürünü el yapımıymış gibi satmak kesinlikle yasak [RİSK]
- Vintage: en az 20 yıllık olmalı [YENİ BAŞLAYAN DİKKAT]
- Tedarik edilerek satılabilecek kategoriler: el işi malzemeleri, parti malzemeleri, kişiselleştirilebilir ürünler — bunların dışındaki fabrikasyon ürünler yasak [YENİ BAŞLAYAN DİKKAT]

PRINT ON DEMAND / ÜRETİM ORTAĞI
- Kendi orijinal tasarımını üretmesi için üçüncü taraf (POD sağlayıcı) kullanılabilir
- Production partner ilanlarda açıkça belirtilmek zorunda — belirtilmemesi hesap riski yaratır [RİSK]
- YZ araçlarıyla oluşturulan ürünler için ilanlarda açıklama zorunlu [YENİ BAŞLAYAN DİKKAT]

YASAKLI ÜRÜNLER
- Alkol, tütün, uyuşturucu, silahlar, nefret söylemi içeren ürünler yasak [RİSK]
- Pornografi yasak [RİSK]
- Büyücülük ve metafiziksel hizmetler yasak; ancak fiziksel veya dijital kopya teslimi olan tarot/falcılık okumalarına izin veriliyor [YENİ BAŞLAYAN DİKKAT]

FİKRİ MÜLKİYET
- Telif hakkı, ticari marka ve fikri mülkiyet haklarına uymak zorunlu
- Etsy yasal karar vermez; ancak fikri mülkiyet sahibinden şikayet gelirse ilgili ilanı kaldırır [YENİ BAŞLAYAN DİKKAT]
- Tekrarlı IP ihlali hesabın kalıcı kapatılmasına yol açar [RİSK]

ÜCRETLER VE ÖDEMELER
- Mağaza kurulum ücreti: ~15 USD — tek seferlik, iade edilmez [GELİR ETKİSİ] [GÜNCELLİK SORUNU]
- Listing ücreti: 0.20 USD — iade edilmez (handbook_getting_started ve handbook_listing_basics ile doğrulandı)
- Transaction fee: %6.5 — kargo dahil toplam satış tutarı üzerinden alınır [GELİR ETKİSİ]
- Ödeme bekletme: yeni mağazalarda fonlara erişim gecikmesi uygulanabilir [GELİR ETKİSİ] [YENİ BAŞLAYAN DİKKAT]
- Platform dışı yönlendirme: dolandırıcılık sayılır, hesap kapatılabilir [RİSK]

POLİTİKA İHLALLERİ
- Geleneksel dropshipping tamamen yasak [RİSK]
- Shilling: sahte yorum, çift mağaza, rakip reklamlarına kasıtlı tıklama yasak [RİSK]
- İletişimde: spam, bağış isteği, müşteri tacizi, finansal bilgi paylaşımı (telefon, IBAN vb.) yasak [RİSK]
- Zamanında kargo yapmamak ve mesajlara cevap vermemek hesap riskini artırır [YENİ BAŞLAYAN DİKKAT]
- Etsy şüpheli durumda sırayla şunları yapabilir: görünürlüğü düşürür → ödemelere bloke koyar → hesabı askıya alır [GELİR ETKİSİ]
- Siparişi tamamlayamazsan alıcıyı bilgilendirip tam iade yapmalısın [YENİ BAŞLAYAN DİKKAT]

---

UYGULAMA REHBERİ:

- Production partner → Shop Settings > Production Partners bölümünden ekle, her ilana bağla. Sonradan ekleme yapmak zorunda kalmamak için mağaza açılışında ayarla.
- IP riski → Tasarımda karakter, logo veya marka adı kullanmadan önce /policy-guard komutunu çalıştır.
- Tekrarlı IP ihlali → İlk kaldırma uyarı sayılır; ikinci ihlalde hesap kapanabilir. Her ilanı yayına almadan önce kontrol et.
- Transaction fee hesabı → Satış fiyatı + kargo ücreti toplamı üzerinden %6.5 hesapla. Sadece ürün fiyatını baz alma — marj hatalı çıkar.
- Shilling → Kendi mağazana yorum yazdırma, sahte hesap açma, rakip reklamına tıklama. Bunlar Etsy tarafından algoritmik olarak tespit edilir.
- Müşteri mesajları → İlk 24 saat içinde yanıt ver. Yanıt süresi Star Seller kriterlerini ve arama görünürlüğünü etkiler.

---

RİSK NOKTALARI:

- Hazır fabrikasyon ürün satışı → doğrudan hesap kapatma riski, uyarı olmayabilir [RİSK]
- Tekrarlı IP ihlali → kalıcı hesap kapatma [RİSK]
- Platform dışı işlem → dolandırıcılık sayılır, hesap feshedilir [RİSK]
- Shilling tespiti → hesap askıya alma [RİSK]
- Finansal bilgi paylaşımı (IBAN, telefon) → iletişim kuralı ihlali [RİSK]
- Production partner beyan edilmemesi → listing kaldırma, tekrarında hesap riski [RİSK]

---

GÜNCELLİK UYARISI:

- ~15 USD kurulum ücreti: Miktar değişmiş olabilir. etsy.com/legal/fees adresinden doğrula. [GÜNCELLİK SORUNU]
- Yasaklı ürün listesi: Etsy bu listeyi güncelleyebilir. Nişe özel risk için etsy.com/legal/sellers sayfasını kontrol et. [GÜNCELLİK SORUNU]
- Tarot/falcılık izni: Etsy'nin bu konudaki tutumu değişmiş olabilir. Aktif satıcı forumlarından teyit al.

---

İLGİLİ KOMUTLAR:
Bu bilgi şu komutları doğrudan etkiler:
- /policy-guard — IP, yasaklı ürün ve dropshipping risk kontrolü için birincil kaynak
- /product-validation — policy riski ekseni ve kar marjı hesabında fee bilgisi için
- /listing-audit — production partner beyanı ve fotoğraf kuralı denetimi için
- /beginner-roadmap — kaçınılacaklar bölümü ve hesap güvenliği adımları için
