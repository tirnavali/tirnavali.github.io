---
title: "Tarihî Türkçe belgelerde OCR: Aynı kutular, iki farklı okuma sırası"
date: 2027-01-02T02:00:00+03:00
description: "1920 TBMM tutanaklarında altı OCR hattını CPU üzerinde karşılaştırdım. Aynı DocLayout-YOLO kutularında XY-Cut, karakter hata oranını %45,35’ten %5,23’e indirdi."
summary: "Aynı kelimeleri tanıyıp bambaşka bir metin üretmek mümkün. 1920 TBMM tutanaklarında okuma sırasının OCR sonucunu nasıl değiştirdiğini iki sayfa üzerinden inceliyorum."
tags: ["document-ai", "layout-analysis", "reading-order", "doclayout-yolo", "pp-structure", "docling", "xy-cut", "dijital-arsiv"]
categories: ["Document AI"]
series: ["Tarihi Türkçe Belgelerde Document AI"]
series_order: 2
author: "tirnavali"
showTableOfContents: true
draft: false
---

[1. Bölüm: Tarihî Türkçe OCR Benchmarkı](/blog/tarihi-turkce-belgelerde-cpu-ocr-benchmark/) yazısında sütunları elle ayırdığımızda (Mod B) karakter hata oranı Tesseract’ta **%23,49 → %3,33**, PaddleOCR’da **%67,62 → %3,76** olmuştu. Peki bir arşivdeki milyonlarca sayfanın sütunlarını kim ayıracak?

Bir tutanağın sol sütununda konuşmacının cümlesi henüz bitmemişken sağ sütuna geçtiğinizi düşünün. Bütün kelimeleri doğru okusanız bile konuşmacının söylemediği bir cümle kurabilirsiniz. O hâlde iyi bir kutu dedektörü yeterli mi? Yoksa aynı kutuları yukarıdan aşağıya, XY-Cut ile ya da motorun verdiği sırada okumak sonucu tersine çevirebilir mi?

{{< alert "lightbulb" >}}
**60 Saniyede Temel Kavramlar**

- **Layout Detection (Yerleşim Tespiti):** Sayfada metin, başlık ve liste gibi bölgelerin etrafına kutu çizer. “Nerede?” sorusunu yanıtlar.
- **Reading Order (Okuma Sırası):** Kutulardan çıkan metnin hangi sırayla birleştirileceğini belirler. “Sırada ne var?” sorusunu yanıtlar.
- **Naive (y, x) / XY-Cut / Yerleşik sıra:** İlki önce yukarıdan aşağıya, eşitlikte soldan sağa sıralar. XY-Cut boşluklardan sayfayı tekrar tekrar böler; yerleşik sırada motorun kendi blok dizisini kullanırız.
- **Layout Penalty Recovery (%):** Elle kırpmanın sağladığı hata azalmasının ne kadarını otomatik hat geri kazandı? Negatifse sonuç tam sayfadan kötüdür.
- **Sütun İhlali (Cross-Column Trespass):** Bir gövde kutusunun sütun arasındaki boşluğu aşıp komşu sütundan da metin almasıdır. İki sütuna yayılan gerçek bir başlık farklıdır.
- **Kendall’s τ (Tau):** Blok çiftlerinin referansla aynı sırada olup olmadığını ölçer. τ = 1, karşılaştırılan bloklarda ters çift olmadığı anlamına gelir; kutunun içini denetlemez.
- **BoW Recall:** Kelimeleri bir torbaya atıp sıralarını unutun. Tekrarları da sayarak referanstaki kelimelerin ne kadarını bulduğunuzu ölçersiniz.
{{< /alert >}}

## Özet bulgular (TL;DR)

> 1920 TBMM tutanaklarından altı sayfada aynı DocLayout-YOLO kutularını Naive yerine XY-Cut ile sıraladığımda karakter hata oranı (CER) %45,35’ten %5,23’e indi. Kelime geri çağırımı ise yalnızca %89,3’ten %89,4’e değişti.

- **En düşük hata:** DocLayout-YOLO + XY-Cut, elle kırpma kazancının ilk ölçekte %90,6’sını, yeniden ölçümde %90,4’ünü karşıladı.
- **En hızlı öğrenilmiş dedektör:** PP-DocLayoutV2 ONNX, sayfa başına 0,85 saniyede yerleşimi çıkardı. Hiç sütun ihlali kaydetmediği hâlde en düşük CER’i vermedi.
- **XY-Cut her kutuda işe yaramadı:** PP-StructureV3 ve Docling Heron kendi sıralarıyla daha iyi sonuç verdi. Nedenini bir ara başlığın çevresindeki birkaç piksel açıklıyor.

## Aynı OCR motoruyla neyi karşılaştırdım?

TBMM Zabıt Ceridesi’nin [Birinci İçtima](https://www5.tbmm.gov.tr/tutanaklar/TUTANAK/TBMM/d01/c001/tbmm01001001.pdf) ve [Sekizinci İçtima](https://www5.tbmm.gov.tr/tutanaklar/TUTANAK/TBMM/d01/c001/tbmm01001008.pdf) tutanaklarından ilk üçer sayfayı aldım. PyMuPDF ile 300 DPI gri tonlamalı PNG ürettim. Docling dâhil tüm motorlara görüntü verdim; PDF’in gömülü metin katmanını kullanmadım.

Beş farklı aracın altı ana yapılandırmasını karşılaştırdım. Her kutuyu 4 px payla kırptım, **Tesseract 5** ile `tesseract -l tur --psm 6` kullanarak okudum ve metinleri seçilen sırada satır sonuyla birleştirdim. Bazı araçlar kutu veya sıra üretirken ayrıca kendi OCR’ını çalıştırdı; puanladığım metin yine Tesseract’tan geldi.

{{< mermaid >}}
flowchart TD
  A["300 DPI PNG"] --> B["Yerleşim tespiti ve filtreleme"]
  B --> C["Kutu başına Tesseract 5"]
  B --> D{"Okuma sırası"}
  D --> E["Naive (y, x)"]
  D --> F["XY-Cut"]
  D --> G["Yerleşik sıra"]
  E --> H["Metinleri birleştir"]
  F --> H
  G --> H
  C --> H
  H --> I["Normalizasyon ve referansla karşılaştırma"]
{{< /mermaid >}}

**Bu grafik bize ne söylüyor?** Kutudan hangi kelimelerin çıktığıyla o kutunun sayfada ne zaman okunacağı ayrı kararlardır. Aynı kutuları yeniden sıralayarak ikinci kararın etkisini görebiliyoruz.

### Neden iki Recovery ölçeği var?

Mod A’da Tesseract tam sayfayı harici yerleşim analizi olmadan okur (`--psm 3`). Mod B’de sütun sınırlarını elle veririz (`--psm 6`). Bu “oracle” yalnızca doğru bölgeleri hazır alır; kusursuz bir transkripsiyon vaat etmez.

| Referans | CER | WER | BoW Recall |
|---|---:|---:|---:|
| İlk çalışma · A | %23,49 | %36,76 | %88,4 |
| İlk çalışma · B | %3,33 | %15,08 | %91,8 |
| Yeniden ölçüm · A | %13,76 | %26,09 | %89,0 |
| Yeniden ölçüm · B | %4,33 | %18,45 | %90,1 |

`Recovery (%) = (CER_A − CER_X) / (CER_A − CER_B) × 100`

X, ölçtüğüm hat. İlk çalışmanın `evaluate.py` betiği elimde yoktu. Aynı ayarlarla yaptığım tekrarda özellikle iki kapak sayfasında sonuçlar değişti. `tessdata` sürümü (bu kez `tessdata/main`), görüntü oluşturma veya normalizasyon farkları olası nedenler; hangisinin etkili olduğunu ayıramadım.

**R1** serinin ilk yazısıyla bağlantıyı koruyor. **R2** ise aynı koşullarda tam sayfa OCR yerine bu hattı seçer miydim sorusunu yanıtlıyor. Hesaplarda yuvarlanmış tablo hücreleri yerine CSV’deki Recovery değerlerini kullandım.

## Altı hattın OCR sonuçları

CER karakter, WER kelime düzeyindeki hata oranıdır. İkisinde de düşük değer daha iyidir. Her sayfaya eşit ağırlık verdim; uzun bir konuşma kısa bir fihristten daha fazla ağırlık almadı.

| Hat | CER ↓ | WER ↓ | R1 | R2 | BoW ↑ |
|---|---:|---:|---:|---:|---:|
| **DocLayout-YOLO + XY-Cut** | **%5,23** | **%15,69** | %90,6 | %90,4 | %89,4 |
| PP-StructureV3 · yerleşik | %9,32 | %20,27 | %70,3 | %47,1 | %89,1 |
| PP-DocLayoutV2 ONNX + XY-Cut | %12,37 | %21,22 | %55,2 | %14,8 | %88,5 |
| Docling Heron · yerleşik | %14,54 | %24,06 | %44,4 | −%8,3 | %85,4 |
| DocLayout-YOLO + Naive (y, x) | %45,35 | %56,27 | −%108,4 | −%335,2 | %89,3 |
| LiteParse · blok sırası | %50,14 | %72,06 | −%132,2 | −%385,8 | %78,9 |

![Otomatik hatların elle sütun kırpma kazancını geri kazanma oranları](chart1_layout_recovery.png)

**Bu grafik bize ne söylüyor?** Docling’in %14,54 CER’i ilk çalışmanın tam sayfa sonucundan iyi, yeniden ölçülen tam sayfa sonucundan kötü. Dolayısıyla %44,4 ile −%8,3 aynı çıktıyı anlatıyor. Değişen şey referans.

### Sadece sıralamayı değiştirince ne oldu?

Naive yöntem kutuları `(round(y1), x1)` ile dizer. Sağ sütundaki bir kutu, soldaki bir sonraki kutudan biraz yukarıda başlıyorsa sol sütun bitmeden sağa geçer. Satır başları düzgün görünse bile konuşma bölünür.

Katı XY-Cut, kutu izdüşümlerinde en az 8 px boşluk arar. Önce Y ekseninde yatay bantları, ardından gerekirse X ekseninde sütunları ayırır. Her parçaya aynı işlemi uygular. Kesim bulamadığı grupta Naive sıraya döner.

| Aynı kutular | Alternatif sıra: CER | XY-Cut: CER |
|---|---:|---:|
| DocLayout-YOLO | Naive %45,35 | %5,23 |
| PP-DocLayoutV2 | Naive %54,97 | %12,37 |
| PP-StructureV3 | Yerleşik %9,32 | %15,67 |
| Docling Heron | Yerleşik %14,54 | %17,45 |
| LiteParse | Blok sırası %50,14 | %64,63 |

XY-Cut iki Naive sıralamayı da geçti. Buna karşılık diğer üç araçta mevcut sırayı değiştirmek hatayı artırdı. Bu farkın nerede oluştuğunu görmek için iki sayfayı yan yana inceleyelim.

{{< button href="/demos/tbmm-1920-layout-karsilastirma.html" target="_blank" >}}İnteraktif Layout & Okuma Sırası Karşılaştırma Aracını Aç{{< /button >}}

## İki sayfa, iki farklı hata

### `001_p1`: Fihristte hata kutunun içinde

“Münderecat” bölümünde bir maddeyi takip edin. Solda konu adı, ardından noktalı bir çizgi, en sağda sayfa numarası var. Sayfanın öteki sütununda da aynı düzen tekrarlanıyor. Bir numaranın hangi maddeye ait olduğunu anlamak için önce satırı bir arada tutmak gerekiyor.

![001_p1 fihristinde sütun arasını aşan kutular](overlay_001_p1.png)

**Bu grafik bize ne söylüyor?** PP-StructureV3 tek bir `text`, Docling tek bir `document_index` kutusuyla iki sütunu birleştirdi. YOLO’da ihlal daha dardı: Sağ kutu, sol sütunun sayfa numaralarını da içine aldı. Tesseract bu kırpımı tek blok sanınca artık kutuların yerini değiştirmek satırları ayıramadı.

PP-DocLayoutV2 bu fihristi ihlalsiz ayırabilen tek araçtı. Buna rağmen sayfada CER %21,8 oldu: XY-Cut maddeyi, noktaları ve numarayı ayrı parçalara böldü. Bir sonraki denemede burada satır parçalarını yeniden birleştirir, iki sütunu birden kapsayan kutularda ise içeride ikinci kez sütun arardım.

| Sayfa | Yeniden ölçülen Mod B · CER | YOLO + XY-Cut · CER |
|---|---:|---:|
| `001_p1` | %11,58 | %22,37 |
| `001_p2` | %1,71 | %1,60 |
| `001_p3` | %1,20 | %0,88 |
| `008_p1` | %4,95 | %3,48 |
| `008_p2` | %4,10 | %1,97 |
| `008_p3` | %2,45 | %1,09 |

Diğer beş sayfada YOLO + XY-Cut yaklaşık %0,9–3,5 CER ile yeniden ölçülen Mod B’yi her seferinde geçti. İkinci kapak `008_p1` de bunlardan biri. Yine de `001_p1` üzerindeki fark, altı sayfalık ortalamada üstünlüğü Mod B’ye verdi. Zor sayfayı ortalamadan çıkarmadım.

### `001_p2`: İNTİHAPLAR başlığında hata kutular arasında

Bu kez sol sütunu sayfanın sonuna kadar okumak da yanlış. Önce başlığın üstündeki sol ve sağ sütunlar bitmeli, sonra **İNTİHAPLAR** okunmalı, altında yeniden soldan başlanmalı. YOLO, PP-StructureV3 ve Docling başlığı ayrı bir kutu olarak doğru buldu.

![001_p2 sayfasında iki sütunu kesen İNTİHAPLAR ara başlığı](overlay_001_p2.png)

**Bu grafik bize ne söylüyor?** PP ve Docling’in komşu kutuları birkaç piksel örtüşünce katı XY-Cut’ın aradığı boşluk kayboldu. Algoritma Naive sıraya döndü. YOLO’nun daha sıkı kutuları ise başlığın iki yanındaki metin bantlarını ayırmaya izin verdi.

Bu sayfada YOLO’nun CER’i Naive ile %43,61, XY-Cut ile %1,60 oldu. PP-StructureV3’te yerleşik sıradan XY-Cut’a geçince hata %2,27’den %19,66’ya, Docling’de %1,74’ten %19,21’e çıktı. Örtüşmeye toleranslı bir XY-Cut denenmeye değer; bu deneyde ölçmedim.

## Metin mi kayboldu, sıra mı bozuldu?

| Hat | Sütun ihlali | Ortalama τ | Ters çift |
|---|---:|---:|---:|
| YOLO + XY-Cut | 1/103 | 1,000 | 0 |
| YOLO + Naive | 1/103 | 0,827 | 75 |
| PP-StructureV3 | 1/89 | 0,967 | 1 |
| PP-DocLayoutV2 + XY-Cut | 0 | 0,946 | 37 |
| Docling Heron | 1/93 | 0,965 | 2 |
| LiteParse | 13 | 0,881 | 98 |

![Kutu kalitesi, sütun ihlalleri ve blok sırasının karşılaştırması](chart2_bbox_quality.png)

**Bu grafik bize ne söylüyor?** YOLO’nun kutuları değişmediği için ihlal sayısı da değişmedi. Buna karşılık Naive sırada 75 blok çifti ters düştü. XY-Cut ile τ = 1,000 olması, fihristte kutunun içine karışan numaraları görünmez kılıyor.

Docling’de τ = 0,965 iken BoW %85,4 ile öğrenilmiş dedektörler arasında en düşüktü. `001_p3` ve `008_p2` üzerinde bazı satırlar kutu dışında kaldı ya da filtreye takılacak kadar küçük parçalara ayrıldı. Böyle bir durumda önce eksik satırları ararım. BoW tek başına kaybın nedenini söylemez; yanlış tanınan kelime de eşleşmez.

## CPU maliyeti: Sayfa başına süreye ne dâhil?

GPU kullanmadım. Ortam 2 vCPU ve yaklaşık 8 GB RAM ile sınırlıydı (ek deney kaydı 7,7 GB, ana rapor 7 GB). Ana deneyde her motoru ayrı Python 3.11 ortamında çalıştırdım ve süreç belleğini (RSS) 50 ms aralıklarla örnekledim.

| Araç | Yerleşim süresi (sn/sayfa) | Pik RSS (MB) |
|---|---:|---:|
| PP-DocLayoutV2 ONNX | 0,85 | 497 |
| Docling Heron | 1,27 | 1.227 |
| LiteParse (kendi OCR’ı dâhil) | 1,63 | 241 |
| DocLayout-YOLO (iki sıra da) | 1,65 | 796 |
| PP-StructureV3 | 3,62 | 6.922 |

![CPU üzerinde yerleşim süresi ile karakter hata oranı](chart3_layout_speed_vs_cer.png)

**Bu grafik bize ne söylüyor?** Süre önceliğinde PP-DocLayoutV2, düşük CER önceliğinde YOLO + XY-Cut öne çıkıyor. YOLO’nun iki yapılandırmasında yerleşim maliyeti aynı; yalnızca yanlış sıra seçmek bu maliyetin karşılığını ortadan kaldırabiliyor.

PP-StructureV3’ün 3,62 saniyesi yalnızca `PP-DocLayout_plus-L` ölçümü. Yerleşik sıra için PP-OCRv5 de çalıştığından aracın uçtan uca süresi **55,97 sn/sayfa**. Bellek ölçümü de bu modelleri içeriyor. Docling’de 1,27 saniye yalnızca `layout` aşaması; aracın tamamı 13,77 saniye. Ortak Tesseract kırpım adımının süresi ayrıca raporlanmadığı için bu tabloyu toplam arşiv işleme süresine çevirmem.

### LiteParse ve Surya neden farklı değerlendirilmeli?

**LlamaIndex LiteParse 2.26.0** kendi Tesseract çıktısındaki kelimelerden kurallarla blok oluşturuyor. Ayrı bir okuma sırası vermediği için blok listesini kullandım. 13 sütun ihlaline ek olarak 58 iç içe veya kopya kutu çifti kaydedildi. Öğrenilmiş yerleşim modeli kapalı bulut hizmeti LlamaParse tarafında. Kurum dışına veri göndermeyen bu deneyde LlamaParse’ı ölçmedim.

**Datalab Surya 0.24.1** ayrı, hafif bir yerleşim dedektörü sunmuyor. Bu kurulumda bir görsel dil modeli (VLM) `llama.cpp` üzerinden JSON üretti. `001_p1` yaklaşık 170 saniye sürdü; JSON dizisi kapanmadı ve ayrıştırıcı 0 kutu döndürdü. Aynı arka ucu kullanan Marker 2.2.1’i ayrıca çalıştırmadım. Bu CPU kurulumunda yöntem pratik değildi. Sonuç bir CER puanı değil; GPU ve vLLM ile sayfa bazında yeniden deneme ekleyerek tekrarlamak gerekiyor.

## Yöntem notları ve sınırlılıklar

### Model ve sürümler

- **DocLayout-YOLO:** `doclayout_yolo_docstructbench_imgsz1024.pt`, `imgsz=1024`, `conf=0.2`.
- **PP-StructureV3:** PaddleOCR 3.x, `paddlepaddle==3.0.0`, `PP-DocLayout_plus-L`, `PP-OCRv5_server_det` ve `latin_PP-OCRv5_mobile_rec`. Sıra `parsing_res_list` üzerinden geldi. Tablo, formül, mühür ve grafik modülleri kapalıydı. `lang='tr'` çıktısını ayrıca doğrulamadım.
- **PP-DocLayoutV2:** ONNX, `rapid-layout 1.2.1`. Model yükleme süresi 5,9 saniyeydi.
- **Docling:** `docling 2.159.2`, `docling-ibm-models 4.0.6`, `docling-project/docling-layout-heron@main` (Heron-101 değil). `iterate_items()` sırası, Türkçe Tesseract CLI, `force_full_page_ocr=True`; tablo yapısı kapalıydı.

### Ölçümde hangi kararlar sonucu etkiledi?

- **Referans metin:** İki oturumdan altı sayfa var. Taslak doğruluk metni (`gt_draft`) fihristte olası sıralardan birini kabul ediyor. İstatistiksel anlamlılık testi yapmadım.
- **Metin ölçümü:** Unicode NFC normalizasyonu uyguladım, satır sonunda tireyle bölünmüş kelimeleri birleştirdim ve fazla boşlukları kaldırdım. CER ve WER’i Levenshtein mesafesiyle hesapladım. BoW için ortak kelimeleri tekrarlarıyla sayıp referanstaki toplam kelime sayısına böldüm.
- **Ana deneyde filtreleme:** Sayfa numarası, sayı, görsel, formül, mühür ve grafik sınıflarını, 15 × 10 px eşiğinin altındaki kutuları ve %90’dan fazlası büyük bir kutuda kalanları eledim. Metin, başlık, liste, açıklama ve üst bilgileri tuttum. Referansta `DEVRE : I` gibi satırlar bulunduğundan YOLO’nun `abandon` sınıfını da korudum. Çıkardığımda sonuç kötüleşti; bu kararı aynı örneklerde değerlendirdiğim için bağımsız sayfalarda doğrulamak gerekir.
- **Kopyalar:** Ana deneyde filtre sonrası aynı sayfada IoU > 0,5 olan çift kalmadı. Ek deneyde resim, şekil ve çizgiler çıkarıldı; iç içelik eşiği %80’di.
- **Sütun ihlali:** Ana deneyde gövde kutusunun oluğu iki yönde de sayfa genişliğinin %5’inden fazla aşması ve tam genişlikli bölgeyle %50’den az örtüşmesi gerekiyordu. Ek deneyde referans sütunla dikey örtüşme %30’dan, iki yandaki taşma 50 px’ten fazla olmalıydı.
- **Kendall τ:** Ana deneyde en az 8 karakterli blokların ilk 80 karakterini `partial_ratio_alignment` ile referansta aradım (skor ≥ 60). Ek deneyde elle tanımlanan bölge → y → x sırasını kullandım. Bu nedenle τ ve ihlal sayılarını iki deney arasında kesin bir sıralama için kullanmıyorum.

## Sık sorulan sorular (SSS)

### Çift sütunlu tutanaklar için ilk hangi hattı denerdim?

DocLayout-YOLO + XY-Cut ile başlardım. Önce kendi koleksiyonumdan gövde, kapak ve fihrist örneklerini ayırır, her türün hatasını ayrı raporlardım.

### Sadece kelime araması yapıyorsam sıra önemli mi?

Tek kelimelik bir sorgu karışmış bir metinde de eşleşebilir. Ancak arşivde bir konuşmadan alıntı yapacak ya da RAG sistemine bağlam verecekseniz o kelimenin önüne ve arkasına hangi cümlelerin geldiğini de kontrol etmeniz gerekir.

### Otomatik kırpma nasıl elle kırpmayı geçebilir?

Elle çizilen sınırlar sütunları belirler. Daha küçük bir paragraf kutusu, Tesseract’ın tek blok varsayımına bütün bir sütundan daha iyi uyabilir. Bu olası açıklamayı ayrı bir deneyle sınamadım.

### Negatif Recovery, OCR’ın hiç kelime okuyamadığını mı gösterir?

Hayır. Seçilen tam sayfa referansından daha fazla karakter hatası oluştuğunu gösterir. Kelimeler doğru tanınsa bile yanlış yerde olabilir.

### Fihristleri otomatik iş akışına nasıl katardım?

Önce bir maddeyle karşısındaki sayfa numarasının aynı satırda kalıp kalmadığını denetlerdim. Bağ kopuyorsa bölgeyi tablo yapısı çözümlemesine veya insan kontrolüne yönlendirirdim.

## Arşivden bir soru

Kendi koleksiyonunuzda okuma sırasını en sık ne bozuyor: sütun aralarına taşan kutular mı, sayfayı bölen ara başlıklar mı? Benzer bir sayfada denediğiniz yöntemi [LinkedIn üzerinden benimle paylaşabilirsiniz](https://www.linkedin.com/in/sercantirnavali/).
