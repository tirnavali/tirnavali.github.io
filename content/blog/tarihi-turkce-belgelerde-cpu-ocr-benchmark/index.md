---
title: "Tarihî Türkçe OCR: 1920 TBMM tutanaklarında kelimeler var, cümle nerede?"
date: 2027-01-02T00:50:00+03:00
description: "TBMM 1920 Zabıt Ceridesi’nde dokuz açık kaynak OCR ve belge aracını GPU’suz denedim. Marker 2.2.1, Tesseract 5, PaddleOCR 3, Indra ve OCRia-nano sonuçlarını inceleyin."
summary: "PaddleOCR aynı sayfalarda %67,62 ve %3,76 karakter hatası verdi; yeni nesil CPU aracı Marker 2.2.1 ise %2,89’a indi. Farkın kaynağını 1920 açılış tutanaklarında ölçtüm."
tags: ["document-ai", "ocr", "tarihi-turkce", "benchmark", "dijital-arsiv", "tesseract", "paddleocr", "marker", "indra-ocr", "ocria-nano"]
categories: ["Document AI"]
series: ["Tarihi Türkçe Belgelerde Document AI"]
series_order: 1
author: "tirnavali"
showTableOfContents: true
draft: false
---

Bir tarihî belgeyi tarayıp OCR’dan geçirdiniz. Aradığınız cümleyi sayfada gözünüzle görebiliyorsunuz. Peki arama motoru neden hâlâ o cümleyi bulamıyor?

[Meclisin açılış nutkunun yer aldığı sayfada](https://www5.tbmm.gov.tr/tutanaklar/TUTANAK/TBMM/d01/c001/tbmm01001001.pdf) “Şerif Beyin Meclisi açma nutku” ifadesini aradığınızı düşünün. PaddleOCR 3’e sayfanın tamamını verdiğimde başlığı şöyle okudu:

![TBMM 1920 001_p2 sayfasında sol sütundaki başlığın arasına sağ sütundaki satırın karışması](opening_hook_crop.png)

```text
1. - Reisi Sin Sinob Mebusu Şerif Beyin
seniyc olan Istanbul'umuz ile işgal altinda ve
Meclisi açma nutku
```

Ortadaki satır sağ sütuna ait. Başlığın bütün kelimeleri orada, ama artık yan yana değiller. Tam ifadeyi arayan bir araştırmacı bu yüzden eşleşme bulamayabilir.

{{< alert "lightbulb" >}}
**Başlamadan Önce — 60 Saniyede Temel Kavramlar**

- **CER (Karakter Hata Oranı):** OCR çıktısını doğru metne çevirmek için gereken harf düzeltmelerinin (ekleme, silme, değiştirme) toplam harf sayısına oranı. **%0 kusursuz**, düşük olması daha iyidir.
- **WER (Kelime Hata Oranı):** Aynı hesabın kelime bazlı hali. Bir kelimede tek harf bile yanlışsa tüm kelime hatalı sayılır; bu yüzden WER her zaman CER’den yüksektir.
- **Folded CER (Noktasız / Sadeleştirilmiş CER):** `ç/ğ/ı/İ/ö/ş/ü/â` gibi Türkçe harf ve şapka ayrımları ölçüm sırasında görmezden gelindiğinde kalan hata oranı. Standart CER ile arasındaki fark, sorunun ne kadarının sırf Türkçe harflerden kaynaklandığını gösterir.
- **Okuma Sırası Cezası (Layout Penalty):** Tam sayfa CER’inden sütunları ayrılmış CER’i çıkardığımızda kalan fark (**yüzde puanı — pp**). Sayfa düzeni yüzünden kaybedilen doğruluğu ölçer.
- **Bag-of-Words (BoW) Recall:** Kelimelerin sırasını tamamen boş verip sadece *"doğru kelimeler metnin herhangi bir yerinde geçiyor mu?"* diye bakan oran.
- **Makro vs Mikro Ortalama:** *Makro*, her sayfaya eşit ağırlık verir; *Mikro*, tüm sayfalardaki karakterleri tek havuzda toplar (uzun sayfalar daha ağır basar).
- **Oracle Layout (İdeal Yerleşim):** Sütun ve başlık sınırlarının insan gözüyle hatasız verildiği üst sınır koşulu (Mod B).
{{< /alert >}}

## Özet Bulgular (TL;DR)

TBMM 1920 Zabıt Ceridesi’nden altı sayfayı 2 vCPU ve 8 GB RAM ile GPU kullanmadan işledim. Klasik OCR motorlarına ek olarak yeni nesil hafif CPU araçlarını (**Marker 2.2.1**, **Indra OCR 1.3.1** ve **OCRia-nano-1.5**) da aynı 6 sayfada her iki modda ölçtüm. Surya OCR 0.16.7 için yalnızca iki tam sayfa tamamlanabildi.

- **Sütunlar önceden ayrıldığında (Mod B)** en düşük hata oranını Markdown işaretleri temizlendiğinde **Marker 2.2.1** verdi: **%2,89 CER**, **%12,86 WER**, **2,42 sn/sayfa** ve **843 MB RAM**. Ancak ham Markdown çıktısında fihrist tabloları yüzünden CER **%9,84**’e çıkıyor.
- **Ek temizlik gerektirmeyen en dengeli klasik motor** **Tesseract 5 `tur --psm 6`** oldu: **%3,33 CER**, 7,70 sn/sayfa ve yalnızca **139 MB pik RAM**. Kelime düzeyinde `--psm 4` %14,28 WER verdi.
- **Tam sayfada (Mod A)** en düşük CER **%18,42** ile **docTR**’a, ikinci en iyi sonuç **%21,55** ile **Marker 2.2.1**’e aitti. PaddleOCR 3’te tam sayfa ile sütun kırpılmış sayfa arasındaki fark **63,8 yüzde puanına** ulaştı.
- **Yeni nesil hafif CPU araçları çok hızlı:** **Indra OCR 1.3.1** 0,67–1,10 sn/sayfa (726 MB RAM), **OCRia-nano-1.5** 1,38–2,65 sn/sayfa (538 MB RAM) ile çalıştı. Önemli mimari not: **Marker 2.2.1 metin tanımayı zaten Indra 1.3.1 ile yapıyor**, farkını Surya 0.24.1 layout/tablo katmanıyla yaratıyor.
- **Türkçe harf ayrımlarını ölçümde kaldırınca** en düşük Folded CER’i **%2,48** ile Marker 2.2.1, hemen ardından **%2,66** ile PaddleOCR 3 verdi.

## Kurum içinde OCR için neden CPU’yu sınadım?

Bir arşivde hangi OCR hizmetini kullanabileceğinizi bazen belgenin içeriği belirler. KVKK kapsamındaki yükümlülükler veya kurumun gizlilik politikası nedeniyle sayfa görüntülerini dışarıdaki bir hizmete gönderemiyorsanız ilk soru şudur: Elimizdeki sunucuda ne kadar iyi metin üretebiliriz?

Bu CPU / On-Premise OCR denemesinde kurum içinde çalıştırılabilecek açık kaynak motorları karşılaştırdım. Ölçümleri ise kamuya açık belgelerle bir bulut test ortamında yaptım. Dolayısıyla sonuçlar bir kurumun KVKK uyumunu ya da kendi sunucusundaki performansını belgelemiyor.

[TBMM Dijital Arşiv Projesi: Teknik Mimari](/blog/tbmm-dijital-arsiv-teknik-mimari/) yazısında ele aldığım arşiv mimarisinin burada tek bir aşamasına odaklanıyorum: Arama dizinine hangi metni teslim ediyoruz? Bir Document AI sisteminde komşu sütundan gelen satır, arama sonucunda gösterilen alıntının anlamını da değiştirebilir. Bu deneyde arama motorunu değil, ona verilecek metni ölçtüm.

## Aynı belgeyi neden iki farklı şekilde okuttum?

TBMM 1. Dönem, 1. Cilt’teki [birinci](https://www5.tbmm.gov.tr/tutanaklar/TUTANAK/TBMM/d01/c001/tbmm01001001.pdf) ve [sekizinci](https://www5.tbmm.gov.tr/tutanaklar/TUTANAK/TBMM/d01/c001/tbmm01001008.pdf) tutanak dosyalarının ilk üçer sayfasını aldım. Örneklemde içindekiler, açılış nutku, encümen listeleri ve imza tablosu içeren bir müzakere metni var. PDF’lerin gömülü metin katmanını kullanmadan sayfaları 300 DPI çözünürlükte PNG’ye dönüştürdüm.

- **Mod A (Tam Sayfa):** Görüntüyü bütünüyle motora verdim. Metni motorun ürettiği sırada kaydettim.
- **Mod B (Sütun Kırpılmış):** Sayfayı yatay bölgelere, yani bantlara ayırdım. Her banttaki sütunları ayrı ayrı okutup metinleri önceden belirlediğim sırada birleştirdim.

{{< mermaid >}}
flowchart TD
    P["Aynı sayfa görüntüsü"] --> A["Mod A: Tam sayfa"]
    P --> B["Mod B: Bant ve sütun kırpıntıları"]
    A --> C["OCR motorunun verdiği sıra"]
    B --> D["Her bölgede ayrı OCR"]
    D --> E["Belirlenen sırada birleştirme"]
    C --> F["Aynı referans metinle karşılaştırma"]
    E --> F
{{< /mermaid >}}

### Sayfayı ortadan ikiye kesmek neden yetmiyor?

Açılış nutkunun bulunduğu `001_p2` sayfasında “İNTİHAPLAR” ara başlığı iki sütunun tamamını kaplıyor. Bütün sol sütunu baştan sona okursanız üstteki konuşma bitmeden alttaki bölüme geçmiş oluyorsunuz.

Bu sayfada önce üstteki sol ve sağ sütunları, ardından ara başlığı, sonra alttaki sol ve sağ sütunları okumak gerekiyor. Mod B’de motora sağladığım en önemli bilgi, **hangi satırdan sonra sağ sütuna geçileceğiydi**.

![TBMM 001_p2 sayfasında Mod A (Tam Sayfa) ve Mod B (7 Bölgeli Bant ve Sütun Kırpma) Karşılaştırması](mod_b_example.png)

{{< alert "circle-info" >}}
Mod A, harici bir sayfa düzeni çözümleyicisi olmadan kullanımın maliyetini gösteriyor. Mod B’de bant sınırlarını gözle denetledim. Bu ideal yerleşim bilgisi (oracle layout), otomatik bir sistemden beklenebilecek iyileşme için bir üst sınır; üretimde ölçülmüş bir kazanım değil.
{{< /alert >}}

## CPU’da hangi OCR motoru daha hızlı ve daha doğru?

Karakter hata oranı (CER), OCR çıktısını referans metne dönüştürmek için gereken ekleme, silme ve değiştirme sayısını referanstaki karakter sayısına böler. Kelime hata oranı (WER) aynı hesabı kelimelerle yapar. Bir kelimenin tek harfi yanlışsa CER hesabına bir karakter hatası, WER hesabına bir kelime hatası girer.

Aşağıdaki hata oranlarında her sayfaya eşit ağırlık verdim. Süre ve en yüksek bellek kullanımı Mod B’ye ait. Tesseract 5 tam sayfada her iki denemede de `tur --psm 3` kullandı; tabloda gösterdiğim ayarlar yalnızca kırpılmış bölgeler için geçerli.

| Motor ve Mod B ayarı | Mod A CER | Mod B CER | Mod B WER | sn/sayfa (B) | Pik RAM |
|---|---:|---:|---:|---:|---:|
| Marker 2.2.1 *(Markdown temizlenmiş)* | %21,55 | **%2,89** | **%12,86** | 2,42 | 843 MB |
| Tesseract 5 `tur --psm 6` | %23,61 | %3,33 | %15,12 | 7,70 | **139 MB** |
| PaddleOCR 3 `tr` | %67,73 | %3,89 | %17,62 | 29,24 | 6.105 MB |
| Tesseract 5 `tur --psm 4` | %23,61 | %4,55 | %14,28 | 7,90 | **139 MB** |
| docTR | **%18,42** | %7,97 | %40,23 | 14,56 | 1.671 MB |
| EasyOCR `tr` | %68,31 | %8,06 | %37,82 | 30,99 | 4.550 MB |
| OCRia-nano-1.5 *(LiteParse, temiz)* | %43,79 | %10,94 | %26,10 | 2,65 | 538 MB |
| RapidOCR | %70,51 | %11,44 | %47,02 | 5,23 | 1.627 MB |
| Indra OCR 1.3.1 *(temiz)* | %33,48 | %13,70 | %17,41 | **1,10** | 726 MB |

*(Not: Yeni nesil üç araç Markdown ürettiği için tabloda `#`, `**`, `|` gibi biçimlendirme işaretleri temizlenmiş skorlar gösterilmiştir. Ham çıktıda Mod B CER: Marker **%9,84**, OCRia-nano-1.5 **%11,49**, Indra **%14,01**.)*

Surya OCR 0.16.7 yalnızca iki sayfada, Mod A’da çalıştı. Bu iki sayfada ortalama CER %63,88, süre 307 sn/sayfa ve pik bellek kullanımı 6.244 MB oldu. Mod B ölçümü olmadığı için Surya’yı tabloya katmadım.

![Hız ve Saf OCR Doğruluğu Karşılaştırması](chart1_speed_vs_cer.png)

**Bu grafik bize ne söylüyor?**

- **Sol alt köşe** hem kısa işlem süresi hem düşük karakter hatası demek. Balon büyüdükçe motorun kullandığı pik bellek artıyor.
- **Yeni nesil hafif CPU araçları (yeşil)** 3 sn/sayfa ve 850 MB RAM sınırının altında kalıyor. **Marker 2.2.1** (`%2,89 · 2,42 sn · 843 MB`) ile **Tesseract `psm6`** (`%3,33 · 7,70 sn · 139 MB`) verimlilik sınırını belirliyor.
- **Indra 1.3.1** tek başına 1,10 sn/sayfa ile en hızlı motor ve düz metin sayfalarında `%1,2–2,0` CER veriyor; ancak fihrist/tablo sayfalarında (`001_p1`: %46,1) bozulduğu için ortalaması yükseliyor. **Marker 2.2.1**, tam olarak Indra’nın üzerine Surya 0.24.1 tablo/yerleşim katmanını ekleyerek bu sorunu çözüyor.
- **PaddleOCR 3** ve **EasyOCR** CPU’da 29–31 sn/sayfa ve 4,5–6,1 GB RAM maliyetiyle belirgin biçimde ağır kalıyor.

### Hangi ayar önde? Sayfaları nasıl saydığınıza bağlı

{{< alert "circle-info" >}}
**Tesseract `--psm` (Page Segmentation Mode) ne işe yarar?** Tesseract’a görüntünün yerleşimini nasıl yorumlayacağını söyler:
- **`--psm 3` (Tam otomatik — varsayılan):** Sayfayı kendi başına sütunlara ve bloklara bölmeye çalışır; bu yüzden **Mod A (Tam Sayfa)** testinde kullanıldı.
- **`--psm 4` (Değişken boyutlu tek sütun):** Tek sütun içinde farklı punto ve satır aralıkları (başlık + gövde gibi) bekler; kırpılmış sütunlarda kelime bütünlüğünde öne çıktı.
- **`--psm 6` (Tek düze metin bloğu):** Tüm kırpıntıyı tek bir düzgün metin bloğu olarak okur; satır içi karakter hatasını en aza indirdi.
{{< /alert >}}

Kısa bir içindekiler sayfası ile uzun bir konuşmaya eşit ağırlık verirsem (makro) ya da tüm karakterleri birlikte sayarsam (mikro) ilk dörtlü şöyle sıralanıyor:

| Mod B (İlk 4) | Sayfa başına ortalama CER (makro) | Tüm karakterler üzerinden CER (mikro) |
|---|---:|---:|
| Marker 2.2.1 *(Markdown temizlenmiş)* | **%2,89** | **%1,90** |
| Tesseract 5 `--psm 6` | %3,33 | %2,70 |
| PaddleOCR 3 `tr` | %3,76 | %2,61 |
| Tesseract 5 `--psm 4` | %4,51 | %2,41 |

Her sayfanın kendi başına kullanılabilir olmasını önemsiyorsam ilk sütuna bakarım. Koleksiyonun tamamında kaç karakteri düzeltmem gerekeceğini kestirmek istiyorsam ikinci sütun daha anlamlı. Bu küçük örneklemde tek bir ayarı her iş için en iyi ilan etmememin nedeni bu.

## Okuma Sırası Cezası (Layout Penalty) neyi ölçüyor?

Tam sayfanın CER değerinden kırpılmış bölgelerin CER değerini çıkarıyorum. PaddleOCR 3 için hesap şöyle: %67,62 − %3,76 = **63,86 yüzde puanı**. Grafikte bu farkı bir ondalığa yuvarlayarak +63,9 puan şeklinde okuyabilirsiniz.

![Tam Sayfa vs Sütun Kırpılmış Okuma Sırası Cezası](chart2_layout_penalty.png)

**Bu grafik bize ne söylüyor?**

- **PaddleOCR 3, EasyOCR ve RapidOCR** için tam sayfa cezası sırasıyla +63,9, +60,3 ve +59,1 yüzde puanı. Bu üç motorda ilk inceleyeceğim yer sütunların birleşme sırası olurdu.
- **Yeni nesil araçlarda da yerleşim cezası sürüyor:** **OCRia-nano-1.5** (+32,8 pp), **Indra 1.3.1** (+19,7 pp) ve **Marker 2.2.1** (+18,6 pp) iki sütunlu tarihî dizgide tam sayfa cezasından kurtulamıyor.
- **docTR** +10,6 puanla en küçük farkı verdi; ancak kırpılmış metinde kelime hata oranı %40,04. **Tesseract 5** (+19,0 / +20,2 pp) ise özellikle sağa yaslı sayfa numaralarının bulunduğu Münderecat sayfalarında bozuldu.

### Kelimeler gerçekten kayboldu mu?

Başta gördüğümüz başlığı düşünün. Kelimelerin sırasını önemsemeden, yalnızca referanstaki kelimelerin ne kadarını çıktıda bulabildiğimize bakarsak ne olur?

PaddleOCR 3’te bu ölçü (Bag-of-Words recall) tam sayfada **%80,06**, sütunlar ayrıldığında **%84,55**. Karakter hata oranı 63,86 puan değişirken sıradan bağımsız kelime geri çağırma oranı yalnızca 4,49 puan değişti. Demek ki tam sayfa çıktısında da kelimelerin önemli bir bölümü vardı.

{{< alert "lightbulb" >}}
Bir belgenin hangi sayfasında “Şerif Beyin” geçtiğini bulmakla o sayfadan konuşmanın başlığını doğru aktarmak farklı işler. İlkinde kelimelerin varlığı işe yarayabilir. İkincisinde araya hangi satırın girdiğini de bilmek gerekir.
{{< /alert >}}

## Türkçe harfleri görmezden gelirsek sıralama nasıl değişiyor?

Bir arama dizininde “ş” ile “s” harflerini eşdeğer kabul edebilirsiniz. Peki bir tutanağı yayımlarken “hükûmet” sözcüğündeki düzeltme işaretini de yok sayar mısınız?

Bu ayrımı ölçmek için hem referansı hem OCR çıktısını sadeleştirip karakter hata oranını yeniden hesapladım. **Folded CER**, `ı/i`, `ş/s`, `ğ/g` gibi ayrımlar kaldırıldığında kalan hatayı gösteriyor. Bu işlem OCR metnini düzeltmiyor; karşılaştırmanın hangi farkları hata sayacağını değiştiriyor.

![Türkçe Diakritik Hata Payı ve En Sık Karışan Karakterler](chart3_turkish_diacritics.png)

**Bu grafik bize ne söylüyor?**

- **docTR ve RapidOCR** için Türkçe harf ayrımlarının toplam karakter hatası içindeki payı sırasıyla %60,1 ve %50,9. Sık görülen dönüşümler arasında `ı → i`, `ş → s` ve `ğ → g` var.
- **Marker 2.2.1** %2,48 ile en düşük Folded CER’i verdi; onu %2,66 ile **PaddleOCR 3** izledi. Türkçe harf ayrımlarını koruduğumuzda hata oranları sırasıyla %2,89 ve %3,89’a çıkıyor.
- **Tesseract 5** `--psm 6` ile Türkçe harf payı %6,5. Bu motorda eski imladaki `î → i` ve `û → ü` dönüşümleri ayrıca dikkat çekiyor.

| Mod B | CER | Folded CER | Türkçe harflerin hatadaki payı |
|---|---:|---:|---:|
| Marker 2.2.1 *(temiz)* | **%2,89** | **%2,48** | %18,1 |
| Tesseract 5 `--psm 6` | %3,33 | %3,19 | %6,5 |
| PaddleOCR 3 `tr` | %3,89 | %2,66 | %39,6 |
| Tesseract 5 `--psm 4` | %4,55 | %4,41 | %7,0 |
| docTR | %7,97 | %3,33 | %60,1 |
| EasyOCR `tr` | %8,06 | %7,21 | %11,3 |
| OCRia-nano-1.5 *(temiz)* | %10,94 | %10,34 | %9,7 |
| RapidOCR | %11,44 | %6,53 | %50,9 |
| Indra OCR 1.3.1 *(temiz)* | %13,70 | %13,28 | %5,0 |

İlk iki sütunda sayfa ortalamalarını, son sütunda ise tüm karakterler üzerinden hesaplanan hata payını gösteriyorum. Bu yüzden ilk iki sütunu birbirinden çıkarıp ilkine bölerseniz son sütundaki oranı elde edemezsiniz.

Ben arşivde özgün yazımı koruyan metni saklar, arama için ayrıca sadeleştirilmiş bir alan açardım. Böylece araştırmacı “hükümet” yazarak da belgeyi arayabilir, alıntı yaparken sayfadaki “hükûmet” yazımını görebilir.

## Aynı sayfayı kendiniz karşılaştırın

Önce `001_p2` sayfasında PaddleOCR 3’ün tam sayfa çıktısını açın. “Meclisi açma nutku” satırının hemen üstünde ne yazdığına bakın. Ardından sütunları ayrılmış çıktıya geçip aynı satırı bulun.

{{< button href="/demos/tbmm-1920-ocr-karsilastirma.html" target="_blank" >}}İnteraktif TBMM 1920 OCR Karşılaştırma Aracını Aç{{< /button >}}

Sonra aynı karşılaştırmayı Tesseract ile bir Münderecat sayfasında yapın. Bu kez sorunuz şu olsun: İçindekilerdeki her başlığın karşısına doğru sayfa numarası gelmiş mi?

## Bilimsel dürüstlük ve sınırlılıklar

- **İnsan onaylı referans metin (Gold GT v1.0):** İlk aşamada yapay zekâ destekli hazırlanan taslak GT, 6 sayfanın tamamında (15.385 karakter) 300 DPI orijinal görsellerle satır satır karşılaştırılarak insan gözüyle doğrulandı (taslaktan 13 karakterlik / %0,08 düzeltme çıktı, sıralama değişmedi). Eski imla ve baskı özellikleri korundu; ikinci bir bağımsız okuyucuyla (inter-annotator) uyum ölçülmedi.
- **Örneklem:** Altı sayfa için güven aralığı hesaplamadım. Sonuçları tüm tarihî Türkçe belgelere, farklı baskılara veya Osmanlı harfli metinlere genellemiyorum.
- **Yerleşim ve ölçek:** Mod B’de insan denetimli bölge sınırlarının yanı sıra görüntü boyutları, Tesseract’ta ise sayfa bölümleme ayarı da değişti. Bu yüzden Okuma Sırası Cezası’nın tamamını yalnızca satırların yer değiştirmesine bağlayamam.
- **Dil desteği:** RapidOCR’ın denenen PP-OCRv4 mobile ONNX kurulumunda Türkçe tanıma modeli yoktu. docTR’ın kullanılan `crnn_vgg16_bn` tanıyıcısının sözlüğünde de `ı`, `ş` ve `ğ` bulunmuyordu. Sonuçlar bu kurulumlara ait.
- **Marker 2.2.1 ve Indra 1.3.1 bağımsız iki motor değil:** `marker-pdf 2.2.1` metin tanımayı doğrudan `indra-ocr 1.3.1` ile yapıyor; Surya 0.24.1 yalnızca layout, tablo ve okuma sırasında kullanılıyor. Örneğin `001_p2` tam sayfa çıktıları bayt düzeyinde aynı.
- **Markdown temizliği etkisi:** Üç yeni araca da birebir aynı Markdown temizleyici uygulandı (`#`, `**`, `|` ve tablo ayırıcıları kaldırıldı). Marker, fihrist sayfalarını `|` tablosuna çevirdiği için ham çıktıda Mod B CER **%9,84**, temizlik sonrasında **%2,89** oluyor. `>` işareti temizlenmediği için Indra’nın fihrist sayfalarındaki `>` artıkları CER’e yansıdı; ancak `>` temizlense dahi Indra’nın fihrist sayfalarındaki yapısal bozulma ana farkı koruyor.
- **Sürüm ve donanım notları:** `OCRia-nano-1` adıyla ayrı bir PyPI paketi bulunmadığından LlamaIndex’in `llamaindex/OCRia-nano` deposundan LiteParse 2.26.0 ile dağıttığı **OCRia-nano-1.5** (32M parametre) test edildi. Datalab’ın ~8,8B parametreli `chandra-ocr` modeli 7,7 GB RAM sınırına sığmadığı için kapsam dışı bırakıldı.
- **Surya OCR:** Süre nedeniyle yalnızca `001_p1` ve `001_p2` tamamlandı. Denediğim 0.16.7 sürümünün sonuçları, Marker 2.2.1 içinde layout motoru olarak çalışan 0.24.1 sürümünü temsil etmiyor.
- **Ölçüm koşulları ve belirsizlik:** Referansa ve çıktılara aynı metin normalizasyonunu uyguladım. Ön ısıtma yapmadım; ilk çağrı süreye dahil, model yükleme süresi ayrı. Yeni motorlarda ortak görülen `c → e` karışıklığı (44 kez) taslak GT kaynaklı olabileceğinden, 6 sayfalık örneklemde Marker (%2,89) ile Tesseract `psm6` (%3,33) arasındaki 0,44 puanlık fark kesin bir üstünlükten çok eğilim olarak okunmalıdır.

## Sık Sorulan Sorular (SSS)

### GPU olmadan tarihî Türkçe OCR için hangi motorla başlamalıyım?

Sütunları ayırabiliyor ve Markdown çıktılarını temizleyebiliyorsanız **Marker 2.2.1** (%2,89 CER, 2,42 sn/sayfa, 843 MB RAM) bu altı sayfada en güçlü sonuçları verdi. Sıfır ek temizlik ve en düşük bellek (139 MB RAM) arıyorsanız **Tesseract 5 `tur --psm 6`** (%3,33 CER, 7,70 sn/sayfa) hâlâ çok sağlam bir başlangıç noktası.

### Sütunları ayıramıyorsam tam sayfada hangi motor daha iyi?

Tam sayfada en düşük karakter hata oranını %18,45 ile docTR verdi. Kelime hata oranında ise Tesseract 5 `--psm 3` %36,76 ile docTR’ın %47,72’lik sonucunun önündeydi.

### Tesseract 5 için `--psm 4` mü, `--psm 6` mı seçmeliyim?

Kırpılmış bölgelerde sayfa başına ortalama karakter hatasını azaltmak için `--psm 6` (%3,33), kelime hatasını azaltmak için `--psm 4` (%14,17) öne çıktı. Tüm karakterleri birlikte saydığımda `--psm 4` mikro CER’de de daha iyi sonuç verdi: %2,41’e karşı %2,70.

### PaddleOCR 3 tam sayfada kelimelerin çoğunu okuyamadı mı?

Tam sayfada CER %67,62 olsa da sırayı dikkate almadan ölçülen kelime geri çağırma oranı %80,06 idi. Sütunlar ayrılınca bu oran %84,55’e yükseldi ve CER %3,76’ya düştü.

### docTR’da Türkçe harfler sonucu ne kadar etkiledi?

Kırpılmış bölgelerde docTR’ın ortalama CER’i %7,82, Türkçe harf ayrımları sadeleştirildiğinde %3,18 oldu. Tüm karakterler birlikte değerlendirildiğinde bu ayrımlar toplam hatanın %60,1’ini oluşturdu.

## İkinci bölüm: Sütunların nerede bittiğini kim bulacak?

Bu deneyde “İNTİHAPLAR” başlığını gördüm ve üstteki iki sütunun nerede bittiğini sisteme ben söyledim. Bir arşivin tamamını işlerken asıl ihtiyacım, bu kararı her sayfada kendisi verebilen bir sistem.

Peki PaddleOCR 3’ün önüne gerçek bir Layout & Okuma Sırası motoru (DocLayout-YOLO, PP-StructureV3, Docling Heron) koyduğumuzda bu **+63,9 yüzde puanlık cezanın** ne kadarını geri kazanabiliriz? İkinci bölümde aynı sayfalara bu kez sınırları önceden işaretlemeden döneceğim.

---

*Kurum içi (on-premise) Document AI, tarihî belge işleme veya kurumsal arşiv arama mimarileri üzerine çalışıyorsanız [LinkedIn üzerinden](https://www.linkedin.com/in/sercantirnavali/) bağlantı kurabilirsiniz.*