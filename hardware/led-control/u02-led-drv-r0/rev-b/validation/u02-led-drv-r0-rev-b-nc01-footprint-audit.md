# U02-LED-DRV-R0 Rev B — NC01 U1 Footprint Doğrulaması

**Tarih:** 2026-11-17  
**Kapsam:** Yalnız U1 `LT3474EFE#PBF` footprint düzeltmesi  
**KiCad:** 10.0.5  
**Sonuç:** PASS

## Kaynaklar

- Analog Devices, **FE Package — 16-Lead Plastic TSSOP, Exposed Pad, Variation BA**, LTC DWG 05-08-1663 Rev L: <https://mds.analog.com/api/public/content/05081663_L_FE16BA.pdf>
- Analog Devices, **LT3474 Step-Down 1A LED Driver datasheet**: <https://www.analog.com/media/en/technical-documentation/data-sheets/3474fd.pdf>

Üretici mekanik çizimi paket ve önerilen PCB land ölçülerinin kaynağıdır. Solder-mask ve paste değerleri üretici mekanik çiziminden alınmamıştır; aşağıda açıkça montaj/proses varsayımı olarak ayrılmıştır.

## Üretici ölçüsü karşılaştırması

| Özellik | ADI FE16 BA | NC01 footprint | Fark / değerlendirme |
|---|---:|---:|---|
| Gövde X | 4,30–4,50 mm | 4,40 mm F.Fab nominal | Uygun |
| Gövde Y | 4,90–5,10 mm | 5,00 mm F.Fab nominal | Uygun |
| Lead pitch | 0,65 mm | 0,65 mm | Tam eşleşme |
| Lead land boyutu | 1,05 ±0,10 × 0,45 ±0,05 mm | 1,05 × 0,45 mm | Nominal değerle eşleşme |
| Sol/sağ pad merkez X | ±2,775 mm | ±2,775 mm | Tam eşleşme |
| Land dış açıklığı | 6,60 ±0,10 mm | 6,60 mm | Nominal değerle eşleşme |
| Land iç açıklığı | 4,50 ±0,10 mm | 4,50 mm | Nominal değerle eşleşme |
| Exposed pad minimum metal | 2,74 × 2,74 mm | 2,74 × 2,74 mm, pad 17 | Tam eşleşme |
| Pad numaraları | 1–16 + exposed pad 17 | 1–17, benzersiz | Tam eşleşme |
| Pin-1 yönü | Üst görünüşte pin-1 köşesi | Negatif-Y üst kabulüyle sol üst; F.Fab pahı ve F.SilkS işareti | Uygun |
| Courtyard | Üretici çiziminde tanımlı değil | X ±3,55; Y ±2,80 mm | Maksimum gövde/land sınırından +0,25 mm proses payı |

Bağımsız metin ayrıştırması 17 benzersiz numaralı pad, 16 adet `1,05 × 0,45 mm` lead land, `0,65 mm` pitch, `6,60 mm` dış açıklık, `4,50 mm` iç açıklık ve `2,74 × 2,74 mm` pad 17 ölçmüştür.

## Solder mask ve paste kontrolü

| Özellik | Uygulama | Durum |
|---|---|---|
| Lead solder mask | Her lead pad için +0,05 mm yerel açılım | PROSES_VARSAYIMI; 0,10 mm nominal mask web bırakır |
| Lead paste | Bakır land ile 1:1 | PROSES_VARSAYIMI |
| Pad 17 solder mask | +0,05 mm yerel açılım | PROSES_VARSAYIMI |
| Pad 17 paste | Dört adet numarasız `1,10 × 1,10 mm` F.Paste penceresi; merkezler `(±0,65, ±0,65)` | PROSES_VARSAYIMI |
| Pad 17 paste alanı | 4,84 mm² / 7,5076 mm² = **%64,47** | Kontrol edildi |
| Paste pencereleri arası web | 0,20 mm | Kontrol edildi |
| Paste pencere–EP kenar payı | 0,17 mm | Kontrol edildi |
| Termal via | Footprint'e eklenmedi | PCB stack-up ve montaj prosesi olmadan belirlenmeyecek |
| 3B model | Eklenmedi | Eski 3,00 × 3,00 mm EP modeli yanlış geometri taşımamak için kullanılmadı |

## Sembol–footprint pin eşlemesi

| Pad | LT3474 sembol işlevi | Rev B neti | Sonuç |
|---:|---|---|---|
| 1 | DNC | unconnected | PASS |
| 2 | OUT | `/OUT` | PASS |
| 3 | LED | `/LED_A` | PASS |
| 4 | VIN | `/VIN_PROTECTED` | PASS |
| 5 | SW | `/SW` | PASS |
| 6 | BOOST | `/BOOST` | PASS |
| 7 | BIAS | `/BIAS_SEL` | PASS |
| 8 | GND | `/GND` | PASS |
| 9 | RT | `/RT` | PASS |
| 10 | SHDN | `/SHDN_CTRL` | PASS |
| 11 | REF | `/REF` | PASS |
| 12 | VC | `/VC` | PASS |
| 13 | VADJ | `/VADJ` | PASS |
| 14 | PWM | unconnected | PASS |
| 15 | GND | `/GND` | PASS |
| 16 | DNC | unconnected | PASS |
| 17 | EP / GND | `/GND` | PASS |

Rev B kaynak şeması ve NC01 adayı için KiCad XML netlistleri karşılaştırılmıştır: her ikisinde 22 bileşen ve 17 net vardır; net adı veya düğüm üyeliği farkı yoktur. İzin verilen tek bileşen metadata farkı U1 footprint alanıdır:

- Önce: `Package_SO:TSSOP-16-1EP_4.4x5mm_P0.65mm_EP3x3mm`
- Sonra: `u02-led-drv-r0-nc01:LT3474_FE16_BA`

NC01 şeması, bu tek örnek ataması eski değerle normalize edildiğinde kaynak Rev B şemasıyla byte-düzeyi metin olarak eşdeğerdir. Gömülü sembolün varsayılan footprint özelliği değiştirilmemiş ve mevcut sembol kütüphanesiyle uyumu korunmuştur.

## KiCad doğrulama çıktısı

| Kontrol | Komut özeti | Sonuç | Kanıt |
|---|---|---|---|
| KiCad sürümü | `kicad-cli --version` | PASS — 10.0.5 | CLI stdout |
| Footprint parse / çizim | `kicad-cli fp export svg --footprint LT3474_FE16_BA ... <library.pretty>` | PASS — exit 0; 45.981 bayt SVG | Geçici doğrulama dizini |
| Footprint yeniden yazım | `kicad-cli fp upgrade --force --output <temp> <library.pretty>` | PASS — exit 0; 1 footprint | Geçici doğrulama dizini |
| Kaynak netlist | `kicad-cli sch export netlist --format kicadxml ...` | PASS — exit 0; 43.409 bayt | Geçici doğrulama dizini |
| NC01 netlist | `kicad-cli sch export netlist --format kicadxml ...` | PASS — exit 0; 43.606 bayt | Geçici doğrulama dizini |
| Netlist eşdeğerliği | 22 bileşen / 17 net / 0 net farkı | PASS | Bu rapordaki pin ve net tablosu |
| ERC kapısı | `kicad-cli sch erc --severity-error --severity-warning --exit-code-violations ...` | PASS — exit 0; 0 hata, 0 uyarı | `u02-led-drv-r0-rev-b-nc01-erc.rpt` |
| Doğrudan `.kicad_mod` SVG çağrısı | `kicad-cli fp export svg ... <file.kicad_mod>` | FAIL — exit 3; bu KiCad yapısı girdiyi kütüphane olarak ele aldı | Kütüphane dizini ve `--footprint` ile tekrarlanan kontrol PASS |
| PCB/DRC/Gerber | Çalıştırılmadı; yetkili kapsam dışında | NOT_RUN | — |

KiCad CLI, kısıtlı çalışma ortamında `HKCU\Software\kicad-cli` anahtarına erişemediğini bildirmiştir. Komutların exit kodları ve beklenen çıktıları üretmesi nedeniyle bu ortam uyarısı parse/ERC sonucunu geçersiz kılmamıştır.

ERC raporundaki dört **Ignored checks** mevcut Rev B proje ayarlarından miras alınmıştır: tekil global label, dört bağlantı noktasının birleşmesi, SPICE modeli ve footprint filter eşleşmesi. NC01 kapısında 0 hata / 0 uyarı vardır; bu kayıtlar fiziksel PCB doğrulaması değildir.

## Değişmez kaynakların korunması

NC01 öncesi kaydedilen SHA-256 değerleri:

| Korunan kaynak | SHA-256 |
|---|---|
| `u02-led-drv-r0-rev-b.kicad_sch` | `A149F6BFFFB1A0336523F3504C36695A8D6C2EBB930FF7CC8329232B41F40160` |
| `u02-led-drv-r0-rev-b.kicad_pro` | `653400198E994B82475560136065A0883BE2F615FD0CF49C40A16DE801BD19B8` |
| `validation/u02-led-drv-r0-rev-b-erc.rpt` | `A9158C79008D0517453F4B6519F859D7A27F5BCA87CA49ACFDFCB2D1F70BC787` |
| `sym-lib-table` | `8B3C2D2FBA77E37E3261789E486F40F4C3C5D5EFC12AA72D478E0B9E519BC7EB` |
| `libraries/u02-led-drv-r0.kicad_sym` | `23B8E11FA736C55FBBB94C47A957D1E410CAF8469EEE12EB2F6551731161FF9F` |
| Rev B BOM | `BB218A70F397280110F106C7557416DBF9CCB141EC3DA85A45BFD4A4611431FB` |

İşlem sonu yeniden hesaplama bu altı değerin değişmediğini doğrulamıştır. Yeni NC01 aday şeması ve proje dosyası ayrı adlarla oluşturulmuştur.

## NC01 kabul kararı

**PASS.** Footprint KiCad 10.0.5 tarafından okunmuş ve çizilmiştir; 1–17 pad numaraları, FE16 BA land geometrisi, exposed pad ve LT3474 sembol/net eşlemesi doğrulanmıştır. Üretici çiziminde bulunmayan mask/paste tercihleri açıklanmış proses varsayımlarıdır. Tarihsel Rev B kaynakları korunmuştur. PCB/DRC/Gerber ve fiziksel lehim prosesi doğrulaması bu NC01 kapsamının dışındadır.
