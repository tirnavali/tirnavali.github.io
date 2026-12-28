---
title: "Zero-Shot VLM vs. Domain-Specific HTR: Surya 2.5 vs. Vesaik Rika HTR v0.2.0-alpha on Ottoman Turkish Manuscripts"
date: 2026-12-28
lastmod: 2026-12-28
description: "11 held-out pages (445 lines) of PhD-verified Ottoman Rik'a Oracle GT comparing zero-shot Surya 2.5 Q8_0 vs. Kraken-based Vesaik Rika HTR v0.2.0-alpha."
summary: "On 11 leak-free Ottoman Turkish validation pages (445 lines, 4,866 words), zero-shot Surya 2.5 Q8_0 scores 59.63% CER on CPU vs. 15.63% greedy and 13.86% with KenLM for Vesaik Rika HTR v0.2.0-alpha."
keywords: ["Ottoman Turkish OCR", "Ottoman HTR", "Rik'a handwriting recognition", "Surya 2.5 benchmark", "Kraken HTR", "KenLM", "Vesaik Rika HTR", "Document AI", "historical manuscript OCR", "zero-shot VLM OCR"]
tags: ["ottoman-turkish", "htr", "ocr", "surya", "kraken", "kenlm", "benchmark", "vlm", "document-ai"]
categories: ["Artificial Intelligence", "Archive Management"]
images: ["/images/surya-benchmark/benchmark_overview.png"]
showTableOfContents: true
author: "tirnavali"
---

{{< katex >}}

**Direct answer:** No — zero-shot **Surya 2.5 Q8_0** (CPU via `llama-server`) cannot replace the Kraken-based CTC model **Vesaik Rika HTR v0.2.0-alpha** on historical Ottoman Turkish Rik’a manuscripts. Across **11 held-out validation pages (445 lines · 4,866 words)** with **zero training data leakage** and Ground Truth verified by **PhD-holding Ottoman Turkish specialists**, Surya 2.5 scored **59.63% normalized CER** compared to **15.63% greedy** and **13.86% with KenLM** for `Vesaik Rika HTR v0.2.0-alpha` (**4.3× lower error**) while running **3.3× slower on CPU** (`2,617 ms/line` vs. `794 ms/line`).

{{< alert "circle-info" >}}
**Key Takeaways (TL;DR):**

- **Accuracy (445 lines, Oracle GT):** `Vesaik Rika HTR v0.2.0-alpha + KenLM` **13.86% CER / 48.76% WER**, `greedy` **15.63% CER / 54.79% WER**, zero-shot `Surya 2.5 Q8_0` **59.63% CER / 112.68% WER**.
- **CPU Latency (`Intel Core i7-10700`):** `Vesaik Rika HTR` **794.1 ms/line** (`+17.4 ms` KenLM decode), `Surya 2.5 Q8_0` **2,617.4 ms/line** (**3.3× slower**).
- **Hallucinations & script drift:** Surya produced **8 `<img>` logo/stamp/sketch hallucinations**, **1 token repetition loop** (`8.67 s`), **1 LaTeX physics equation**, and **Urdu glyph drift on 91/445 lines (20.4%)**.
- **Outlier sensitivity:** Even after removing all 9 outlier lines (**436 lines remaining**), Surya stayed at **55.97% CER**. The **only 2 lines** below 20% CER were **printed ledger headers**, not handwriting.
{{< /alert >}}

| Benchmark Property | Value |
|---|---|
| **Evaluation Mode** | Line-level Oracle Ground Truth (line segmentation errors excluded) |
| **Dataset Scope** | 11 validation pages · 445 lines · 30,160 normalized chars · 4,866 words |
| **GT Verification** | PhD-holding Ottoman Turkish specialists (PAGE-XML) |
| **Data Leakage** | None (`seed = 42`, `90` train / `16` val; all 11 Arabic-script GT validation pages) |
| **Models Compared** | `Vesaik Rika HTR v0.2.0-alpha` (`greedy` & `+ KenLM`, *not yet production-ready*) vs. `Surya 2.5 Q8_0` |
| **Hardware** | `Intel Core i7-10700` (CPU-only, `31.8 GB RAM`, Windows 11) |

## 1. Motivation

Small open-weights vision-language models (VLMs) are becoming remarkably capable on modern printed documents, multilingual pages, and complex layouts. This benchmark answers a concrete engineering question:

> **Can a ~689M-parameter modern VLM runnable locally on CPU (Surya 2.5 GGUF) match or outperform a domain-specific Kraken-based HTR model (`Vesaik Rika HTR v0.2.0-alpha`) on historical Ottoman Turkish Rik’a handwriting without fine-tuning?**

To isolate text recognition from layout/line-segmentation errors, I used an **Oracle Ground Truth** setup: every model received the **exact same deskewed, masked line crops** extracted from specialist-verified PAGE-XML annotations.

---

## 2. Methodology

### 2.1. Ground Truth Corpus, Specialist Verification, and Leak-Free Split

- The source corpus consists of annotated historical Ottoman archival records in **PAGE-XML** format (`Coords`, `Baseline`, `TextEquiv/Unicode`, `custom`/`TextRegion/@type`).
- **All Ground Truth transcriptions were verified by PhD-holding specialists in Ottoman Turkish.**
- **Zero training data leakage:** The **106-page** corpus was split deterministically (`seed = 42`, `val_ratio = 0.15`) into **90 training / 16 validation** pages. Every validation page containing Arabic-script Ottoman GT — **all 11 pages (445 lines)** — was evaluated here; none appears in the `Vesaik Rika HTR v0.2.0-alpha` training set. *(The other 5 validation pages contain no Arabic-script GT lines and were filtered out.)*

### 2.2. Collection & Line Breakdown (11 Pages / 445 Lines)

| Bucket | Collection ID | Pages | Lines | GT Chars (Norm) | GT Words | Label Distribution |
|---|---|---:|---:|---:|---:|---|
| **`easy`** | `629322ef` | 1 | 39 | 2,790 | 436 | `MainText: 39` |
| **`medium`** | `c879196a` | 6 | 273 | 16,343 | 2,679 | `MainText: 240`, `Marginalia: 21`, `Date: 12` |
| **`hard_A`** | `703dc984` | 2 | 64 | 4,220 | 688 | `MainText: 64` |
| **`hard_B`** | `ec48abc7` | 2 | 69 | 6,807 | 1,063 | `MainText: 69` |
| **Total** | **4 collections** | **11** | **445** | **30,160** | **4,866** | `MainText: 412`, `Marginalia: 21`, `Date: 12` |

**Filtering rules:**

1. **`Signature`, `Number`, and `Stamp`** annotations were excluded.
2. Only lines containing **Arabic-script characters (`U+0600–U+06FF`)** were kept.
3. Minimum geometry: ≥3 polygon points or ≥2 baseline points.
4. Reading order follows Ottoman right-to-left (RTL), top-to-bottom region sorting.

### 2.3. Shared Line Cropping & Preprocessing Pipeline

Both `Vesaik Rika HTR v0.2.0-alpha` and `Surya 2.5` received **pixel-identical** crops generated from grayscale page scans:

1. **Neighbor polygon capture:** Nearby line polygons within `±40 px` horizontally and `±80 px` vertically are rasterized into a neighbor mask.
2. **Baseline skew estimation & deskew:**
   - A line is fitted to `Baseline` points using `cv2.fitLine`.
   - If `|angle| ≥ 2.0°`, the crop (bilinear) and masks (nearest-neighbor) are rotated with `cv2.warpAffine`, padded with the 90th-percentile paper background tone.
   - **Aspect-ratio guard:** Rotations are retained only when they flatten the polygon’s width/height ratio.
3. **Polygon masking & diacritic recovery (`pad = 24 px`):**
   - The line polygon is dilated with a `4 px` elliptical kernel while blocking pixels owned by neighboring polygons.
   - Using local Gaussian background subtraction (`sigma = max(9, 0.45 × line_height)`), detached dots, diacritics, and *kef keşide* strokes within `reach = clip(0.28 × line_height, 6, 14)` px are rescued under a `distanceTransform` Voronoi ownership constraint.
   - Outside-polygon pixels are filled with paper background tone.
4. **Small-line upscaling:** Lines shorter than `44 px` are Lanczos-upscaled to `56 px` height (capped at `2400 px` width).
5. **Input encoding:** `Vesaik Rika HTR` receives the grayscale `PIL.Image` directly; `Surya 2.5` receives the same crop converted to `RGB` PNG (`compress_level=1`, base64 data URL).

### 2.4. Models, Runtime Settings & Hardware

**Environment:**

- **CPU:** `Intel(R) Core(TM) i7-10700 CPU @ 2.90GHz` (8 physical / 16 logical cores)
- **RAM:** `31.8 GB`
- **OS:** `Windows 11 Enterprise` (`10.0.22621`)
- **GPU:** None used (CPU-only, `-ngl 0`).
- **Core Stack:** `torch 2.10.0+cpu`, `kraken 7.1`, `opencv`, `Pillow`
- **Surya Server:** `llama.cpp` `llama-server` (`1.2.0-dev`, build `13749`, commit `92f5e5c9b`, Clang `22.1.8`, Windows x86_64 CPU)

**Model Checksums (SHA256):**

| Component | File / Model | Size | SHA256 |
|---|---|---:|---|
| **Vesaik Rika HTR v0.2.0-alpha** | `best_0.8253.safetensors` (Kraken-based) | — | `d56fab5457a914c08aa23e9847c714360eca96725f344a980835d3e56b902e21` |
| **Surya 2.5 VLM** | `surya-2.5-Q8_0.gguf` (`datalab-to/surya-ocr-2.5-gguf`) | `628,680,096` bytes | `5ab34c76845f66d2882ec5c89735894b700e0a7decd08898ab962b2afb9aca57` |
| **Surya 2.5 Vision Projector** | `surya-2.5-mmproj.gguf` (`datalab-to/surya-ocr-2.5-gguf`) | `207,345,920` bytes | `f245dbf784cf73683a273a37fefae0d0d7983b083a5d2fecf9309476f861f659` |

**Decoding & Prompt Configuration:**

- **Vesaik Rika HTR v0.2.0-alpha (greedy):** `fixed_width = 2560`, `padding = 16`, `kaf_only = true`, `preserves_zwnj = true`, `batch_size = 8`. Lines exceeding the trained width fall back to empty output per the production pipeline guard (only **1/445 lines**: `hard_B / page_020__baseline_8ih2vi4`, `2396×88 px`, aspect `27.2:1`).
- **Vesaik Rika HTR v0.2.0-alpha + KenLM:** Measured on the exact same 11 pages / 445 lines / 4,866 words in Linux/Docker with `beam_width = 16`, `alpha = 0.1`, `beta = 0.5`. Greedy on that Docker run was `15.32%` CER_norm / `54.26%` WER_norm (consistent within `0.31` pp of the Windows CPU run at `15.63%` / `54.79%`).
- **Surya 2.5 `llama-server` flags:**

```text
-m surya-2.5-Q8_0.gguf --mmproj surya-2.5-mmproj.gguf -ngl 0
--host 127.0.0.1 --port 8089 --parallel 1 --ctx-size 4096
--threads 12 --alias datalab-to/surya-ocr-2.5 --jinja --special
```

- **Official Surya 2.5 block prompt (`/v1/chat/completions`):**
  - Order: `image_url` (`data:image/png;base64,...`) followed by `"OCR this block image to HTML."`.
  - Deterministic decoding: `temperature = 0.0`, `max_tokens = 256`.
  - HTML post-processing: stripped trailing `<|im_end!>`, `<|im_end|>`, `<|endoftext|>`; converted `<br>` and HTML tags to spaces, applied `html.unescape`, collapsed whitespace.

### 2.5. Unicode Normalization & Error Metrics

Micro-averaged Levenshtein error rates across all characters and words:

$$\text{CER} = \frac{\sum_i d_{\text{char}}(\hat{y}_i, y_i)}{\sum_i |y_i|} \times 100, \qquad \text{WER} = \frac{\sum_i d_{\text{word}}(\hat{y}_i, y_i)}{\sum_i |y_i|_{\text{word}}} \times 100$$

**Canonical Ottoman Unicode Normalization (`kaf_only = true`):**

1. Unicode `NFKC`, removing zero-width/invisible controls (`U+200B`, `U+200D`, `U+200E`, `U+200F`, `U+FEFF`) while preserving intra-word `ZWNJ` (`U+200C`).
2. `CANON_MAP`: `ي/ى/ۍ → ی`, `ك → ک`, `ں → ن`, `ە/ة → ه`, `ۆ → و`, tatweel `ـ` stripped, `۰–۹ → ٠–٩`, `۔ → .`, `, → ،`, curly quotes → `"`, `هٔ/ه\u200cٔ → ۀ`.
3. `KAF_ONLY_MAP` (`kaf_only = true`): `گ/ڭ/ݣ/ګ → ک`.
4. Short harakat (`U+064C–U+0653`, `U+0655`, `U+065B`, `U+0670`) removed; tanwin fatha (`ً`) and izafet hamza (`ٔ`) retained.
5. **Normalized eval (`cer_norm` / `wer_norm`):** Punctuation marks (`« » " ' ( ) [ ] { } . , ; : ! ? ؟ ، ؛ - _ / \`) replaced with spaces and whitespace collapsed.

### 2.6. Latency Measurement

- **Vesaik Rika HTR v0.2.0-alpha (greedy):** 445 lines at `batch_size = 8` on CPU averaged **`794.1 ms/line`**.
- **+ KenLM overhead:** **`+17.4 ms/line`** (`~811.5 ms/line` total).
- **Surya 2.5 Q8_0:** Sequential HTTP `POST` (`--parallel 1`, `temperature = 0.0`) took **`1,164.7 s` (`19.4 min`)** → **`2,617.4 ms/line` avg** (`min: 312.2 ms`, `median: 2,466.4 ms`, `p90: 4,652.8 ms`, `max: 8,670.8 ms`).

---

## 3. Quantitative Results (11 Pages / 445 Lines)

![Comparison chart of Vesaik Rika HTR v0.2.0-alpha greedy, +KenLM, and Surya 2.5 Q8_0 across 11 Ottoman Turkish validation pages](/images/surya-benchmark/benchmark_overview.png)

### 3.1. Overall Three-Way Comparison

| Model | Lines | CER (Raw) | WER (Raw) | CER (Norm) | WER (Norm) | CPU Latency (ms/line) | Loops / `<img>` / Errors |
|---|---:|---:|---:|---:|---:|---:|---:|
| **Vesaik Rika HTR v0.2.0-alpha (greedy)** | 445 | 15.94% | 55.77% | 15.63% | 54.79% | **794.1 ms** | 0 / 0 / 1 *(width)* |
| **Vesaik Rika HTR v0.2.0-alpha + KenLM** | 445 | **14.15%** | **49.73%** | **13.86%** | **48.76%** | ~811.5 ms *(+17.4 ms LM)* | — |
| **Surya 2.5 Q8_0 (zero-shot)** | 445 | 60.11% | 113.77% | 59.63% | 112.68% | 2,617.4 ms | **1** / **8** / 0 |
| *Surya 2.5 (excl. 9 outliers)* | *436* | *56.43%* | *109.94%* | *55.97%* | *108.59%* | — | — |
| *Vesaik greedy (same 436 lines)* | *436* | *15.93%* | *55.83%* | *15.62%* | *54.84%* | — | — |

### 3.2. By Collection

| Collection | Pages / Lines | Vesaik greedy CER / WER (Norm) | Vesaik + KenLM CER / WER (Norm) | Surya 2.5 CER / WER (Norm) | Surya ms/line | Surya `<img>` / Loops |
|---|---:|---:|---:|---:|---:|---:|
| **`easy` (`629322ef`)** | 1 / 39 | 4.84% / 23.68% | **3.76% / 18.16%** | 54.46% / 107.36% | 1,922 ms | 0 / 0 |
| **`medium` (`c879196a`)** | 6 / 273 | 11.11% / 44.66% | **9.24% / 37.67%** | 61.85% / 114.80% | 2,472 ms | **8** / 0 |
| **`hard_A` (`703dc984`)** | 2 / 64 | 24.24% / 75.36% | **23.10% / 72.45%** | 50.16% / 105.98% | 1,861 ms | 0 / 0 |
| **`hard_B` (`ec48abc7`)** | 2 / 69 | 25.63% / 79.87% | **23.47% / 74.04%** | 62.08% / 113.83% | 4,286 ms | 0 / **1** |

### 3.3. Per-Page Results (All 11 Pages)

| Collection | Page | Lines | Vesaik greedy CER / WER (Norm) | Surya 2.5 CER / WER (Norm) | Surya Avg ms | `<img>` / Loops |
|---|---|---:|---:|---:|---:|---:|
| `easy` | `page_002` | 39 | **4.84%** / **23.68%** | 54.46% / 107.36% | 1,922 ms | 0 / 0 |
| `hard_A` | `page_004` | 31 | **24.97%** / **76.60%** | 50.83% / 106.12% | 2,141 ms | 0 / 0 |
| `hard_A` | `page_006` | 33 | **23.36%** / **73.87%** | 49.34% / 105.81% | 1,597 ms | 0 / 0 |
| `medium` | `page_003` | 53 | **7.35%** / **33.08%** | 75.63% / 134.87% | 1,849 ms | **4** / 0 |
| `medium` | `page_022` | 40 | **15.69%** / **57.37%** | 67.46% / 123.51% | 3,344 ms | **2** / 0 |
| `medium` | `page_025` | 45 | **14.94%** / **54.14%** | 53.22% / 107.18% | 2,760 ms | 0 / 0 |
| `medium` | `page_029` | 46 | **14.61%** / **57.06%** | 56.46% / 104.50% | 2,538 ms | 0 / 0 |
| `medium` | `page_033` | 50 | **5.45%** / **28.06%** | 63.97% / 110.97% | 2,095 ms | **1** / 0 |
| `medium` | `page_036` | 39 | **5.54%** / **27.08%** | 56.01% / 110.72% | 2,500 ms | **1** / 0 |
| `hard_B` | `page_010` | 38 | **24.47%** / **79.38%** | 61.97% / 115.38% | 4,701 ms | 0 / **1** |
| `hard_B` | `page_020` | 31 | **27.22%** / **80.53%** | 62.23% / 111.73% | 3,777 ms | 0 / 0 |

### 3.4. Ottoman-Specific Letters (Raw Output Counts, 445 Lines)

| Letter | Ground Truth | Vesaik Rika HTR v0.2.0-alpha | Surya 2.5 Q8_0 | Note |
|---|---:|---:|---:|---|
| **`پ` (pe)** | 58 | **47** | 23 | Surya missed 60% |
| **`چ` (çim)** | 85 | **93** | 27 | Surya missed 68% |
| **`ژ` (je)** | 16 | **13** | 0 | Surya failed to emit **all 16** occurrences |
| **`گ` (gef)** | 0 | 0 | **45 (spurious)** | Under `kaf_only=true`, GT/Vesaik fold to `ک`; Surya emitted 45 spurious `گ` |
| **`ڭ` (sağır kef)** | 0 | 0 | 0 | Absent from GT on these 11 pages (`kaf_only=true`) |

---

## 4. Standout Visual Failure Modes (Across All 445 Lines)

### 4.1. "Library of Congress" Stamp Hallucination (`medium / page_022`)

![Ottoman marginalia line crop misread by Surya 2.5 as a Library of Congress stamp](/images/surya-benchmark/crop_extra_library_of_congress.png)

| Source | Output | CER (Norm) | Latency |
|---|---|---:|---:|
| **Ground Truth** | ⁧صرا نومروسی⁩ | — | — |
| **Vesaik Rika HTR v0.2.0-alpha** | ⁧ره نومروسی⁩ | **18.2%** | — |
| **Surya 2.5 Q8_0** | `LIBRARY OF CONGRESS A circular black ink stamp featuring the text 'LIBRARY OF CONGRESS' along the inner border.` | 972.7% | 1,670 ms |

### 4.2. Ottoman Date Turned into a LaTeX Physics Equation (`medium / page_003`)

![Ottoman handwritten date crop misread by Surya 2.5 as a LaTeX formula](/images/surya-benchmark/crop_extra_math_date.png)

| Source | Output | CER (Norm) | Latency |
|---|---|---:|---:|
| **Ground Truth** | ⁧فی ١٦ مارت ١٣٣٩⁩ | — | — |
| **Vesaik Rika HTR v0.2.0-alpha** | ⁧فی ١٦ مارت ١٣٣٩⁩ | **0.0%** | — |
| **Surya 2.5 Q8_0** | `\frac{1}{2} \times a v \times 1` *(raw: `<math>...</math>`)* | 153.3% | 890 ms |

### 4.3. Surya 2.5’s Best Line Out of 445 — a Printed Ledger Header (`hard_B / page_020`)

![Printed Ottoman ledger header crop — Surya 2.5's lowest-CER line out of 445](/images/surya-benchmark/crop_extra_best_surya_header.png)

| Source | Output | CER (Norm) | Latency |
|---|---|---:|---:|
| **Ground Truth** | ⁧اسکی‌شهر، بیله‌جک، کوتاهیه منطقه‌سی استقلال محکمه‌سی قرار دفتری⁩ | — | — |
| **Vesaik Rika HTR v0.2.0-alpha** | ⁧اسکی‌شهر، بیله‌جک، کوتاهیه منطقه‌سی استقلال محکمه‌سی قرار دفترید⁩ | **1.6%** | — |
| **Surya 2.5 Q8_0** | ⁧اسکیشمر، پیله جک ، گو تاهیه، منطقه سی استقلال محکمه سی قرار دفتر یدر⁩ | 16.4% | 2,914 ms |

{{< alert "lightbulb" >}}
**Honesty note:** The **only two lines** where Surya 2.5 achieved under 20% CER (`16.4%` and `18.0%`) are **printed (*matbuu*) headers** rather than Rik’a handwriting. Also, the image visibly reads **⁧قرار دفتریدر⁩**, whereas the GT omits the trailing `در` suffix — slightly penalizing both models equally. Even so, Surya still slipped on `اسکیشمر`, `پیله جک`, and `گو تاهیه`.
{{< /alert >}}

### 4.4. Token Repetition Loop (`hard_B / page_010`)

![Long Ottoman handwritten line crop where Surya 2.5 entered a repetition loop](/images/surya-benchmark/crop_extra_loop.png)

| Source | Output | CER (Norm) | Latency |
|---|---|---:|---:|
| **Ground Truth** | ⁧آلتنده تشکلی ایچون هر صورتله آکلاشلمش اولدیغنه و بوکا دائر بر پروژه احضار ایتدیکنه و بونک کندیسنک⁩ | — | — |
| **Vesaik Rika HTR v0.2.0-alpha** | ⁧جامعه‌سی آلتنده تشکلی ایکون هر صورتله آکلایمن اولوینه و بوکا دائ بر بروره اچضار ایتدیکنه ویوینک کندیسنک⁩ | **22.7%** | — |
| **Surya 2.5 Q8_0** | `جمہہ آن نتیجہ کیونکہ ...` *(repeated 3+ times until `max_tokens=256`)* | 208.2% | **8,671 ms** |

### 4.5. Additional `<img>` Visual Hallucinations

| Page / Line | GT | Vesaik CER | Surya `<img>` Output (Summary) | Surya CER |
|---|---|---:|---|---:|
| `page_033 / baseline_8mo8kbt` | ⁧رئیس⁩ | **0.0%** | *"A black-and-white sketch of a squiggly line with a small mark above it"* | **2,575.0%** |
| `page_003 / baseline_f9szhil` | ⁧دیاربکر⁩ | **0.0%** | *"A diamond-shaped emblem divided into four quadrants..."* | 2,214.3% |
| `page_003 / baseline_8lah2o5` | ⁧دیاربکر⁩ | **14.3%** | *"A black-and-white diamond-shaped emblem containing a stylized face..."* | 2,114.3% |
| `page_036 / ann_maintext_c2bdd5` | ⁧نکده مبعوسی⁩ | **9.1%** | *"Hand-drawn Chinese characters or symbols on a lined paper surface"* | 1,118.2% |
| `page_022 / ann_date_79c7bf` | ⁧اساس نومره‌سی⁩ | **30.8%** | *"Logo of the Ministry of Education of Pakistan — الميدر"* | 1,092.3% |

---

## 5. Annotated Full-Page GT Views & Additional Line Crops

### A. Easy Page — `easy / page_002` (39 Lines)

![Easy Ottoman Rik'a manuscript page with Ground Truth line polygons](/images/surya-benchmark/page_easy_clean.jpg)

**`#1` `baseline_docv1px`** (`MainText`, `685×58 px`) — contains a crossed-out word:

![Easy page line 1 Oracle GT crop with crossed-out word](/images/surya-benchmark/crop_easy_clean_1_baseline_docv1px.png)

- **GT:** ⁧یوقسه بویله بر فراری قبول ایتمز ایدم. و اورادن کویه کلدم. قائمقامه مراجعت ایتدم⁩
- **Vesaik Rika HTR v0.2.0-alpha:** **`0.0%`** | **Surya 2.5 Q8_0:** **`39.0%`** (hallucinated `برالله` from the crossed-out word)

**`#2` `baseline_wd2a7z6`** (`MainText`, `681×71 px`):

![Easy page line 2 Oracle GT crop](/images/surya-benchmark/crop_easy_clean_2_baseline_wd2a7z6.png)

- **GT:** ⁧چویردیلر. سلاح استعمال ایتدیلر. بنم مقابله‌مه وقت براقمقسزین بزی، جمله‌مزی طوتدیلر.⁩
- **Vesaik Rika HTR v0.2.0-alpha:** **`2.5%`** | **Surya 2.5 Q8_0:** **`54.4%`** (Urdu `ہ` drift)

**`#3` `baseline_fbywy2t`** (`MainText`, `138×58 px`):

![Easy page line 3 Oracle GT crop (page number)](/images/surya-benchmark/crop_easy_clean_3_baseline_fbywy2t.png)

- **GT:** ⁧صحیفه - ١⁩
- **Vesaik Rika HTR v0.2.0-alpha:** **`0.0%`** | **Surya 2.5 Q8_0:** **`85.7%`** (`جنن - ۱۰`)

### B. Medium Page — `medium / page_022` (40 Lines)

![Dense medium-difficulty Ottoman ledger page with GT line polygons](/images/surya-benchmark/page_medium.jpg)

**`#1` `baseline_7rvs2g5`** (`Date`, `708×98 px`):

![Medium page date line Oracle GT crop](/images/surya-benchmark/crop_medium_1_baseline_7rvs2g5.png)

- **GT:** ⁧١٧ نیسان ١٣٣٩ صالی⁩
- **Vesaik Rika HTR v0.2.0-alpha:** **`0.0%`** | **Surya 2.5 Q8_0:** **`55.6%`** (`۱۷ / ۱۰ / ۱۶۲۹ ماحد`)

**`#2` `ann_maintext_c54caf`** (`MainText`, `1823×182 px`):

![Medium page main text line crop](/images/surya-benchmark/crop_medium_2_ann_maintext_c54caf.png)

- **GT:** ⁧و ایکینجی ماده‌لرینه توفیقاً جمله‌سنک اعداملرینه و فقط استقلال محاکمی قانونک اوچونجی ماده‌سی⁩
- **Vesaik Rika HTR v0.2.0-alpha:** **`15.2%`** | **Surya 2.5 Q8_0:** **`44.6%`**

**`#3` `ann_maintext_49b967`** (`MainText`, `1842×143 px`):

![Medium page median main text line crop](/images/surya-benchmark/crop_medium_3_ann_maintext_49b967.png)

- **GT:** ⁧٣١٠ تولدلی عیسی محمود اوغلی عیسی رامو، نزیب‌دن ٣١٦ تولدلی خلیل اوغلی عثمان حقلرنده اجرا قیلنان محاکمه نتیجه‌سنده:⁩
- **Vesaik Rika HTR v0.2.0-alpha:** **`16.2%`** | **Surya 2.5 Q8_0:** **`61.3%`**

**`#4` `ann_date_79c7bf`** (`Marginalia`, `221×164 px`):

![Medium page marginalia crop (Pakistan Ministry of Education logo hallucination)](/images/surya-benchmark/crop_medium_4_ann_date_79c7bf.png)

- **GT:** ⁧اساس نومره‌سی⁩
- **Vesaik Rika HTR v0.2.0-alpha:** **`30.8%`** (⁧اساس سنمروسی⁩) | **Surya 2.5 Q8_0:** **`1,092.3%`** (*Pakistan Ministry of Education logo*)

### C. Hard Page — `hard_A / page_004` (31 Lines)

![Hard low-contrast Ottoman manuscript page with GT polygons](/images/surya-benchmark/page_hard.jpg)

**`#1` `ann_d77519098c2446fea57ea43d2006aa98`** (`MainText`, `844×74 px`):

![Hard page best Surya line crop](/images/surya-benchmark/crop_hard_1_ann_d77519098c2446fea57ea43d2006aa98.png)

- **GT:** ⁧قیاممزک اسبابی، پیرانده بر وقعه اولدی، مصادمه اولدی. طرفیندن مجروحلر اولدی. بو ده⁩
- **Vesaik Rika HTR v0.2.0-alpha:** **`10.4%`** | **Surya 2.5 Q8_0:** **`33.8%`**

**`#2` `ann_32f2552676064050b1a1f51e97b8d45f`** (`MainText`, `822×90 px`):

![Hard page median line crop](/images/surya-benchmark/crop_hard_2_ann_32f2552676064050b1a1f51e97b8d45f.png)

- **GT:** ⁧سز غایه‌کز دیمک که شریعتدن واقع اولدیغنه حکم ایتدیکز. اندن قیام ایتدیکز اویله می؟ شیخ افندی،⁩
- **Vesaik Rika HTR v0.2.0-alpha:** **`23.6%`** | **Surya 2.5 Q8_0:** **`50.6%`**

**`#3` `ann_8b524bbdf7eb4ba98539c41fdb4407e8`** (`MainText`, `182×60 px`):

![Hard page short question line crop](/images/surya-benchmark/crop_hard_3_ann_8b524bbdf7eb4ba98539c41fdb4407e8.png)

- **GT:** ⁧جائز میدر؟⁩
- **Vesaik Rika HTR v0.2.0-alpha:** **`44.4%`** | **Surya 2.5 Q8_0:** **`88.9%`** (`9. هار سد .`)

---

## 6. Error Taxonomy (445 Lines)

| Finding | Surya 2.5 Q8_0 | Vesaik Rika HTR v0.2.0-alpha | Notes |
|---|---:|---:|---|
| `<think>` leaks / API errors | **0 / 445** | **0 / 445** | Every Surya call returned cleanly |
| `max_tokens = 256` repetition loop (`length`) | **1 / 445 (0.2%)** | 0 / 445 | `hard_B / page_010` (`8,671 ms`, `208.2%` CER) |
| **`<img>` logo/stamp/sketch hallucination** | **8 / 445 (1.8%)** | 0 / 445 | All short/tilted crops from `medium` ledger |
| **Urdu glyph drift (`ہ`, `ے`, `ں`)** | **91 / 445 (20.4%)** | **0 / 445** | Rik’a misidentified as Urdu/Nastaliq |
| **Non-canonical Arabic `ي` / `ك` mixing** | **75 / 445 (16.9%)** | **0 / 445** | Inconsistent encoding before normalization |
| **Latin ASCII leakage** | **26 / 445 (5.8%)** | **0 / 445** | `<img>` captions, `"lee"`, LaTeX `<math>`, etc. |
| Width ceiling skip (`fixed_width = 2560`) | 0 / 445 | **1 / 445 (0.2%)** | `hard_B / page_020__baseline_8ih2vi4` (`2396×88 px`) |

---

## 7. Limitations

1. **Zero-shot vs. domain-trained:** This compares a *general-purpose* VLM (Surya 2.5) against a *domain-trained* HTR model (`Vesaik Rika HTR v0.2.0-alpha`). The takeaway is not that VLMs cannot do HTR, but that **zero-shot Surya 2.5 is not ready for historical Ottoman Rik’a handwriting**.
2. **Quantization (`Q8_0`) and input mode:** To run locally on CPU, I used `Q8_0` GGUF rather than `bf16` and evaluated block/line crops rather than Surya’s native full-page mode (planned as a follow-up experiment). Still, a 45+ pp CER gap and systemic Urdu glyph drift reflect domain mismatch rather than quantization loss.
3. **`kaf_only = true`:** Folding `گ/ڭ → ک` omits *gef* and *sağır kef* distinctions; future releases target `kaf_only = false`.
4. **Experimental status (`v0.2.0-alpha`):** Following SemVer, `MAJOR = 0` and `-alpha` signal that `Vesaik Rika HTR v0.2.0-alpha` (slug: `vesaik-rika-htr-0.2.0-alpha`) is our **second experimental iteration** and is **not yet production-ready**. Decoder/LM changes are denoted with suffixes (`greedy` vs. `+ KenLM`) rather than bumping the weight version.
5. **Minor GT edge case:** The printed headers on `hard_B / page_020` and `page_010` visibly end in ⁧قرار دفتریدر⁩, while the GT omits the trailing `در`.

---

## 8. Conclusion & Next Steps

- **Production verdict:** Do **not** add zero-shot **Surya 2.5 Q8_0** to an Ottoman Rik’a HTR pipeline. Across all 11 validation pages (445 lines), **Vesaik Rika HTR v0.2.0-alpha + KenLM** (`13.86%` CER / `48.76%` WER) delivers **4.3× lower CER** and runs **3.2× faster on CPU**.
- **Next steps:**
  1. Highest near-term ROI comes from improving **line segmentation** and expanding a **period-aware KenLM** language model.
  2. Test Surya 2.5 in **full-page mode** (Part 2) and explore **GPU fine-tuning** on Ottoman Rik’a data.

Related posts: [TBMM Digital Archive Project: Technical Architecture](/en/blog/tbmm-dijital-arsiv-teknik-mimari/) and [Subtleties of Converting Ottoman Rumi Calendar Dates to Gregorian](/en/blog/rumi-miladi-takvim-donusumu/).

---

## 9. Frequently Asked Questions (FAQ)

### Can Surya 2.5 read Ottoman Turkish Rik’a handwriting without fine-tuning?

No. Across 11 held-out validation pages (445 Oracle GT lines), zero-shot Surya 2.5 Q8_0 produced **59.63% normalized CER** and **112.68% WER**. On the exact same crops, `Vesaik Rika HTR v0.2.0-alpha` achieved **15.63% CER** greedy and **13.86% CER** with KenLM. The only two lines where Surya dropped below 20% CER were printed ledger headers, not handwriting.

### Why did Surya 2.5 fail on historical Ottoman Rik’a manuscripts?

Three domain-mismatch patterns drove most errors: (1) misreading Rik’a as Urdu/Nastaliq and emitting **Urdu glyphs (`ہ`, `ے`, `ں`) on 91/445 lines (20.4%)**, (2) unstable Arabic/Persian encoding (**75/445 lines** with `ي/ك`, **45 spurious `گ`**, and **0/16 `ژ`** recovered), and (3) emitting **8 `<img>` logo/stamp/sketch hallucinations** and **1 LaTeX equation** on short or tilted crops.

### How much faster is Vesaik Rika HTR v0.2.0-alpha than Surya 2.5 on CPU?

On an `Intel Core i7-10700` CPU, `Vesaik Rika HTR v0.2.0-alpha` averaged **794.1 ms/line** (`~811.5 ms/line` with KenLM), whereas `Surya 2.5 Q8_0` (`llama-server`, 12 threads, `--parallel 1`) averaged **2,617.4 ms/line** (max `8,670.8 ms`) — making the domain-specific HTR model **3.3× faster**.

### How much does KenLM improve Ottoman HTR accuracy?

On the exact same 11 pages (445 lines, 4,866 words) with `beam_width = 16`, `alpha = 0.1`, and `beta = 0.5`, **KenLM** reduced `Vesaik Rika HTR v0.2.0-alpha` normalized CER from **15.32% to 13.86%** (`-1.46` pp) and normalized WER from **54.26% to 48.76%** (`-5.50` pp), adding only **+17.4 ms/line**.

### Was there any training data leakage, and how was Ground Truth verified?

No, there was no training data leakage. The 106-page PAGE-XML dataset was split with `seed = 42` and `val_ratio = 0.15` into **90 training / 16 validation** pages; all 11 Arabic-script GT pages evaluated here reside strictly in the validation split. All Ground Truth transcriptions were verified by **PhD-holding specialists in Ottoman Turkish**.

### Is Vesaik Rika HTR v0.2.0-alpha production-ready?

No. `Vesaik Rika HTR v0.2.0-alpha` (slug: `vesaik-rika-htr-0.2.0-alpha`) is our **second experimental Kraken-based CTC iteration** and is not yet production-ready. Per Semantic Versioning, `MAJOR = 0` and `-alpha` indicate that future releases may change both weights and output contracts (such as moving from `kaf_only=true` to `kaf_only=false`).
