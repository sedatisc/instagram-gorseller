# ÇALIŞMA TALİMATI

Bu depo @sermenkreatif Instagram hesabının içerik üretim hattıdır. Bu
dosyayı okuyan oturumun önceki konuşmalardan haberi yoktur; ihtiyacı olan
her şey bu depodadır.

> **22 Aralık 2026'da yeniden yazıldı.** Önceki hâli `DURUM.json`,
> Metricool ve 08.12/12.38/20.42 ızgarasıyla çalışan eski hattı
> anlatıyordu; o hat yürürlükte değil. `DURUM.json` diye bir dosya artık
> yok, Metricool'dan planlama yapılmıyor, yayını Buffer yapıyor.
> Mimarinin tamamı `YAPI.md` içinde; burası günlük çalışmanın ne yapacağını
> anlatıyor.

## Görev

Hat büyük ölçüde kendi kendine dönüyor: plan `icerik.json`'dan türüyor,
onaylı günler `otomasyon/hafta-kilit.json`'da kilitli, her gece Buffer o
günün gönderilerini alıp saatiyle planlıyor. **Günlük çalışmanın işi
üretmek değil, hattın aksadığı yeri bulmak ve kuyruğu beslemek.**

Her gün 3 gönderi: 09.00, 13.00, 20.00. Sayı artırılmaz. Hikaye yayını
**kapalı** (`sira.HIKAYE_ACIK = False`) — ne gönderi hikayesi ne önizleme
hikayesi üretiliyor; yalnız kampanya kayıtlarının kendi hikayesi çıkıyor.

## Sabitler

- Depo: `sedatisc/instagram-gorseller`, dal `main`
- Zaman dilimi: `Europe/Istanbul`
- Instagram: `@sermenkreatif` (işletme hesabı, Buffer'a bağlı)
- Görsel barındırma: bu depo. Adres kalıbı commit'e sabitli:
  `https://raw.githubusercontent.com/sedatisc/instagram-gorseller/<sha>/<yol>`
  (`yayinla.ham()` üretiyor; dalı değil commit'i veriyor ki kare sonradan
  değişse bile planlanmış gönderi aynı kalsın)
- **Çıktı biçimi JPEG.** Instagram Graph API'si `/media` ucunda yalnız JPEG
  kabul ediyor, PNG'de kap oluşturma hata veriyor; reels kabında da ses
  akışı zorunlu. `uret.py` ve `arac/html/sistem.py` sRGB profilli JPEG
  yazıyor, `reels.py` videoya sessiz AAC yolu ekliyor. PNG yazan bir yol
  açma. Sitenin `.webp` adresleri de doğrudan verilmiyor — Instagram
  indiremiyor; `arac/urun_gorsel_aktar.py` JPEG kopyasını depoya aktarıyor.
- Metricool **kullanılmıyor.** Hesap duruyor ve `getScheduledPosts` boş
  dönüyor. Oraya gönderi eklenmeyecek: aynı gönderi hem Buffer'dan hem
  Metricool'dan çıkar ve iki kez yayınlanır.

## Ortam

`uret.py` yalnız Pillow'a ihtiyaç duyar. Yoksa:
`pip install pillow --break-system-packages`. Yazı tipleri ve logo depoda
(`fonts/`, `marka/`), indirmeye gerek yok. Ürün ve kampanya kareleri
tarayıcıda basılıyor (`arac/html/sistem.py`, Chromium + Playwright).

## Hat nasıl işliyor

| Katman | Dosya | Ne yapıyor |
|---|---|---|
| Tek kaynak | `icerik.json` | Her gönderi bir satır. Durum: `hazir` · `yayinlandi` · `beklemede` · `iptal` · `katalogdan-dustu`. Tarih tutulmuyor. |
| Takvim | `sira.py` | `hazir` işleri kategorisindeki sırayla günlere diziyor, `YAYIN-LISTESI.md` ve `yayin-paketi.html` üretiyor |
| Onay | `otomasyon/hafta-kilit.json` | Onaylanmış günler. Kilitli gün kıpırdamaz; stoktan düşen ürün kilitli günde de atlanır |
| Yayın | `otomasyon/buffer_gonder.py` | Günün işlerini Buffer'a saatiyle planlıyor, `otomasyon/buffer-defter.json`'a yazıyor |
| Katalog | `arac/katalog_plan.py` | Mağazadaki yeni baskı ürünlerini plana sokuyor (her gece 23.40 TSİ) |

Kategoriler: `rehber` · `baski` · `magaza` · `proje` · `uygulama` ·
`kampanya`. Slotlar `s1` sabah, `s2` öğle, `s3` akşam; `s2` ve `s3` baskı
ürününü tercih ediyor, `s1` dönen kategoriyi. Ayrıntı `YAPI.md`.

`otomasyon/yayinla.py` (Instagram Graph API) ve `otomasyon/youtube.py`
**uykuda** — gereken anahtarlar (`IG_USER_ID`, `IG_TOKEN`,
`YT_REFRESH_TOKEN`) tanımlı değil. Yayını Buffer yapıyor; `yayinla.py`
yalnız kare/metin/adres doğrulaması ve `ham()` adresleri için kullanılıyor.

## Adımlar

**1. Durumu oku.** Sırayla:

```
git pull origin main
cat otomasyon/SON-BUFFER.md          # gece gönderimi oldu mu
python3 sira.py --eksik              # boş slot sayısı
head -40 YAYIN-LISTESI.md            # önümüzdeki günler
```

`SON-BUFFER.md`'nin tarihi bugün değilse gece gönderimi yapılmamıştır —
2. adıma bak.

**2. Gece gönderimi kaçtıysa elle başlat.** GitHub'ın zamanlayıcısı
güvenilir değil (23 Kasım'da 4, 24 Kasım'da 8 saat gecikti, 25 Kasım
gecesi hiç tetiklenmedi); bu yüzden gecede beş deneme var. Hepsi kaçmışsa
ve günün ilk gönderi saati (09.00) gelmemişse:

```
gh api -X POST repos/sedatisc/instagram-gorseller/actions/workflows/buffer.yml/dispatches \
  -f ref=main -f "inputs[kuru]=false" -f "inputs[kontrol]=false" -f "inputs[gun]="
```

`inputs[kuru]` varsayılanı `true`'dur; `false` yazmazsan hiçbir şey
göndermez.

> **`otomasyon/TETIK`'i bunun için kullanma.** Dosyanın yanındaki yorum
> "o günün henüz gönderilmemiş işleri Buffer'a gider" diyor ama iş akışının
> push yolu `buffer_gonder.py --zorla --sadece-kampanya` çalıştırıyor:
> yalnız kampanya kayıtlarını gönderiyor. Kampanyası olmayan bir günde
> "bu gün için iş yok" deyip boş dönüyor. 22 Aralık 2026'da bu yanılgı
> yaşandı. TETIK gün içinde **kampanya** eklemek içindir; ilk satırına
> `geri-al:`, `yeniden:` ya da `simdi:` yazılarak dar işler de yapılıyor.

Gönderim ikiye katlanmaz: `buffer-defter.json` gönderilmiş anahtarı
atlıyor ve gönderilen iş `icerik.json`'da `yayinlandi` oluyor.

**3. Kuyruğu kontrol et.** Kilit (`otomasyon/hafta-kilit.json`) kaç güne
yetiyor? Beş günün altına düştüyse haftayı onaya hazırla:

```
python3 arac/hafta_onay.py            # yarından 7 gün → otomasyon/hafta-onay.json
```

Tabloyu "Haftalık onay tablosu" iş akışı çiziyor (internet gerekiyor).
**Kilidi kendiliğinden yazma** — `arac/hafta_kilitle.py` yalnız İlhan onay
verdikten sonra çalıştırılıyor.

**4. Boş slot gerçekten boş mu, bak.** `YAYIN-LISTESI.md`'de "boş" görünen
bir slotun iki sebebi olabilir:

- **Katalogdan düşmüş ürün.** `icerik.json`'da durumu `katalogdan-dustu`
  ise ürün stokta yok; kilitli günde bilerek atlanıyor, satılmayan ürün
  paylaşılmıyor. **Doldurma.**
- **Kuyruk kurumuş.** Kategoride `hazir` iş kalmamışsa 5. adıma geç.

**5. Eksik varsa üret.** `rehber`, `proje` ve `uygulama` kuyrukları elle
besleniyor; `baski` ve `magaza` katalogdan geliyor. Üretim yolu konuya göre:

- **Rehber/teknik gönderi** — `PLAN.md`'deki ilgili kategori tablosundan
  kullanılmamış en küçük numaralı konuyu al, spec JSON yaz (şema:
  `SEMA.md`), sonra `python3 uret.py <spec.json> <YYYY-AA-GG-slug>/`.
  Slayt sayısı `PLAN.md`'deki tür sütununa uyacak: rehber 4, liste ise
  başlıktaki sayı + kapak + kapanış.
  *(`PLAN.md`'nin başlığı hâlâ "4 gönderi" ve `DURUM.json` diyor; konu
  tabloları geçerli, baştaki kuyruk tarifi değil.)*
- **Ürün kartı** — `python3 arac/kart_html.py <spec.json> <klasor>`;
  ad, fotoğraf ve özellikler `otomasyon/urun-bilgi.json`'dan geliyor.
  Ayrıntı `arac/BENIOKU.md`.
- **Cihaz tanıtımı** — `cihazlar/` altında 37 cihaz doğrulanmış veriyle
  duruyor, spec'i elle yazma: `python3 cihaz.py --sira` ile sıra,
  `python3 cihaz.py cihazlar/<marka>/<ad>.json <klasor>` ile spec + metin.
  Sıra ve fotoğraf durumu `cihazlar/BENIOKU.md`'de. Fotoğrafı olmayan
  cihaz planlanmıyor.
- **Pano gönderisi** — malzeme/ürün karşılaştırmalarında `pano` kapak tipi
  (bkz. `SEMA.md`): tek karede açık zeminli üç sütunlu bilgi panosu.
  Karusel değil. Sütun görselleri arka planı temizlenmiş PNG olmalı,
  `arac/BENIOKU.md` anlatıyor. `slaytlar` boş, `kapanis` null.

**5b. Spec'i sakla.** Yazdığın spec JSON'unu gönderi klasörüne `spec.json`
olarak koy. Sonradan yeniden üretmek gerekirse bu şart.

**5c. Metni de klasöre yaz.** Gönderi metnini ve ilk yorumu klasöre
`metin.md` olarak kaydet — her gönderi için, planlamadan önce. Biçim:

```
## Gönderi metni

<metin>

## İlk yorum

<tek cümle>
```

Metin yalnız yayın aracında kalırsa, planlama durduğu anda o günün metni
kayboluyor; 10-11 Ekim'de bu oldu. `metin.md` olmayan klasör tamamlanmış
sayılmıyor.

**5d. Reels gerekiyorsa üret.** Aynı spec'ten dikey video çıkıyor:

```
python3 reels.py <klasor>/spec.json <klasor>/reels.mp4
```

1080 × 1920, 30 fps, ~23 saniye, sessiz. Ses Instagram'da ekleniyor.
Sahne sırası: kanca → künye şeridi → her slayttan bir kart sahnesi (en çok
3) → kapanış. `kapak.gorsel` dosyasının yanında `<ad>-reels.jpg` varsa
video onu kullanıyor (1080 × 1240, konu alta yakın). Cihaz tanıtımlarında
Reels zorunlu. **Şu an kuyrukta hiç reels yok** — `icerik.json`'daki 18
reels kaydının hiçbiri `hazir` değil, 21.00 slotu her gün boş.

**6. Ürettiğini kontrol et.** Her gönderinin 1. slaydını, son slaydını ve
varsa `hikaye.jpg`'yi `Read` ile aç ve bak: yazı taşmış mı, öğeler üst
üste binmiş mi, etiket kırpılmış mı, panel boş mu duruyor. Sorun varsa
spec'i düzelt ve yeniden üret. Kontrol etmeden kuyruğa ekleme.

**7. Depoya yükle ve adresleri doğrula.** Klasörü commit edip push et,
sonra her kare adresini `curl -sI` ile doğrula; hepsi 200 dönmeli. 200
dönmeyen kare kuyruğa girmez, sonraki çalışmaya kalır.

**8. Kuyruğa al.** `icerik.json`'a kaydı ekle (`klasor`, `kategori`,
`konu`, `durum: "hazir"`, `kare`, varsa `reels: true`), sonra:

```
python3 sira.py                                   # listeyi ve paketi üret
python3 otomasyon/buffer_gonder.py --kuru --gun <YYYY-AA-GG>
```

Kuru çalışma kare sayısını, metin uzunluğunu ve adresleri doğruluyor;
`metin.md` yoksa ya da klasörde JPEG kare yoksa hata veriyor — yayın
anında değil, şimdi görülmesi gereken hata budur. Kuru çalışma
`otomasyon/SON-BUFFER.md`'nin üzerine yazıyor; commit etme, `git checkout`
ile geri al.

Commit edip push et. Gece gönderimi gerisini hallediyor.

**9. Elle paylaşılan işi düş.** Bir iş plan dışında paylaşıldıysa
`python3 sira.py yayinlandi <klasor> [gg.aa.yyyy]` — yoksa konu kuyrukta
kalıp ikinci kez paylaşılıyor. Beklemeye almak için
`sira.py beklet <klasor> <neden>`, geri almak için `sira.py geri <klasor>`.

## Paylaşım saatleri

| Slot | Saat | Tercih |
|---|---|---|
| `s1` sabah | 09.00 | dönen kategori (rehber → mağaza → proje → uygulama), arada baskı |
| `s2` öğle | 13.00 | baskı ürünü |
| `s3` akşam | 20.00 | baskı ürünü |
| reels | 21.00 | günde tek video |

Saatler her gün aynı; `sira.IZGARA` içinde duruyor. Önce güne göre birkaç
dakika kaydırılıyordu, düzensiz görünüyordu ve akşamın en yoğun saati
(20.00–22.00) hiç kullanılmıyordu. Anma günlerinde (`sira.ANMA`) sabah
ticari gönderi çıkmıyor.
## Görsel kuralları

Görsel dil `uret.py` içinde kodlanmış; bozma. İstenen his: dev başlık, yoğun bilgi, canlı renk. Dikkat çekici olacak, sakin ve editoryal değil.

**Stil anahtarı (9 Ekim 2026).** Zemin ve panel işlenişi `stil` alanına bağlandı; renk, tipografi ve bilgi yoğunluğu değişmedi.

- `duru` (varsayılan) — zeminde çapraz neon huzme yok, metin arkasında parıltı yok, veri satırları panel çerçevesi olmadan doğrudan zeminin üstünde ve üstteki metin sütunuyla aynı hizada. Panel içeriğe göre kısalıyor.
- `neon` — eski görünüm. Tek gönderide `"stil": "neon"` ile, hepsinde `uret.py` içindeki `STIL` varsayılanıyla geri alınıyor.

Bu bir sadeleştirme; yukarıdaki "sadeleştirme" yasağının istisnası ve İlhan'ın talebiyle yapıldı. Kendiliğinden daha ileri gidilmeyecek: kart rengi, rakam boyu, bilgi yoğunluğu azaltılmayacak.

**Fotoğraf aramadan "bulunamıyor" deme (10 Ekim 2026).** Web indirmesi
kapalı ama GitHub anonim klonu açık; Raspberry Pi ve Espressif ürün
fotoğraflarını kendi dokümantasyon depolarında tutuyor ve oradan
alınabiliyor. Bir ürün görseli lazım olduğunda sıra: (1) İlhan'ın
gönderdiği kare, (2) üreticinin GitHub deposu, (3) yer tutucu.
Ayrıntı ve lisans şartları `gorsel/BENIOKU.md` içinde. Bu kaynaktan
alınan görsel CC BY-SA 4.0 ile geliyor; atıf `metin.md`'ye yazılacak
ve İlhan'a söylenecek.

**Pano = karşılaştırma, vitrin değil (10 Ekim 2026).** Üç sütun aynı
soruya verilen üç farklı cevap olmalı. Birbirinin alternatifi olmayan
ürünleri (kurutucu + hotend gibi) yan yana dizme; okur "hangisini
alayım" diye bakıyor ve cevap çıkmıyor. Ayrıntı `PANO-SIRASI.md`.



**Kapak düzeni her gönderide değişir.** Tekdüzelik merak uyandırmıyor. `spec["kapak"]["tip"]` ile seç, arka arkaya aynı tipi kullanma:

| tip | Ne zaman | Nasıl görünür |
|---|---|---|
| `rakam` | Konunun merkezinde bir sayı, oran veya ayar varsa (%15 dolgu, 4,7 kΩ, 0,2 mm, 3 duvar) | Dev rakam ekranı dolduruyor, altında ne anlama geldiği |
| `carpisma` | İki seçenek karşı karşıyaysa (röle/MOSFET, PLA/PETG, dahili/harici) | Çapraz bölünmüş zemin, üstte kırmızı altta yeşil, iki etiket |
| `yakin` | Şema ya da tablo tek başına ilgi çekiciyse | Çizim %180 büyütülüp kenarlardan taşıyor, üstte karartma, vurgulanan parça yanıyor |
| `izgara` | Konu birden çok somut sayıya iniyorsa (ayar tablosu, sıcaklık/hız değerleri, kontrol listesi) | 5-7 renkli kart, her birinde dev sarı rakam — kopya kâğıdı |
| `liste` | Başlıkta sayı geçen sıralı liste gönderileri ("10 alet", "8 kart", "6 karar") | Solda ikonlu satırlar, sağda görsel ya da izometrik kule |
| `klasik` | Diğerleri | Başlık üstte, panel altta |

`rakam` ek alanlar ister: `ustbilgi`, `rakam`, `rakam_alt`.
`carpisma` ek alanlar ister: `sol_etiket`, `sag_etiket`, `sol_metin`, `sag_metin`. Etiketler tek kelime olsun; uzun etiket açıklamayı alt satıra itiyor.
`yakin` mevcut `cizim` ve `vurgu` alanlarını kullanır.

İki kısıt var, bunlara uy:
- **`yakin` yalnız `cizim` olan gönderilerde.** Çizimi kenarlardan taşırıyor; tabloda sağa yaslı değerler kırpılıyor.
- **`carpisma` yalnız `koyu` zeminde.** Kırmızı ve yeşil yarımlar renkli zeminde birbirine karışıyor.
`izgara` `kartlar` listesi ister: her kartta `etiket`, `deger`, `alt`, `renk`, isteğe bağlı `durum` (`dogru`/`yanlis`) ve `genis`.
`liste` kapağında `gorsel/` klasöründe uygun bir dosya varsa `"gorsel": "atolye.png"` ekle — sağ sütun o görselle doluyor. Dosya yoksa alanı hiç yazma, üretici kuleyi kendisi çiziyor.
`liste` `satirlar` listesi ister: her satırda `etiket`, `deger`, `ikon`, `renk`. 5-10 satır; her satırda farklı ikon ve farklı renk kullan. Başlıkta sayı geçen gönderilerde (`10 ALET`, `8 KART`) `rakam` yerine bunu seç — kapak hem sayıyı hem listenin kendisini gösteriyor.

Kapanış slaydı dışındaki her karede sağ altta otomatik **KAYDIR →** işareti çıkıyor; spec'te bir şey yapmaya gerek yok.

**`izgara`yı olabildiğince sık kullan.** Rakip hesaplarda en çok kaydedilen ve yollanan biçim bu: tek karede yoğun, somut, sonradan lazım olacak bilgi. Bir konu sayıya indirgenebiliyorsa `izgara` seç.

**Her kartta gerçek bir sayı olsun.** "Yüksek", "düşük", "dengeli" yazma; 0,20 mm · 205-215 °C · 60 mm/s · %15 yaz. Kaydedilmeyi sağlayan şey kavram değil rakam.

**Kartın `alt` metni iki satıra sığsın** — yaklaşık 55 karakter. Üretici sığmayan metinde puntoyu düşürüp üçüncü satıra geçiyor, o zaman dev rakam eziliyor. Uzun açıklamayı `genis` karta koy.

**Her kartta simge olsun ve her kart farklı renkte olsun.** Kartı canlı yapan şey bu ikisi. Tek renge bağlı kalma — turuncu, kırmızı, mavi, yeşil, mor, sarı, camgöbeği hepsi serbest; önemli olanı `genis` yapıp `durum` rozeti ver.

Simgeler: `katman` · `nozzle` · `makara` · `kup` · `isi` · `hiz` · `duvar` · `tabla` · `uyari` · `zaman` · `cip` · `pil` · `dalga` · `damla` · `terazi` · `dis` · `olcu` · `soru`

**Zemin de her gönderide değişir.** `spec["zemin"]` ile seç. Hepsi siyah olursa akışta tek düze görünüyor:

| zemin | Nasıl görünür |
|---|---|
| `koyu` | Siyaha yakın, köşeden geçen neon huzmeler — kurulu neon dil |
| `acik` | Aydınlık gri-mavi, koyu lacivert yazı, kart rakamları kendi renginde |
| `indigo` | Derin mor-mavi, altın sarısı vurgu |
| `kobalt` | Koyu mavi, su yeşili vurgu |
| `okyanus` | Derin petrol, sarı vurgu |
| `orman` | Koyu yeşil, limon vurgu |
| `mor` | Mor, pembe vurgu |
| `kiraz` | Koyu vişne, şeftali vurgu |

`acik` zeminde kart rakamları kartın kendi rengini alıyor, panel beyaza dönüyor, şema koyu mürekkeple çiziliyor — hepsi otomatik, ek alan gerekmez.

**Günün üç gönderisi hem `tip` hem `zemin` bakımından farklı olacak.** Aynı gün iki `klasik` ya da iki `koyu` çıkmayacak. Ard arda iki günde aynı kombinasyon tekrarlanmayacak. Haftada en az bir `acik` gönderi olsun — akışta koyu kareler arasında o fark ediliyor.

Sabit olanlar:
- Kategori rengi: elektronik camgöbeği, 3D baskı turuncu, proje mor
- Kapakta iki satır Anton başlık — birinci kontrast renkte, ikinci vurgu renginde ve ışık halesi
- Panel: çerçeveli kart, içinde ızgara, dışında parıltı
- Hikaye 1080 × 1920; üstteki ve alttaki 250 px'e içerik girmez, Instagram arayüzü kapatıyor
- Vurgu hale olarak bileşeni sarar, vurgulanmayan her şey söner

Bunlar sabittir. Kapak düzeni, zemin ve kompozisyon değişkendir — her gönderi aynı görünmemeli.

**Ürettikten sonra kontrol et.** Her gönderinin 1. slaydını, son slaydını ve `hikaye.jpg` dosyasını `Read` ile aç ve bak: yazı taşmış mı, öğeler üst üste binmiş mi, etiket kırpılmış mı, panel boş mu duruyor. Sorun varsa spec'i düzelt ve yeniden üret. Kontrol etmeden kuyruğa ekleme.

## Metin kuralları

**Hashtag tam 5 tane.** Instagram sınırı bu, fazlası kırpılıyor. Dizilim:
`#sermenkreatif` + kategori + topluluk + konu + `#makerturkiye`
Kategori etiketi: `#3dbaski` · `#elektronik` · `#maker`
Türkçe karakter kullanma: `#3dbaski`, `#3dbaskı` değil.

**Açıklama metni.** İlk cümlede aranabilir terim birebir geçsin ("ESP32 deep sleep akım ölçümü" gibi) — erişimi hashtag değil bu taşıyor. 4-8 satır. Sonunda çağrı: "kaydet" değil, **"bu … olan bir arkadaşın varsa ona yolla"**. Gönderme sinyali algoritmada en ağır basan şey.

**Yazım.** Marka, model ve protokol adları çevrilmez ve olduğu gibi yazılır: ESP32, Raspberry Pi, PETG, MOSFET, MQTT, I2C, PLA, STL, slicer, firmware. Türkçesi yerleşmiş terimlerde Türkçe kullanılır: direnç, kondansatör, katman, dolgu, duvar.

Kesme işareti okunuşa göre: ESP32'ye, PLA'yı, PETG'yi, STL'yi, I2C'de, MOSFET'in. Cins isimde ek ayrılmaz: dirençler, katmanda.

Sayı ve birim arasında boşluk, ondalıkta virgül: `100 kΩ`, `0,2 mm`, `210 °C`, `%15`.

Slayt başlıklarında yalnız ilk kelime ve özel adlar büyük.

## Ürün gönderileri

**Stok ve sevkiyat gönderiye yazılmaz (10 Ekim 2026).** Satmaya
çalıştığımız ürünün altına "tükendi", "stok yok", "sevkiyat ekimde",
"ön siparişte" yazmak satışı baltalıyor — okur ürünü alamayacağını
düşünüp geçiyor. Üstelik bu bilgiler günlerle eskiyor; gönderi iki
hafta sonra yanlış bilgi veriyor.

Gönderide **olmayacaklar:** stok durumu, tükendi/tükenmedi, sevkiyat
tarihi, ön sipariş durumu, teslim süresi, "gelince haber verelim".

Yerine **konumlandırma** yazılır: ürün ne işe yarar, kime uyar, kime
uymaz, nelere dikkat edilir. Güncel durum ve fiyat için
sermenkreatif.com'a yönlendirilir — orası her an güncel, gönderi değil.

İstisna: bir ürünün **henüz piyasada olmadığını** söylemek haberin
kendisiyse (duyurulmuş ama çıkmamış makine) bu yazılabilir — ama
yalnız satmadığımız ürün için ve okuru satılan bir ürüne yönlendirmek
amacıyla. Kendi sattığımız üründe asla.

Bu kural 10 Ekim 2026'da yayındaki R1 gönderisinde "TÜRKİYE SATICISI:
var, üçü de tükendi" satırı görüldükten sonra yazıldı.

`PLAN.md`'de **Ürün:** ile başlayan konularda, yazmadan önce web'de ara ve doğrula. Model adları ve ürün gamları hızlı değişiyor.

- **Sermenkreatif'in sattığı ürünlerde fiyat yazma.** Konumlandırma yaz ("giriş seviyesi", "kapalı kabinli orta sınıf"), fiyat için sermenkreatif.com'a yönlendir.
- **Mağazada olmayan makinelerin tanıtımında fiyat haberin kendisidir;** yaz ama kaynağını ve kapsamını belirt: "2.499 $ vergisiz, kargo dahil", "Çin lansman fiyatı 3.399 RMB, global fiyat açıklanmadı". Türkiye'de stok yoksa bunu açıkça söyle.
- Ürünün durumunu ayır: **duyuruldu** (özellik yok), **fuarda gösterildi** (özellik açık, satış yok), **satışta**. Duyuru aşamasındakini karşılaştırmaya sokma; fuar aşamasındakini sok ama "şu an alınamıyor, tarih şu" diye yaz.
- Üretici beyanı olan rakamı öyle etiketle. Bağımsız test yoksa "henüz bağımsız ölçülmedi" de.
- Satıcı sayfası üreticiyle çelişiyorsa çelişkiyi gönderiye koy — takipçiye en çok yarayan kısım orası.

**Ürün tanıtımı kapağı fotoğrafla yapılıyor, çizimle değil.** `urun` kapak tipi (bkz. `SEMA.md`) tam kareyi gerçek fotoğrafla dolduruyor. Fotoğraf üreticinin basın kitinden ya da kendi çekimimizden gelecek; arama sonucundan indirilen görsel kullanılmaz. Dosya `gorsel/` klasörüne konur, şartları `gorsel/BENIOKU.md`'de. Fotoğraf yoksa üretici yer tutucu basıp uyarı veriyor — o kare yayınlanmaz, fotoğraf gelene kadar gönderi planlanmaz.
- Geçen markanın hesabını açıklamada etiketle: `@bambulab`, `@sunlu3d`, `@snapmaker`, `@creality3dofficial`, `@crealityfalcon`.

## Kapsam dışı

Bu hesap Sermen Kreatif'in hesabı, AR-GE biriminin değil.

- **BİLGE** kurumun projesi; bu hesapta anlatılmaz. Sesli asistan konusu **ATLAS** üzerinden işlenir.
- Plan dışında elle yayınlanmış konular `icerik.json`'da `durum: "yayinlandi"` taşır; kuyruk `yayinlandi` olanların konu listesiyle başladığı için tekrar üretilmez. Eski `DURUM.json`'daki `yayinlanmis_disarida` listesi `arac/icerik_kur.py` ile buraya aktarıldı.

## Topluluk gönderileri

`PLAN.md`'de **Topluluk:** ile başlayan konular SK 3D Topluluğu WhatsApp grubuna çağrı.

- Link açıklama metnine yazılmaz, Instagram'da tıklanmıyor. "Profildeki linkten katıl" denir.
- Grupta gerçekten olan şeyler yazılır: soru-cevap, arıza çözümü, STL paylaşımı, yazıcı ve filament tedariki, deneyim aktarımı. Doğrulanamayan sayı ("binlerce model") kullanılmaz.
- Aynı gönderi tekrar yayınlanmaz; her seferinde çağrının farklı açısı öne çıkarılır.

## Reklam yaratıcıları

`REKLAM.md` soğuk kitle reklamlarının brifini tutar. `reklam-` ile başlayan klasörler reklam yaratıcısıdır.

- Bunlar kuyruğa **eklenmez**; Meta Ads Manager'dan elle kullanılıyor.
- Organik gönderi üretirken bu klasörlere dokunma.

## Sınırlar

- Konu listesi bittiğinde yeni gönderi üretme. Çalışmayı bitir ve listenin tükendiğini bildir.
- Metricool'a gönderi ekleme. Yayını Buffer yapıyor; ikisi birden planlanırsa gönderi iki kez çıkar.
- `arac/hafta_kilitle.py`'yi kendiliğinden çalıştırma; kilit yalnız onay alındıktan sonra yazılıyor.
- Bir slotu asla iki kez doldurma; önce `YAYIN-LISTESI.md` ile `otomasyon/buffer-defter.json`'a bak. Gönderilmiş anahtar defterde durur.
- Görsel adresi 200 dönmüyorsa o gönderiyi kuyruğa ekleme, sonraki çalışmaya bırak.
- Yayınlanmış gönderiyi silme veya değiştirme.
- Spec'i olmayan eski bir gönderiye hikaye gerekirse `python3 hikaye_kapaktan.py <klasor> <kategori>` kullan; kapaktan üretiyor.
