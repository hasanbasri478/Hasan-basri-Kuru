# Altın Formasyon Robotu (MT5) — Tasarım

Tarih: 12.12.2026

## 1. Amaç

Hasan, XM Global'deki MetaTrader 5 hesabında altının (GOLDm) 1 dakikalık
grafiğinde kendi kendine işlem açıp kapatan bir robot istiyor. Robot grafik
formasyonlarını ve en çok kullanılan 5 mum formasyonunu tanıyacak, hem alış
(long) hem satış (short) yapacak. Amaç: grafiğe bakmadan, belli kurallarla
kısa süreli (scalp) işlemler yapmak. Robot bilgisayar kapalıyken de MT5'in
sanal sunucusunda çalışabilmeli.

## 2. Hedefler, hedef olmayanlar, başarısızlık sayılacaklar

**Hedefler**
- GOLDm 1 dakikalıkta 5 grafik formasyonu ve 5 mum formasyonunu tanımak.
- Formasyona göre zarar durdur ve kâr al yerlerini kendisi koymak.
- Riski kurallarla sınırlamak (işlem başı %1, günlük %3, en çok 3 işlem).
- Hangi formasyonun para kazandırdığını formasyon başına raporlamak.
- MT5 strateji test aracında test edilebilmek, MT5 sanal sunucusunda çalışmak.

**Hedef olmayanlar**
- Kâr garantisi. Robot sadece kuralları uygular; kurallar kâr ettirmeyebilir.
- Başka semboller veya zaman dilimleri için ayar yapmak (robot başka grafikte
  çalışır ama varsayılan sayılar GOLDm 1 dakikalık için seçildi).
- Telegram bildirimi, web paneli, Python ile çalıştırma.

**Başarısızlık sayılacaklar (çalışsa bile)**
- Robotun Hasan'ın elle açtığı işlemlere dokunması.
- Riskin ayarlanan sınırları aşması (lot hesabı hatası, 3'ten fazla işlem,
  günlük sınırdan sonra işlem açması).
- Robotun "gördüğü" formasyonun grafikte görünmemesi; kullanıcının robotun
  neden işleme girdiğini anlayamaması.

## 3. Kısıtlar

- Platform: MetaTrader 5, XM Global. Sembol adı hesaba göre `GOLDm`, `GOLDm#`
  gibi değişebilir; robot eklendiği grafiğin sembolünü kullanır.
- Hesap **hedging** türünde olmalı. Netting hesapta 3 ayrı işlem tek pozisyonda
  birleşir; robot netting hesapta çalışmayı reddeder ve uyarı yazar.
- MQL5 sanal sunucusunda DLL ve dış program çalışmaz; robot saf MQL5 olmalı.
- Bu geliştirme ortamında MQL5 derleyicisi yok. Derleme kullanıcının
  bilgisayarında MetaEditor ile yapılır (bkz. Bölüm 9).
- 1 dakikalık altında mumlar küçük, spread görece büyük. Her mesafe spread'e
  ve ATR'ye (ortalama mum boyu) göre ayarlanır.
- Formasyon kararları sadece **kapanmış mumlarla** verilir; açık mum
  kullanılmaz (testte ve canlıda aynı sonuç için).

## 4. Yaklaşımlar

| Yaklaşım | Artı | Eksi |
|---|---|---|
| **A. Tek MQL5 robotu (seçildi)** | MT5 test aracında test edilir, MT5 sanal sunucusunda çalışır, en hızlı emir | MQL5'i burada derleyemiyoruz |
| B. Python + MetaTrader5 kütüphanesi | Depodaki Python koduna benzer | Strateji test aracı yok, sadece Windows VPS'te çalışır, terminal ayrıca açık kalmalı |
| C. Ayrı gösterge (çizim) + ayrı robot (işlem) | Göstergeyle formasyonlar ayrıca izlenir | İki program, iki kurulum; aynı kurallar iki yerde |

A seçildi: kullanıcının iki ihtiyacı (test aracında deneme, bilgisayar kapalıyken
çalışma) sadece A ile karşılanıyor. C'deki "grafikte görme" ihtiyacı A'da robotun
kendi çizimiyle karşılanır.

## 5. Kullanıcının verdiği kararlar

- Sembol GOLDm, zaman dilimi 1 dakika, hem alış hem satış.
- Grafik formasyonları + en çok işe yarayan 5 mum formasyonu. Liste
  (Bölüm 6.3 ve 6.4) kullanıcıya sunuldu, onaylandı.
- Zarar durdur formasyonun bozulduğu yerin biraz ötesinde; tam hedef
  formasyonun yüksekliği kadar (mumlarda zarar mesafesinin 1,5 katı).
- **Kâr al tam hedefe varmadan:** satışta hedef yolunun **%50'sinde**,
  alışta **%75'inde**.
- Aynı anda en fazla **3 işlem**.
- İşlem başı risk bakiyenin %1'i, günlük zarar sınırı %3, spread filtresi,
  gece yarısı ve Cuma kapanışına yakın işlem açmama, elle açılan işlemlere
  dokunmama.

## 6. Kurallar

### 6.1 Genel akış

Her yeni 1 dakikalık mum açıldığında (yani bir mum kapandığında) bir kez:

1. Açık işlemlerin başa baş kontrolü (bu kontrol her fiyat hareketinde de yapılır).
2. Cuma kapanış saati geldiyse robotun açık işlemlerini kapat.
3. Yeni işlem açmaya engel var mı bak: saat yasağı, günlük zarar sınırı,
   spread, açık işlem sayısı (3).
4. Tepe/dip listesini güncelle.
5. Formasyonları sırayla ara: OBO/TOBO → ikili tepe/dip → üçgen → kama →
   bayrak/flama → mum formasyonları. **Bir mumda en çok bir yeni işlem**
   açılır; ilk geçerli sinyal kazanır.
6. Sinyal için zarar durdur, kâr al ve lotu hesapla; geçersizse işlemi atla ve
   nedenini günlüğe yaz.
7. İşlemi aç, formasyonu grafiğe çiz.

Kısaltmalar: **ATR** = son 14 mumun ortalama boyu (ATR 14, 1 dakikalık),
sinyal mumundaki değeri kullanılır. Mum 1 = son kapanan mum, mum 2 = ondan
önceki, mum 3 = ondan önceki.

Robot grafiğin zaman diliminden bağımsız olarak her zaman sembolün 1 dakikalık
mumlarını kullanır.

### 6.2 Tepe ve dip bulma

- Bir mum, solundaki 3 ve sağındaki 3 mumdan yüksekse **tepe**, alçaksa
  **dip** adayıdır (sağındaki 3 mum kapanınca kesinleşir).
- Liste her zaman tepe-dip-tepe-dip diye sırayla gider. Arka arkaya iki tepe
  gelirse yüksek olan kalır (dipte alçak olan).
- Bir önceki zıt noktaya uzaklığı **1 ATR'den** küçük olan salınım gürültü
  sayılır ve listeye girmez.
- Her nokta: fiyat, mum zamanı, mum sırası.

### 6.3 Grafik formasyonları

Ortak kurallar:
- **"Eşit seviye"**: iki fiyatın farkı 0,5 ATR'den az.
- Formasyonun yüksekliği en az **2 ATR** olmalı; en fazla **120 mum** genişlikte olabilir.
- **Kırılım**: mum 1 çizginin ötesinde kapanır, mum 2 kapanmamıştır (ilk
  kapanış). Kırılım formasyonun son noktasından en geç **20 mum** sonra olmalı.
- Kırılımdan önce fiyat zarar durdur seviyesine (pay hariç) ulaşmışsa formasyon bozulmuştur, işlem açmaz.
- Tanımlara uymayan şekiller (ör. iki çizginin genişlediği yapılar, paralel kanallar) formasyon sayılmaz.
- Grafik formasyonlarında trend filtresi yok (çoğu dönüş formasyonu).
- Her formasyon bir kez işlem açar (formasyon türü + son noktasının zamanı ile tanınır).

| Formasyon | Tanım (son tepe/dipler) | Yön ve giriş | Zarar durdur | Tam hedef |
|---|---|---|---|---|
| **İkili tepe** | Tepe1, Dip, Tepe2; Tepe1 ≈ Tepe2; Tepe1'den önceki dip, Dip'ten alçak | Satış: Dip seviyesinin (boyun) altında kapanış | Yüksek tepenin üstü | Boyundan, tepe-boyun yüksekliği kadar aşağı |
| **İkili dip** | Ayna görüntüsü | Alış: boyunun üstünde kapanış | Alçak dibin altı | Boyundan aynı yükseklik kadar yukarı |
| **OBO** | Sol omuz, Dip1, Baş, Dip2, Sağ omuz; Baş iki omuzdan en az 0,5 ATR yüksek; omuzlar arası fark ≤ 1 ATR. Boyun çizgisi Dip1–Dip2'den geçer (eğik olabilir) | Satış: boyun çizgisinin altında kapanış | Sağ omzun üstü | Kırılım noktasından, baş ile başın altındaki boyun çizgisi noktası arası kadar aşağı |
| **TOBO** | Ayna görüntüsü | Alış: boyun çizgisinin üstünde kapanış | Sağ omzun altı | Aynı yükseklik kadar yukarı |
| **Üçgen** (simetrik, yükselen, alçalan) | Son 2 tepe ve son 2 dip. Üst çizgi tepelerden, alt çizgi diplerden geçer. Çizgiler daralır, kesişme noktası henüz geçilmemiştir. Bir çizgi "düz" ise (baştan sona değişimi ≤ 0,5 ATR) yükselen/alçalan üçgen | Hangi yöne kırılırsa: üstte kapanış alış, altta kapanış satış | Alışta üçgenin son dibinin altı, satışta son tepesinin üstü | Kırılımdan, üçgenin en geniş yeri kadar |
| **Kama** (yükselen, alçalan) | Son 2 tepe ve 2 dip; iki çizgi de aynı yöne eğimli (hiçbiri düz değil) ve daralıyor | Yükselen kama: alt çizginin altında kapanış satış. Alçalan kama: üst çizginin üstünde kapanış alış | Satışta kamanın son tepesinin üstü, alışta son dibinin altı | Kırılımdan, kamanın başlangıç genişliği kadar |
| **Bayrak / flama** (boğa) | Direk: en çok 20 mumda en az 4 ATR'lik yükseliş (dip → tepe). Sonra 5–40 mumluk dinlenme: direğin yarısından fazla geri gelmez, tepeler alçalır veya yatay gider. Üst çizgi direğin tepesinden ve dinlenmedeki son tepeden geçer | Alış: üst çizginin üstünde kapanış | Dinlenmenin en dibinin altı | Kırılımdan, direğin boyu kadar yukarı |
| **Bayrak / flama** (ayı) | Ayna görüntüsü | Satış: alt çizginin altında kapanış | Dinlenmenin en tepesinin üstü | Direğin boyu kadar aşağı |

### 6.4 Mum formasyonları

Ortak kurallar:
- **Trend filtresi**: alış sadece mum 1 kapanışı 50'lik üssel ortalamanın
  (EMA 50) üstündeyse, satış sadece altındaysa.
- **Yer filtresi** (sadece 1–3 numaralı dönüş formasyonları): alışta
  formasyonun en dibi son 10 mumun en dibi olmalı (geri çekilmenin sonu);
  satışta en tepesi son 10 mumun en tepesi olmalı.
- **"Gövde"** = açılış ile kapanış arası. Formasyondaki ana mumların gövdesi en az 0,3 ATR.
- **Tam hedef** = zarar durdur mesafesinin 1,5 katı.

| # | Formasyon | Alış tanımı (satış ayna görüntüsü) | Zarar durdur |
|---|---|---|---|
| 1 | **Yutan boğa / yutan ayı** | Mum 2 düşüş mumu, mum 1 yükseliş mumu; mum 1 gövdesi mum 2 gövdesinden büyük; mum 1, mum 2'nin açılışının üstünde kapanır ve en fazla mum 2'nin kapanışının 0,1 ATR üstünde açılır | İki mumun en dibinin altı |
| 2 | **Çekiç / kayan yıldız** | Mum 1'in alt fitili gövdesinin en az 2 katı, üst fitili gövdesinden büyük değil, mum boyu en az 0,5 ATR (rengi önemsiz) | Mum 1'in dibinin altı |
| 3 | **Sabah yıldızı / akşam yıldızı** | Mum 3 büyük düşüş mumu (gövde ≥ 0,5 ATR); mum 2 küçük gövdeli (≤ mum 3 gövdesinin 0,3 katı); mum 1 yükseliş mumu, mum 3 gövdesinin ortasının üstünde kapanır | Üç mumun en dibinin altı |
| 4 | **Üç beyaz asker / üç kara karga** | Mum 3, 2, 1 yükseliş mumu; kapanışlar sırayla yükselir; her mum bir öncekinin gövdesi içinde (0,1 ATR pay ile) açılır; üst fitiller gövdenin 0,3 katından kısa | Mum 3'ün dibinin altı |
| 5 | **İç mum kırılımı** | Mum 2, mum 3'ün içinde (tepesi ve dibi mum 3'ün aralığında); mum 1, mum 3'ün tepesinin üstünde kapanır | Mum 2'nin dibinin altı |

### 6.5 Zarar durdur, kâr al, başa baş

- **Pay** ("biraz öte") = o anki spread + 0,1 ATR. Zarar durdur, formasyonun
  ilgili noktasından bu pay kadar ötededir.
- **Giriş** piyasa fiyatından (alışta Ask, satışta Bid), sinyal mumu kapanır kapanmaz.
- **Tam hedef mesafesi** = tam hedef fiyatı ile giriş fiyatı arası.
- **Kâr al** = giriş ± tam hedef mesafesi × katsayı. Katsayı **alışta 0,75,
  satışta 0,50** (ayarlanabilir, mum ve grafik formasyonlarının hepsinde aynı).
- **Başa baş** (varsayılan açık): fiyat girişten kâr ala kadar olan yolun
  **yarısına** gelince zarar durdur, giriş fiyatına (spread kadar kârlı tarafa)
  çekilir. Bir işlemde bir kez yapılır.
- **İşlem atlanır**, eğer:
  - zarar durdur mesafesi 5 ATR'den büyükse (formasyon çok dağınık),
  - zarar durdur mesafesi spread'in 3 katından küçükse,
  - kâr al mesafesi spread'in 2 katından küçükse,
  - fiyat sinyal anında zaten kâr al seviyesini geçmişse,
  - zarar durdur veya kâr al, aracı kurumun izin verdiği en yakın mesafeden
    (stop seviyesi) daha yakınsa.
- **Not:** Erken kâr al nedeniyle kazanan işlem, kaybedenden az kazandırabilir
  (ör. ikili tepede satış yaklaşık 0,5'e 1). Bu yüzden "kâr al, zarar durdurdan
  uzak olmalı" kuralı **kullanılmaz**; formasyonun işe yarayıp yaramadığını
  formasyon başına sonuç tablosu gösterir (Bölüm 6.9).

### 6.6 Lot hesabı

- Varsayılan: **risk yüzdesi**. Riske atılan para = bakiye × %1.
- 1 lotun zarar durdurda ettireceği zarar MT5'ten hesaplanır
  (`OrderCalcProfit` ile; sembolün lot büyüklüğü otomatik gelir).
- Lot = riske atılan para ÷ 1 lotun zararı; sembolün lot adımına göre aşağı
  yuvarlanır, en büyük lotla sınırlanır.
- Hesaplanan lot sembolün en küçük lotundan küçükse işlem **açılmaz** (risk
  aşılmasın diye) ve günlüğe neden yazılır.
- Seçenek: **sabit lot** (varsayılan 0,01).

### 6.7 İşlem kuralları

- Aynı anda robotun en fazla **3** açık işlemi olur (bu sembolde, bu robotun
  numarasıyla).
- Açık işlemler hep **aynı yönde**: alış açıkken gelen satış sinyali yok
  sayılır (tersi de).
- Aynı formasyon iki kez işlem açmaz; bir mumda en çok bir yeni işlem açılır.
- İşlemin açıklamasına formasyonun kısa adı yazılır (ör. `IKILI_TEPE`,
  `YUTAN_BOGA`).

### 6.8 Güvenlik kuralları

- **Robot numarası** (magic number): robot sadece bu numaralı işlemlere dokunur.
- **Spread filtresi**: spread 50 puandan büyükse yeni işlem yok (varsayılan;
  demoda GOLDm'in olağan spread'ine bakılıp ayarlanacak).
- **Günlük zarar sınırı**: gün başı bakiyesine göre robotun bugün kapanmış
  işlemleri + açık işlemlerinin anlık sonucu **-%3'e** ulaşırsa o gün yeni
  işlem açılmaz. Açık işlemler kendi zarar durdurlarıyla devam eder. Gün,
  sunucu saatine göre. Robot gün ortasında yeniden başlatılırsa gün başı
  bakiyesi, hesabın bugün kapanmış işlemlerinden geri hesaplanır.
- **Saat yasağı**: sunucu saatiyle 23:30–01:30 arası yeni işlem yok (gece
  yarısı spread açılır).
- **Cuma**: sunucu saatiyle 21:00'den sonra yeni işlem yok; 22:30'da robotun
  açık işlemleri kapatılır (hafta sonu boşluğu riskine karşı; ayardan kapatılabilir).
- **Hesap kontrolü**: netting hesapta, otomatik işlem kapalıysa veya grafik
  1 dakikalık değilse robot başlarken açık bir uyarı yazar. Netting'de hiç
  çalışmaz; grafik başka zaman dilimindeyse çalışır ama çizimler o grafikte
  doğru yerde görünmeyebilir.
- Emir doldurma türü sembolün izin verdiği türden seçilir (XM için gerekli).

### 6.9 Grafikte çizim ve sonuç tablosu

- **Çizim** (varsayılan açık): işlem açılan her grafik formasyonu için
  tepe/dipleri birleştiren çizgiler, boyun veya kenar çizgisi ve formasyonun
  adı; mum formasyonları için ok ve ad. Zarar durdur ve kâr al seviyeleri
  kısa yatay çizgilerle. Grafikte en son 100 çizim tutulur. Test aracının
  görsel modunda da çalışır.
- **Sonuç tablosu**: robot durdurulduğunda veya test bittiğinde "Uzmanlar"
  günlüğüne her formasyon için bir satır yazar: işlem sayısı, kazanma oranı,
  net kâr, kâr faktörü. Formasyon adı işlemin **giriş** kaydından alınır
  (çıkışta aracı kurum açıklamayı değiştirebilir).

## 7. Ayarlar (başlangıç değerleri)

Bütün sayılar başlangıç değeridir; strateji test aracında ayarlanacak.

| Grup | Ayar | Varsayılan |
|---|---|---|
| Genel | Robot numarası | 20261212 |
| Genel | Çizim açık mı | Evet |
| Risk | Lot türü | Risk yüzdesi (seçenek: sabit lot) |
| Risk | İşlem başı risk | %1 |
| Risk | Sabit lot | 0,01 |
| Risk | En fazla açık işlem | 3 |
| Risk | Günlük zarar sınırı | %3 |
| Risk | En fazla spread | 50 puan |
| Kâr/zarar | Alışta kâr al katsayısı | 0,75 |
| Kâr/zarar | Satışta kâr al katsayısı | 0,50 |
| Kâr/zarar | Mum formasyonu tam hedefi (zararın katı) | 1,5 |
| Kâr/zarar | Pay (ATR katı, spread'e eklenir) | 0,1 |
| Kâr/zarar | En büyük zarar mesafesi (ATR katı) | 5 |
| Kâr/zarar | En küçük zarar mesafesi (spread katı) | 3 |
| Kâr/zarar | En küçük kâr mesafesi (spread katı) | 2 |
| Kâr/zarar | Başa baş açık mı / kâr al yolunun ne kadarında | Evet / 0,5 |
| Saat | Yasak başlangıç / bitiş (sunucu) | 23:30 / 01:30 |
| Saat | Cuma yeni işlem son saati / kapanış saati | 21:00 / 22:30 |
| Saat | Cuma kapanışta işlemleri kapat | Evet |
| Tepe/dip | Sol / sağ mum sayısı | 3 / 3 |
| Tepe/dip | En küçük salınım (ATR katı) | 1,0 |
| Grafik | Eşit seviye payı (ATR katı) | 0,5 |
| Grafik | En küçük formasyon yüksekliği (ATR katı) | 2,0 |
| Grafik | En büyük formasyon genişliği (mum) | 120 |
| Grafik | Kırılım için en çok bekleme (mum) | 20 |
| Grafik | OBO: baş farkı / omuz farkı (ATR katı) | 0,5 / 1,0 |
| Grafik | Bayrak: direk en az (ATR katı) / en çok mum | 4 / 20 |
| Grafik | Bayrak: en çok geri çekilme / dinlenme mum aralığı | 0,5 / 5–40 |
| Mum | Trend ortalaması (EMA) | 50 |
| Mum | En küçük gövde (ATR katı) | 0,3 |
| Mum | Yer filtresi mum sayısı | 10 |
| Açma/kapama | 10 formasyonun her biri ayrı ayrı | Hepsi açık |

## 8. Dosyalar

- `mt5/AltinFormasyonRobotu/AltinFormasyonRobotu.mq5` — robot: MT5 ile
  konuşan kısım (emir, saat, risk, çizim, tablo).
- `mt5/AltinFormasyonRobotu/Formasyonlar.mqh` — saf hesap: tepe/dip,
  formasyon tanıma, zarar durdur/kâr al hesabı. MT5 emir fonksiyonu kullanmaz;
  mum dizisi alır, sinyal döndürür.
- `mt5/referans/formasyonlar.py` ve `mt5/referans/test_formasyonlar.py` —
  aynı kuralların Python karşılığı ve birim testleri (Bölüm 9).
- `mt5/README.md` — Türkçe kurulum ve kullanım kılavuzu: dosyaları MT5'e
  kopyalama, MetaEditor'da derleme, grafiğe ekleme, ayarlar tablosu, strateji
  test aracında deneme ("gerçek tiklere dayalı her tik", M1, GOLDm), demo,
  MT5 sanal sunucusuna taşıma.
- Kök `README.md`'ye robotu anlatan kısa bir bölüm ve `mt5/README.md` bağlantısı.

## 9. Doğrulama

Bu ortamda MQL5 derlenemediği için:
1. Formasyon kuralları önce Python'da yazılır ve sentetik mum dizileriyle
   birim testlerinden geçer (depodaki RSI botu gibi `unittest`). Her formasyon
   için en az bir "bulmalı" ve bir "bulmamalı" testi; zarar durdur/kâr al ve
   lot hesabı testleri.
2. `Formasyonlar.mqh` aynı kuralları birebir uygular.
3. Aynı test vakaları robotun içine de konur: "Kendini test et" ayarı açıkken
   robot testleri MT5'te çalıştırır, sonucu günlüğe yazar ve durur. Böylece
   MQL5 kodu da aynı sonuçları verdiğini kullanıcının bilgisayarında gösterir.
4. Kullanıcı MetaEditor'da derler; hata çıkarsa ekran görüntüsü veya metni
   gönderir, düzeltilir.
5. Strateji test aracında görsel modda çizimler kontrol edilir, sonra en az
   birkaç hafta demo hesap.

## 10. Benim verdiğim kararlar (kullanıcı kontrol etsin)

- Erken kâr al yüzünden "kâr al ≥ zarar durdur" kuralı kaldırıldı; yerine
  "kâr al en az 2 spread" kuralı (Bölüm 6.5).
- Başa baş, sabit bir mesafede değil, kâr al yolunun yarısında (erken kâr al
  ile uyumlu olsun diye).
- Bir mumda en çok bir yeni işlem; formasyon sırası OBO/TOBO → ikili tepe/dip
  → üçgen → kama → bayrak → mum formasyonları.
- Hesaplanan lot en küçük lottan küçükse işlem açılmaz.
- Cuma 22:30'da açık işlemler kapatılır.
- Günlük sınıra ulaşınca açık işlemler kapatılmaz, sadece yeni işlem açılmaz.
- Grafik formasyonlarında trend filtresi yok; mum formasyonlarında var.
- 5 mum formasyonu: yutan, çekiç/kayan yıldız, sabah/akşam yıldızı, üç
  asker/üç karga, iç mum kırılımı. Hiçbirinin 1 dakikalıkta tek başına kâr
  ettirdiği kanıtlı değil; sonuç tablosu bunu gösterecek.

## 11. Yapımcıya kalanlar

- Tepe/dip listesinin ve çizgi kesişim hesaplarının kod düzeyindeki ayrıntıları.
- Formasyonlar çakışırsa (ör. bayrak aynı zamanda kama gibi görünürse) Bölüm
  6.1'deki sıra yeterli; ek kural gerekmez.
- Çizim nesnelerinin renk ve adlandırması.
- Test vakalarındaki sentetik mum dizilerinin şekli.
- Spread varsayılanı (50 puan) demodan sonra README'de önerilecek değerle güncellenebilir.
