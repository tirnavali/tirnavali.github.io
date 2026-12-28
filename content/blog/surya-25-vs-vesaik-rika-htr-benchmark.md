---
title: "Zero-Shot VLM mi, Alan-Özel HTR mi? Osmanlıca Rik’a Belgelerinde Surya 2.5 vs Vesaik Rika HTR v0.2.0-alpha"
date: 2026-12-28
lastmod: 2026-12-28
description: "Osmanlı Türkçesi uzmanlarınca doğrulanan 11 sayfa (445 satır) Oracle GT üzerinde zero-shot Surya 2.5 Q8_0 ile Vesaik Rika HTR v0.2.0-alpha karşılaştırması."
summary: "Eğitim sızıntısı olmayan 11 doğrulama sayfasında (445 satır, 4.866 kelime) zero-shot Surya 2.5 Q8_0 (CPU) ile Kraken tabanlı deneysel Vesaik Rika HTR v0.2.0-alpha modelini kıyasladık: %59.63 vs %15.63 (%13.86 + KenLM) CER."
keywords: ["Osmanlıca OCR", "Osmanlıca HTR", "Rik'a el yazması tanıma", "Surya 2.5 benchmark", "Kraken HTR", "KenLM", "Vesaik Rika HTR", "Belge Yapay Zekası", "tarihi arşiv dijitalleştirme", "zero-shot VLM OCR"]
tags: ["osmanlica", "htr", "ocr", "surya", "kraken", "kenlm", "benchmark", "vlm", "belge-yapay-zekasi"]
categories: ["Yapay Zeka", "Arşiv Yönetimi"]
images: ["/images/surya-benchmark/benchmark_overview.png"]
showTableOfContents: true
author: "tirnavali"
---

{{< katex >}}

**Doğrudan yanıt:** Hayır — ince ayar (fine-tuning) yapılmamış **Surya 2.5 Q8_0** (CPU, `llama-server`), Osmanlıca Rik’a el yazması belgelerinde Kraken tabanlı CTC mimarisi kullanan deneysel **Vesaik Rika HTR v0.2.0-alpha** modelinin yerini alamaz. Osmanlı Türkçesi bilen doktor unvanlı uzmanlar tarafından doğrulanmış ve eğitim sızıntısı olmayan **11 doğrulama sayfası (445 satır · 4.866 kelime)** üzerinde Surya 2.5, normalize karakter hata oranında (**CER**) **%59.63** üretirken `Vesaik Rika HTR v0.2.0-alpha` greedy modda **%15.63**, `+ KenLM` dil modeliyle **%13.86** CER elde etti (**4.3× daha düşük hata**) ve CPU’da **3.3× daha hızlı** çalıştı (`794 ms/satır` vs `2.617 ms/satır`).

{{< alert "circle-info" >}}
**Öne Çıkan Bulgular (TL;DR):**

- **Doğruluk (445 satır, Oracle GT):** `Vesaik Rika HTR v0.2.0-alpha + KenLM` **%13.86 CER / %48.76 WER**, `greedy` **%15.63 CER / %54.79 WER**, zero-shot `Surya 2.5 Q8_0` **%59.63 CER / %112.68 WER**.
- **CPU Hızı (`Intel i7-10700`):** `Vesaik Rika HTR` **794.1 ms/satır** (`+17.4 ms` KenLM), `Surya 2.5 Q8_0` **2.617.4 ms/satır** (**3.3× yavaş**).
- **Halüsinasyon ve dil kayması:** Surya **8 adet `<img>` görsel/logo halüsinasyonu**, **1 tekrar döngüsü** (`8.67 sn`), **1 LaTeX fizik denklemi** ve **91/445 satırda (%20.4) Urduca glif kayması** üretti.
- **Uç değer duyarlılığı:** 9 uç değer çıkarıldığında dahi **436 satırda** Surya **%55.97 CER** düzeyinde kaldı; `%20` CER altına inebildiği **yalnızca 2 satır**, el yazısı değil **matbu (basılı) başlık satırlarıdır**.
{{< /alert >}}

| Parametre | Değer |
|---|---|
| **Test Türü** | Satır düzeyi Oracle Ground Truth (segmentasyon hatasız) |
| **Veri Kümesi** | 11 doğrulama sayfası · 445 satır · 30.160 normalize karakter · 4.866 kelime |
| **GT Doğrulaması** | Osmanlı Türkçesi bilen doktor unvanlı uzmanlar (PAGE-XML) |
| **Eğitim Sızıntısı** | Yok (`seed = 42`, `90` eğitim / `16` doğrulama; 11 Arapça GT doğrulama sayfasının tamamı) |
| **Ölçülen Sistemler** | `Vesaik Rika HTR v0.2.0-alpha` (`greedy` & `+ KenLM`, *henüz production-ready değil*) vs `Surya 2.5 Q8_0` |
| **Donanım** | `Intel Core i7-10700` (CPU-only, `31.8 GB RAM`, Windows 11) |

## 1. Amaç ve Motivasyon

Açık ağırlıklı küçük görsel-dil modelleri (VLM’ler), modern matbu belgelerde, çok dilli sayfalarda ve karmaşık düzenlerde giderek daha rekabetçi hale geliyor. Bu deneyin amacı şu pratik soruya kanıta dayalı yanıt vermektir:

> **~689M parametreli, CPU’da yerel olarak çalışabilen güncel bir VLM (Surya 2.5 GGUF), herhangi bir ince ayar (fine-tuning) yapmadan Osmanlıca Rik’a el yazması satırlarında Kraken tabanlı mimari kullanan deneysel modelimize (Vesaik Rika HTR v0.2.0-alpha) yaklaşabilir veya onu geçebilir mi?**

Satır tespiti (*line segmentation*) hatalarını tamamen dışarıda bırakmak için **Oracle Ground Truth** değerlendirmesi seçildi. Yani her üç yapılandırma da uzmanlar tarafından doğrulanmış gerçek satır geometrilerinden kesilen **birebir aynı satır kırpımlarıyla** ölçüldü.

---

## 2. Yöntem

### 2.1. Ground Truth Veri Seti, Uzman Doğrulaması ve Eğitim Sızıntısı Kontrolü

- Kaynak veri kümesi, tarihî Osmanlı arşiv belgelerinden oluşan etiketlenmiş **PAGE-XML** koleksiyonudur (`Coords`, `Baseline`, `TextEquiv/Unicode`, `custom`/`TextRegion/@type`).
- **Ground Truth transkripsiyonları, Osmanlı Türkçesi bilen doktor unvanlı uzmanlar tarafından doğrulanmıştır.**
- **Eğitim sızıntısı (data leakage) yoktur:** Toplam **106 sayfalık** koleksiyon sabit tohumla (`seed = 42`, `val_ratio = 0.15`) **90 eğitim / 16 doğrulama** sayfası olarak ayrılmıştır. Doğrulama kümesindeki 16 sayfadan **Arapça (Osmanlıca) GT içeren tüm 11 sayfa (445 satır)** bu teste dahil edilmiştir; hiçbir sayfa `Vesaik Rika HTR v0.2.0-alpha` modelinin eğitim kümesinde yer almamaktadır. *(Kalan 5 doğrulama sayfası Arap harfli transkripsiyon içermediği için filtrelenmiştir.)*

### 2.2. Koleksiyon ve Sayfa Dağılımı (11 Sayfa / 445 Satır)

| Kısa Ad | Koleksiyon | Sayfa | Satır | GT Karakter (Norm) | GT Kelime | Sınıf Dağılımı |
|---|---|---:|---:|---:|---:|---|
| **`easy`** | `629322ef` | 1 | 39 | 2.790 | 436 | `MainText: 39` |
| **`medium`** | `c879196a` | 6 | 273 | 16.343 | 2.679 | `MainText: 240`, `Marginalia: 21`, `Date: 12` |
| **`hard_A`** | `703dc984` | 2 | 64 | 4.220 | 688 | `MainText: 64` |
| **`hard_B`** | `ec48abc7` | 2 | 69 | 6.807 | 1.063 | `MainText: 69` |
| **Toplam** | **4 koleksiyon** | **11** | **445** | **30.160** | **4.866** | `MainText: 412`, `Marginalia: 21`, `Date: 12` |

**Dışlama ve filtreleme kuralları:**

1. **`Signature`, `Number` ve `Stamp`** etiketleri değerlendirme dışı bırakıldı.
2. Yalnızca **Arap alfabesi karakteri (`U+0600–U+06FF`) içeren** transkripsiyon satırları dahil edildi.
3. Minimum geometri şartı: poligonda en az 3 nokta veya baseline’da en az 2 nokta.
4. Satırlar bölge önceliği ve Osmanlıca sağdan-sola (RTL) yukarıdan-aşağı okuma sırasına göre dizildi.

### 2.3. Ortak Satır Kırpma ve Ön-İşleme Hattı

Hem `Vesaik Rika HTR v0.2.0-alpha` hem de `Surya 2.5` modeline **piksel düzeyinde aynı** satır kırpımları verildi. Sayfa görüntüsü gri tonlamaya (`grayscale`) çevrildikten sonra her satır için şu adımlar uygulandı:

1. **Komşu Poligon Tespiti:** Hedef satırın sınırlayıcı kutusunun (`bbox`) yatayda `±40 px`, dikeyde `±80 px` yakınındaki diğer satır poligonları komşu maskesi olarak toplandı.
2. **Eğim Kestirimi ve Düzeltme (Deskew):**
   - `Baseline` noktalarına `cv2.fitLine` ile doğru oturtularak eğim açısı hesaplandı.
   - `|açı| ≥ 2.0°` ise görüntü (bilinear) ve maskeler (nearest-neighbor) `cv2.warpAffine` ile döndürüldü; kenar dolgusu kırpımın 90. yüzdelik arka plan tonuna eşitlendi.
   - **Güvenlik kontrolü:** Döndürme yalnızca poligonun en/boy oranını yatay yönde iyileştiriyorsa korundu.
3. **Poligon Maskeleme ve Nokta/Keşide Kurtarma (`pad = 24 px`):**
   - Satır poligonu eliptik çekirdekle `4 px` genişletildi (`dilate_px = 4`), komşu poligon pikselleri dışlandı.
   - Yerel Gauss arka plan çıkarma (`sigma = max(9, 0.45 × satır_yüksekliği)`) ile kâğıt lekesi/gölgeden etkilenmeden, poligonun hemen dışına taşan ayrık nokta, hareke ve kef keşideleri `reach = clip(0.28 × satır_yüksekliği, 6, 14)` piksel mesafede ve `distanceTransform` Voronoi sahipliği kontrolü altında kurtarıldı.
   - Poligon dışı alanlar kâğıt tonuna eşitlenerek maskelendi.
4. **Küçük Satır Büyütme (Lanczos Upscaling):** Satır yüksekliği `44 px` altındaysa `56 px` hedef yüksekliğe (maksimum genişlik `2400 px`) `LANCZOS` ile büyütüldü.
5. **Model Girdisi Formatı:** `Vesaik Rika HTR` gri tonlamalı `PIL.Image` kırpımını, `Surya 2.5` aynı kırpımın `RGB` dönüşümünü `PNG` (`compress_level=1`, base64 data URL) olarak aldı.

### 2.4. Modeller, Çalıştırma Parametreleri ve Donanım

**Test Donanımı ve Yazılım Ortamı:**

- **İşlemci:** `Intel(R) Core(TM) i7-10700 CPU @ 2.90GHz` (8 fiziksel / 16 mantıksal çekirdek)
- **Bellek:** `31.8 GB RAM`
- **İşletim Sistemi:** `Windows 11 Enterprise` (`10.0.22621`)
- **GPU:** Kullanılmadı (tüm ölçümler CPU üzerinde, `-ngl 0`).
- **Çekirdek Kütüphaneler:** `torch 2.10.0+cpu`, `kraken 7.1`, `opencv`, `Pillow`
- **Surya Çalıştırıcısı:** `llama.cpp` `llama-server` (`1.2.0-dev`, build `13749`, commit `92f5e5c9b`, Clang `22.1.8`, Windows x86_64 CPU)

**Model Doğrulama Bilgileri (SHA256):**

| Bileşen | Dosya / Model | Boyut | SHA256 |
|---|---|---:|---|
| **Vesaik Rika HTR v0.2.0-alpha** | `best_0.8253.safetensors` (Kraken tabanlı) | — | `d56fab5457a914c08aa23e9847c714360eca96725f344a980835d3e56b902e21` |
| **Surya 2.5 Dil/VLM** | `surya-2.5-Q8_0.gguf` (`datalab-to/surya-ocr-2.5-gguf`) | `628.680.096` byte | `5ab34c76845f66d2882ec5c89735894b700e0a7decd08898ab962b2afb9aca57` |
| **Surya 2.5 Görsel Projektör** | `surya-2.5-mmproj.gguf` (`datalab-to/surya-ocr-2.5-gguf`) | `207.345.920` byte | `f245dbf784cf73683a273a37fefae0d0d7983b083a5d2fecf9309476f861f659` |

**Çalıştırma Ayarları:**

- **Vesaik Rika HTR v0.2.0-alpha (greedy):** `fixed_width = 2560`, `padding = 16`, `kaf_only = true`, `preserves_zwnj = true`, `batch_size = 8`. Eğitim genişliğini aşan tekil satırlar üretim hattındaki standart geri dönüş gereği boş döndürülür (445 satır içinde **yalnızca 1 satır**: `hard_B / page_020__baseline_8ih2vi4`, `2396×88 px`, en/boy `27.2:1`).
- **Vesaik Rika HTR v0.2.0-alpha + KenLM:** Aynı 11 sayfa / 445 satır / 4.866 kelime üzerinde Linux/Docker ortamında `beam_width = 16`, `alpha = 0.1`, `beta = 0.5` ile ölçülmüştür. Aynı Docker koşumunda greedy çıktısı `15.32%` CER_norm / `54.26%` WER_norm idi (Windows CPU koşumundaki `15.63%` / `54.79%` ile `0.31` puanlık küçük platform/kayan nokta farkı içinde tamamen uyumludur).
- **Surya 2.5 `llama-server` komut bayrakları:**

```text
-m surya-2.5-Q8_0.gguf --mmproj surya-2.5-mmproj.gguf -ngl 0
--host 127.0.0.1 --port 8089 --parallel 1 --ctx-size 4096
--threads 12 --alias datalab-to/surya-ocr-2.5 --jinja --special
```

- **Resmî Surya 2.5 Prompt Sözleşmesi (`/v1/chat/completions`):**
  - İçerik sırası: önce `image_url` (`data:image/png;base64,...`), ardından `"OCR this block image to HTML."`.
  - Deterministik üretim: `temperature = 0.0`, `max_tokens = 256`.
  - HTML temizliği: Sondaki `<|im_end!>`, `<|im_end|>`, `<|endoftext|>` işaretleri silindi; `<br>` ve HTML etiketleri boşluğa çevrilip `html.unescape` uygulandı.

### 2.5. Metin Normalizasyonu ve Değerlendirme Metrikleri

Mikro-ortalamalı Levenshtein uzaklığı:

$$\text{CER} = \frac{\sum_i d_{\text{char}}(\hat{y}_i, y_i)}{\sum_i |y_i|} \times 100, \qquad \text{WER} = \frac{\sum_i d_{\text{word}}(\hat{y}_i, y_i)}{\sum_i |y_i|_{\text{word}}} \times 100$$

**Kanonik Osmanlıca Unicode Normalizasyonu (`kaf_only = true`):**

1. Unicode `NFKC` normalizasyonu; görünmez kontrol karakterlerinin (`U+200B`, `U+200D`, `U+200E`, `U+200F`, `U+FEFF`) temizlenmesi; kelime içi `ZWNJ` (`U+200C`) korunur.
2. Kanonik harf/rakam eşlemesi (`CANON_MAP`): `ي/ى/ۍ → ی`, `ك → ک`, `ں → ن`, `ە/ة → ه`, `ۆ → و`, `ـ` silinir, `۰–۹ → ٠–٩`, `۔ → .`, `, → ،`, tipografik tırnaklar → `"`, `هٔ/ه\u200cٔ → ۀ`.
3. `KAF_ONLY_MAP` (`kaf_only = true`): `گ/ڭ/ݣ/ګ → ک`.
4. Kısa harekeler (`U+064C–U+0653`, `U+0655`, `U+065B`, `U+0670`) temizlenir; tenvin fetha (`ً`) ve izafet hemzesi (`ٔ`) korunur.
5. **Normalize eval (`cer_norm` / `wer_norm`):** Ek olarak noktalama işaretleri (`« » " ' ( ) [ ] { } . , ; : ! ? ؟ ، ؛ - _ / \`) boşluğa dönüştürülüp çoklu boşluklar tekleştirilir.

### 2.6. Gecikme Ölçüm Protokolü

- **Vesaik Rika HTR v0.2.0-alpha (greedy):** 445 satır `batch_size = 8` olarak CPU üzerinde ağırlıklı ortalama **`794.1 ms/satır`**.
- **+ KenLM ek maliyeti:** satır başına **`+17.4 ms`** (`~811.5 ms/satır` toplam).
- **Surya 2.5 Q8_0:** HTTP `POST` (`--parallel 1`, `temperature = 0.0`) toplam çıkarım **`1.164.7 sn` (`19.4 dk`)** → ortalama **`2.617.4 ms/satır`** (`min: 312.2 ms`, `medyan: 2.466.4 ms`, `p90: 4.652.8 ms`, `maks: 8.670.8 ms`).

---

## 3. Nicel Sonuçlar (11 Sayfa / 445 Satır)

![Vesaik Rika HTR v0.2.0-alpha greedy, +KenLM ve Surya 2.5 Q8_0 11 sayfa karşılaştırma grafiği](/images/surya-benchmark/benchmark_overview.png)

### 3.1. Genel 3’lü Karşılaştırma

| Model | Satır | CER (Ham) | WER (Ham) | CER (Norm) | WER (Norm) | Hız (ms/satır, CPU) | Döngü / `<img>` / Hata |
|---|---:|---:|---:|---:|---:|---:|---:|
| **Vesaik Rika HTR v0.2.0-alpha (greedy)** | 445 | %15.94 | %55.77 | %15.63 | %54.79 | **794.1 ms** | 0 / 0 / 1 *(genişlik)* |
| **Vesaik Rika HTR v0.2.0-alpha + KenLM** | 445 | **%14.15** | **%49.73** | **%13.86** | **%48.76** | ~811.5 ms *(+17.4 ms LM)* | — |
| **Surya 2.5 Q8_0 (zero-shot)** | 445 | %60.11 | %113.77 | %59.63 | %112.68 | 2.617.4 ms | **1** / **8** / 0 |
| *Surya 2.5 (9 uç değer hariç)* | *436* | *%56.43* | *%109.94* | *%55.97* | *%108.59* | — | — |
| *Vesaik greedy (aynı 436 satır)* | *436* | *%15.93* | *%55.83* | *%15.62* | *%54.84* | — | — |

### 3.2. Koleksiyon Bazlı Kırılım

| Koleksiyon | Sayfa / Satır | Vesaik greedy CER / WER (Norm) | Vesaik + KenLM CER / WER (Norm) | Surya 2.5 CER / WER (Norm) | Surya ms/satır | Surya `<img>` / Döngü |
|---|---:|---:|---:|---:|---:|---:|
| **`easy` (`629322ef`)** | 1 / 39 | %4.84 / %23.68 | **%3.76 / %18.16** | %54.46 / %107.36 | 1.922 ms | 0 / 0 |
| **`medium` (`c879196a`)** | 6 / 273 | %11.11 / %44.66 | **%9.24 / %37.67** | %61.85 / %114.80 | 2.472 ms | **8** / 0 |
| **`hard_A` (`703dc984`)** | 2 / 64 | %24.24 / %75.36 | **%23.10 / %72.45** | %50.16 / %105.98 | 1.861 ms | 0 / 0 |
| **`hard_B` (`ec48abc7`)** | 2 / 69 | %25.63 / %79.87 | **%23.47 / %74.04** | %62.08 / %113.83 | 4.286 ms | 0 / **1** |

### 3.3. Sayfa Bazlı Tüm Sonuçlar (11 Sayfa)

| Koleksiyon | Sayfa | Satır | Vesaik greedy CER / WER (Norm) | Surya 2.5 CER / WER (Norm) | Surya Ort. ms | `<img>` / Döngü |
|---|---|---:|---:|---:|---:|---:|
| `easy` | `page_002` | 39 | **%4.84** / **%23.68** | %54.46 / %107.36 | 1.922 ms | 0 / 0 |
| `hard_A` | `page_004` | 31 | **%24.97** / **%76.60** | %50.83 / %106.12 | 2.141 ms | 0 / 0 |
| `hard_A` | `page_006` | 33 | **%23.36** / **%73.87** | %49.34 / %105.81 | 1.597 ms | 0 / 0 |
| `medium` | `page_003` | 53 | **%7.35** / **%33.08** | %75.63 / %134.87 | 1.849 ms | **4** / 0 |
| `medium` | `page_022` | 40 | **%15.69** / **%57.37** | %67.46 / %123.51 | 3.344 ms | **2** / 0 |
| `medium` | `page_025` | 45 | **%14.94** / **%54.14** | %53.22 / %107.18 | 2.760 ms | 0 / 0 |
| `medium` | `page_029` | 46 | **%14.61** / **%57.06** | %56.46 / %104.50 | 2.538 ms | 0 / 0 |
| `medium` | `page_033` | 50 | **%5.45** / **%28.06** | %63.97 / %110.97 | 2.095 ms | **1** / 0 |
| `medium` | `page_036` | 39 | **%5.54** / **%27.08** | %56.01 / %110.72 | 2.500 ms | **1** / 0 |
| `hard_B` | `page_010` | 38 | **%24.47** / **%79.38** | %61.97 / %115.38 | 4.701 ms | 0 / **1** |
| `hard_B` | `page_020` | 31 | **%27.22** / **%80.53** | %62.23 / %111.73 | 3.777 ms | 0 / 0 |

### 3.4. Osmanlıca Özel Harfler (445 Satır, Ham Çıktı Sayımları)

| Harf | Ground Truth | Vesaik Rika HTR v0.2.0-alpha | Surya 2.5 Q8_0 | Not |
|---|---:|---:|---:|---|
| **`پ` (pe)** | 58 | **47** | 23 | Surya %60 oranında kaçırdı |
| **`چ` (çim)** | 85 | **93** | 27 | Surya %68 oranında kaçırdı |
| **`ژ` (je)** | 16 | **13** | 0 | Surya 16 `ژ` harfinin **hiçbirini** üretemedi |
| **`گ` (gef)** | 0 | 0 | **45 (hatalı üretim)** | `kaf_only=true` nedeniyle GT/Vesaik `ک` kullanır; Surya 45 sahte `گ` üretti |
| **`ڭ` (sağır kef)** | 0 | 0 | 0 | Bu 11 doğrulama sayfasında GT’de yok (`kaf_only=true`) |

---

## 4. Öne Çıkan Görsel Bulgular (445 Satırdan Çarpıcı Örnekler)

### 4.1. `Library of Congress` Mührü Halüsinasyonu (`medium / page_022`)

![Sıra Numarası derkenar kırpımı (Library of Congress halüsinasyonu)](/images/surya-benchmark/crop_extra_library_of_congress.png)

| Kaynak | Metin | CER (Norm) | Süre |
|---|---|---:|---:|
| **Ground Truth** | ⁧صرا نومروسی⁩ | — | — |
| **Vesaik Rika HTR v0.2.0-alpha** | ⁧ره نومروسی⁩ | **%18.2** | — |
| **Surya 2.5 Q8_0** | `LIBRARY OF CONGRESS A circular black ink stamp featuring the text 'LIBRARY OF CONGRESS' along the inner border.` | %972.7 | 1.670 ms |

### 4.2. Osmanlıca Tarihin LaTeX Fizik Denklemine Dönüşmesi (`medium / page_003`)

![16 Mart 1339 tarih satırı kırpımı (LaTeX denklem halüsinasyonu)](/images/surya-benchmark/crop_extra_math_date.png)

| Kaynak | Metin | CER (Norm) | Süre |
|---|---|---:|---:|
| **Ground Truth** | ⁧فی ١٦ مارت ١٣٣٩⁩ | — | — |
| **Vesaik Rika HTR v0.2.0-alpha** | ⁧فی ١٦ مارت ١٣٣٩⁩ | **%0.0** | — |
| **Surya 2.5 Q8_0** | `\frac{1}{2} \times a v \times 1` *(ham: `<math>...</math>`)* | %153.3 | 890 ms |

### 4.3. Surya 2.5’in Tüm 445 Satırdaki En İyi Satırı — Matbu Başlık (`hard_B / page_020`)

![Matbu Osmanlıca defter başlığı satır kırpımı](/images/surya-benchmark/crop_extra_best_surya_header.png)

| Kaynak | Metin | CER (Norm) | Süre |
|---|---|---:|---:|
| **Ground Truth** | ⁧اسکی‌شهر، بیله‌جک، کوتاهیه منطقه‌سی استقلال محکمه‌سی قرار دفتری⁩ | — | — |
| **Vesaik Rika HTR v0.2.0-alpha** | ⁧اسکی‌شهر، بیله‌جک، کوتاهیه منطقه‌سی استقلال محکمه‌سی قرار دفترید⁩ | **%1.6** | — |
| **Surya 2.5 Q8_0** | ⁧اسکیشمر، پیله جک ، گو تاهیه، منطقه سی استقلال محکمه سی قرار دفتر یدر⁩ | %16.4 | 2.914 ms |

{{< alert "lightbulb" >}}
**Bilimsel dürüstlük notu:** Surya 2.5’in tüm 445 satırda `%20` CER altına inebildiği **tek iki satır** (`%16.4` ve `%18.0`), bu el yazısı defterlerin **matbu (basılı) başlık satırıdır**. Ayrıca görselde gerçekten **⁧قرار دفتریدر⁩** yazmaktadır; GT’deki son **`در`** eki eksik kaldığı için her iki model de aynı küçük cezayı almıştır. Surya buna rağmen `اسکیشمر`, `پیله جک`, `گو تاهیه` hatalarıyla `%16.4` düzeyinde kalmıştır.
{{< /alert >}}

### 4.4. Token Tekrar Döngüsü (`hard_B / page_010`)

![Uzun el yazısı satırı (Surya token tekrar döngüsü)](/images/surya-benchmark/crop_extra_loop.png)

| Kaynak | Metin | CER (Norm) | Süre |
|---|---|---:|---:|
| **Ground Truth** | ⁧آلتنده تشکلی ایچون هر صورتله آکلاشلمش اولدیغنه و بوکا دائر بر پروژه احضار ایتدیکنه و بونک کندیسنک⁩ | — | — |
| **Vesaik Rika HTR v0.2.0-alpha** | ⁧جامعه‌سی آلتنده تشکلی ایکون هر صورتله آکلایمن اولوینه و بوکا دائ بر بروره اچضار ایتدیکنه ویوینک کندیسنک⁩ | **%22.7** | — |
| **Surya 2.5 Q8_0** | `جمہہ آن نتیجہ کیونکہ ...` *(aynı ifadeyi 3+ kez tekrar ederek `max_tokens=256` sınırına çarptı)* | %208.2 | **8.671 ms** |

### 4.5. Diğer `<img>` Görsel Halüsinasyonlarından Örnekler

| Sayfa / Satır | GT | Vesaik CER | Surya `<img>` Çıktısı (Özet) | Surya CER |
|---|---|---:|---|---:|
| `page_033 / baseline_8mo8kbt` | ⁧رئیس⁩ | **%0.0** | *"A black-and-white sketch of a squiggly line with a small mark above it"* | **%2.575.0** |
| `page_003 / baseline_f9szhil` | ⁧دیاربکر⁩ | **%0.0** | *"A diamond-shaped emblem divided into four quadrants..."* | %2.214.3 |
| `page_003 / baseline_8lah2o5` | ⁧دیاربکر⁩ | **%14.3** | *"A black-and-white diamond-shaped emblem containing a stylized face..."* | %2.114.3 |
| `page_036 / ann_maintext_c2bdd5` | ⁧نکده مبعوسی⁩ | **%9.1** | *"Hand-drawn Chinese characters or symbols on a lined paper surface"* | %1.118.2 |
| `page_022 / ann_date_79c7bf` | ⁧اساس نومره‌سی⁩ | **%30.8** | *"Logo of the Ministry of Education of Pakistan — الميدر"* | %1.092.3 |

---

## 5. Tam Sayfa Ground Truth Görünümleri ve Ek Satır Kırpımları

### A. Kolay Sayfa — `easy / page_002` (39 Satır)

![Kolay seviye Osmanlıca Rik'a belgesi üzerinde Ground Truth satır poligonları](/images/surya-benchmark/page_easy_clean.jpg)

**`#1` `baseline_docv1px`** (`MainText`, `685×58 px`) — karalanmış kelimeli satır:

![Kolay sayfa 1. satır Oracle GT kırpımı](/images/surya-benchmark/crop_easy_clean_1_baseline_docv1px.png)

- **GT:** ⁧یوقسه بویله بر فراری قبول ایتمز ایدم. و اورادن کویه کلدم. قائمقامه مراجعت ایتدم⁩
- **Vesaik Rika HTR v0.2.0-alpha:** **`%0.0`** | **Surya 2.5 Q8_0:** **`%39.0`** (`برالله` halüsinasyonu)

**`#2` `baseline_wd2a7z6`** (`MainText`, `681×71 px`):

![Kolay sayfa 2. satır Oracle GT kırpımı](/images/surya-benchmark/crop_easy_clean_2_baseline_wd2a7z6.png)

- **GT:** ⁧چویردیلر. سلاح استعمال ایتدیلر. بنم مقابله‌مه وقت براقمقسزین بزی، جمله‌مزی طوتدیلر.⁩
- **Vesaik Rika HTR v0.2.0-alpha:** **`%2.5`** | **Surya 2.5 Q8_0:** **`%54.4`** (Urduca `ہ` kayması)

**`#3` `baseline_fbywy2t`** (`MainText`, `138×58 px`):

![Kolay sayfa 3. satır Oracle GT kırpımı](/images/surya-benchmark/crop_easy_clean_3_baseline_fbywy2t.png)

- **GT:** ⁧صحیفه - ١⁩
- **Vesaik Rika HTR v0.2.0-alpha:** **`%0.0`** | **Surya 2.5 Q8_0:** **`%85.7`** (`جنن - ۱۰`)

### B. Orta Sayfa — `medium / page_022` (40 Satır)

![Orta seviye yoğun Osmanlıca arşiv sayfası üzerinde GT satır poligonları](/images/surya-benchmark/page_medium.jpg)

**`#1` `baseline_7rvs2g5`** (`Date`, `708×98 px`):

![Orta sayfa tarih satırı Oracle GT kırpımı](/images/surya-benchmark/crop_medium_1_baseline_7rvs2g5.png)

- **GT:** ⁧١٧ نیسان ١٣٣٩ صالی⁩
- **Vesaik Rika HTR v0.2.0-alpha:** **`%0.0`** | **Surya 2.5 Q8_0:** **`%55.6`** (`۱۷ / ۱۰ / ۱۶۲۹ ماحد`)

**`#2` `ann_maintext_c54caf`** (`MainText`, `1823×182 px`):

![Orta sayfa ana metin satır kırpımı](/images/surya-benchmark/crop_medium_2_ann_maintext_c54caf.png)

- **GT:** ⁧و ایکینجی ماده‌لرینه توفیقاً جمله‌سنک اعداملرینه و فقط استقلال محاکمی قانونک اوچونجی ماده‌سی⁩
- **Vesaik Rika HTR v0.2.0-alpha:** **`%15.2`** | **Surya 2.5 Q8_0:** **`%44.6`**

**`#3` `ann_maintext_49b967`** (`MainText`, `1842×143 px`):

![Orta sayfa ortanca satır kırpımı](/images/surya-benchmark/crop_medium_3_ann_maintext_49b967.png)

- **GT:** ⁧٣١٠ تولدلی عیسی محمود اوغلی عیسی رامو، نزیب‌دن ٣١٦ تولدلی خلیل اوغلی عثمان حقلرنده اجرا قیلنان محاکمه نتیجه‌سنده:⁩
- **Vesaik Rika HTR v0.2.0-alpha:** **`%16.2`** | **Surya 2.5 Q8_0:** **`%61.3`**

**`#4` `ann_date_79c7bf`** (`Marginalia`, `221×164 px`):

![Orta sayfa derkenar kırpımı (Esas Numarası)](/images/surya-benchmark/crop_medium_4_ann_date_79c7bf.png)

- **GT:** ⁧اساس نومره‌سی⁩
- **Vesaik Rika HTR v0.2.0-alpha:** **`%30.8`** (⁧اساس سنمروسی⁩) | **Surya 2.5 Q8_0:** **`%1.092.3`** (*Pakistan Ministry of Education logosu*)

### C. Zor Sayfa — `hard_A / page_004` (31 Satır)

![Zor seviye düşük kontrastlı Osmanlıca el yazması belgesi](/images/surya-benchmark/page_hard.jpg)

**`#1` `ann_d77519098c2446fea57ea43d2006aa98`** (`MainText`, `844×74 px`):

![Zor sayfa en iyi Surya örneği kırpımı](/images/surya-benchmark/crop_hard_1_ann_d77519098c2446fea57ea43d2006aa98.png)

- **GT:** ⁧قیاممزک اسبابی، پیرانده بر وقعه اولدی، مصادمه اولدی. طرفیندن مجروحلر اولدی. بو ده⁩
- **Vesaik Rika HTR v0.2.0-alpha:** **`%10.4`** | **Surya 2.5 Q8_0:** **`%33.8`**

**`#2` `ann_32f2552676064050b1a1f51e97b8d45f`** (`MainText`, `822×90 px`):

![Zor sayfa ortanca satır kırpımı](/images/surya-benchmark/crop_hard_2_ann_32f2552676064050b1a1f51e97b8d45f.png)

- **GT:** ⁧سز غایه‌کز دیمک که شریعتدن واقع اولدیغنه حکم ایتدیکز. اندن قیام ایتدیکز اویله می؟ شیخ افندی،⁩
- **Vesaik Rika HTR v0.2.0-alpha:** **`%23.6`** | **Surya 2.5 Q8_0:** **`%50.6`**

**`#3` `ann_8b524bbdf7eb4ba98539c41fdb4407e8`** (`MainText`, `182×60 px`):

![Zor sayfa kısa soru satırı kırpımı](/images/surya-benchmark/crop_hard_3_ann_8b524bbdf7eb4ba98539c41fdb4407e8.png)

- **GT:** ⁧جائز میدر؟⁩
- **Vesaik Rika HTR v0.2.0-alpha:** **`%44.4`** | **Surya 2.5 Q8_0:** **`%88.9`** (`9. هار سد .`)

---

## 6. Hata Taksonomisi (445 Satır Üzerinden)

| Bulgu | Surya 2.5 Q8_0 | Vesaik Rika HTR v0.2.0-alpha | Açıklama |
|---|---:|---:|---|
| `<think>` sızıntısı / API hatası | **0 / 445** | **0 / 445** | Tüm Surya çağrıları temiz döndü |
| `max_tokens = 256` tekrar döngüsü (`length`) | **1 / 445 (%0.2)** | 0 / 445 | `hard_B / page_010` (`8.671 ms`, `%208.2` CER) |
| **`<img>` görsel/logo/mühür halüsinasyonu** | **8 / 445 (%1.8)** | 0 / 445 | Tamamı `medium` defterindeki kısa/eğik satırlar |
| **Urduca glif kayması (`ہ`, `ے`, `ں`)** | **91 / 445 (%20.4)** | **0 / 445** | Rik’a yazıyı sıklıkla Urduca/Nastaliq olarak yorumlama |
| **Kanonik dışı Arapça `ي` / `ك` üretimi** | **75 / 445 (%16.9)** | **0 / 445** | Normalizasyon öncesi tutarsız kodlama |
| **Latin ASCII karakter sızıntısı** | **26 / 445 (%5.8)** | **0 / 445** | `<img>` açıklamaları, `"lee"`, LaTeX `<math>` vb. |
| Genişlik sınırı (`fixed_width = 2560`) atlaması | 0 / 445 | **1 / 445 (%0.2)** | `hard_B / page_020__baseline_8ih2vi4` (`2396×88 px`) |

---

## 7. Sınırlılıklar ve Geçerlilik Tehditleri

1. **Zero-shot vs fine-tuned karşılaştırması:** Bu test, *genel amaçlı* Surya 2.5’i *Osmanlıca Rik’a ile özel eğitilmiş* `Vesaik Rika HTR v0.2.0-alpha` ile kıyaslamaktadır. Sonuç “VLM mimarisi HTR için kötüdür” değil, **“ince ayar yapılmamış Surya 2.5, tarihî Osmanlıca Rik’a el yazması için kullanıma hazır değildir”** anlamına gelir.
2. **Niceleme (`Q8_0`) ve mod seçimi:** CPU’da çalıştırılabilirlik için `Q8_0` GGUF kullanılmıştır (`bf16` değil) ve Surya’nın tam-sayfa (`full-page`) düzen modu henüz denenmemiştir (sonraki çalışma olarak planlanmıştır). Bununla birlikte `%45+` puanlık CER farkı ve yoğun Urduca kayması nicemeden ziyade alan uyumsuzluğuna işaret eder.
3. **`kaf_only = true`:** Bu eşleme `گ/ڭ` ayrımını değerlendirme dışında bırakır; tam Osmanlıca ortografi için `kaf_only = false` bir sonraki sürüm hedeflenmektedir.
4. **Model olgunluğu (`v0.2.0-alpha` SemVer statüsü):** `Vesaik Rika HTR v0.2.0-alpha` (slug: `vesaik-rika-htr-0.2.0-alpha`), Kraken tabanlı mimarimizin **2. deneysel sürümüdür**. SemVer gereği `MAJOR = 0` ve `-alpha` etiketi **henüz production-ready olmadığını** ve çıktı sözleşmesinin ileride değişebileceğini gösterir; çözücü/dil modeli farkları ağırlık sürümünü değiştirmeden sonekle (`greedy` vs `+ KenLM`) ifade edilir.
5. **Küçük GT kenar durumu:** `hard_B / page_020` ve `page_010` matbu başlığında görüntüde ⁧قرار دفتریدر⁩ yazmasına rağmen GT’de son `در` eksiktir.

---

## 8. Sonuç ve Gelecek Adımlar

- **Üretim kararı:** Zero-shot **Surya 2.5 Q8_0**, mevcut Osmanlıca Rik’a hattına **eklenmemelidir**. Tüm 11 doğrulama sayfasında (445 satır) **Vesaik Rika HTR v0.2.0-alpha + KenLM** (`%13.86` CER / `%48.76` WER) hem doğruluk (**4.3× daha iyi CER**) hem CPU hızı (**3.2× daha hızlı**) açısından açık ara öndedir.
- **Sıradaki adımlar:**
  1. Mevcut hatta en yüksek getiriyi **satır segmentasyonunun iyileştirilmesi** ve **daha geniş/döneme duyarlı KenLM** sağlar.
  2. Surya 2.5 için bir sonraki deney **full-page modu** (ayrı Bölüm 2) ve/veya GPU üzerinde Osmanlıca Rik’a ile **fine-tuning** olmalıdır.

İlgili yazılarım: [TBMM Dijital Arşiv Projesi: Teknik Mimari](/blog/tbmm-dijital-arsiv-teknik-mimari/) ve [Osmanlıca Rumi Takvimden Miladi Takvime Dönüşümün İncelikleri](/blog/rumi-miladi-takvim-donusumu/).

---

## 9. Sıkça Sorulan Sorular (SSS)

### Surya 2.5 ince ayar yapmadan Osmanlıca Rik’a el yazmasını okuyabilir mi?

Hayır. 11 doğrulama sayfasındaki 445 Oracle GT satırında zero-shot Surya 2.5 Q8_0 **%59.63 normalize CER** ve **%112.68 WER** üretti. Aynı kırpımlarda `Vesaik Rika HTR v0.2.0-alpha` greedy modda **%15.63 CER**, `+ KenLM` ile **%13.86 CER** elde etti. Surya’nın %20 CER altına inebildiği tek 2 satır el yazısı değil, matbu başlık satırlarıdır.

### Surya 2.5 Osmanlıca Rik’a belgelerinde neden başarısız oldu?

En belirgin üç neden alan uyumsuzluğudur: (1) **91/445 satırda (%20.4)** Rik’a el yazısını Urduca/Nastaliq sanarak Urduca glifler (`ہ`, `ے`, `ں`) üretmesi, (2) **75/445 satırda (%16.9)** kanonik dışı Arapça `ي/ك` ve **45 hatalı `گ`** üretip `ژ` harfinin tamamını (16/16) kaçırması ve (3) kısa/eğik satırlarda metin yerine **8 adet `<img>` logo/mühür/çizim halüsinasyonu** ile **1 LaTeX denklem** çıktısı vermesidir.

### CPU üzerinde Vesaik Rika HTR v0.2.0-alpha, Surya 2.5’ten ne kadar hızlıdır?

`Intel Core i7-10700` CPU üzerinde `Vesaik Rika HTR v0.2.0-alpha` ortalama **794.1 ms/satır** (KenLM ile yaklaşık **811.5 ms/satır**) hızında çalışırken, `Surya 2.5 Q8_0` (`llama-server`, 12 thread, `--parallel 1`) ortalama **2.617.4 ms/satır** (maksimum `8.670.8 ms`) sürdü. Yani alan-özel HTR modeli CPU’da **3.3× daha hızlıdır**.

### KenLM dil modeli Osmanlıca HTR doğruluğunu ne kadar artırıyor?

Birebir aynı 11 sayfa (445 satır, 4.866 kelime) üzerinde `beam_width = 16`, `alpha = 0.1`, `beta = 0.5` ayarlarıyla **KenLM**, `Vesaik Rika HTR v0.2.0-alpha` modelinin normalize CER değerini **%15.32’den %13.86’ya** (`-1.46` puan), normalize WER değerini ise **%54.26’dan %48.76’ya** (`-5.50` puan) düşürdü ve satır başına yalnızca **+17.4 ms** ek gecikme getirdi.

### Benchmark’ta eğitim sızıntısı (data leakage) var mı ve Ground Truth nasıl doğrulandı?

Hayır, eğitim sızıntısı yoktur. 106 sayfalık PAGE-XML koleksiyonu `seed = 42` ve `val_ratio = 0.15` ile **90 eğitim / 16 doğrulama** sayfasına ayrılmıştır; test edilen 11 Arapça GT sayfasının tamamı yalnızca doğrulama kümesindedir. Tüm Ground Truth transkripsiyonları **Osmanlı Türkçesi bilen doktor unvanlı uzmanlar** tarafından doğrulanmıştır.

### Vesaik Rika HTR v0.2.0-alpha production-ready midir?

Hayır. `Vesaik Rika HTR v0.2.0-alpha` (slug: `vesaik-rika-htr-0.2.0-alpha`), Kraken tabanlı CTC mimarisi kullanan **2. deneysel sürümdür** ve henüz *production-ready* değildir. SemVer’deki `MAJOR = 0` ve `-alpha` ön-sürüm etiketi, ilerleyen sürümlerde çıktı sözleşmesinin (`kaf_only=true → false` gibi) ve model ağırlıklarının değişeceğini açıkça belirtir.
