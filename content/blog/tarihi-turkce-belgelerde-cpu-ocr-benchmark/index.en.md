---
title: "Historical Turkish OCR: The Words Are There, Where Is the Sentence?"
slug: "historical-turkish-cpu-ocr-benchmark"
date: 2027-01-02T00:50:00+03:00
description: "I benchmarked nine open-source OCR and document engines without a GPU on 1920 Parliament of Türkiye (TBMM) minutes: Marker 2.2.1, Tesseract 5, PaddleOCR 3, Indra, and OCRia-nano."
summary: "PaddleOCR produced 67.62% and 3.76% CER on the same 1920 Parliament of Türkiye pages, while Marker 2.2.1 reached 2.89% CER at 2.42 s/page on CPU. Here is what actually drives the gap."
tags: ["document-ai", "ocr", "historical-turkish", "benchmark", "digital-archive", "tesseract", "paddleocr", "marker", "indra-ocr", "ocria-nano"]
categories: ["Document AI"]
series: ["Document AI for Historical Turkish Archives"]
series_order: 1
author: "tirnavali"
showTableOfContents: true
draft: false
---

You scan a historical document and run it through OCR. You can read the sentence with your own eyes right on the page. So why does your search engine still fail to find it?

Imagine searching for *"Şerif Beyin Meclisi açma nutku"* (Şerif Bey's opening speech of the Assembly) on [the page containing the 1920 opening session of the Grand National Assembly of Türkiye (TBMM)](https://www5.tbmm.gov.tr/tutanaklar/TUTANAK/TBMM/d01/c001/tbmm01001001.pdf). When I fed the full page to PaddleOCR 3, it read the heading like this:

![Actual 1920 Parliament of Türkiye (TBMM) page 001_p2 crop showing a right-column line spliced between left-column heading lines](opening_hook_crop_en.png)

```text
1. - Reisi Sin Sinob Mebusu Şerif Beyin
seniyc olan Istanbul'umuz ile işgal altinda ve
Meclisi açma nutku
```

The middle line belongs to the right-hand column. Every word of the heading is present, yet they are no longer adjacent. A researcher searching for the exact phrase gets zero matches.

{{< alert "lightbulb" >}}
**Before You Read — 60-Second Key Terms**

- **CER (Character Error Rate):** The ratio of character edits (insertions, deletions, substitutions) needed to match the ground truth. **0% is perfect**; lower is better.
- **WER (Word Error Rate):** The same edit-distance ratio measured at the word level. A single wrong letter invalidates the entire word, so WER is always higher than CER.
- **Folded CER (Diacritic-Folded CER):** CER recomputed after folding Turkish diacritics (`ç/ğ/ı/İ/ö/ş/ü/â`) into ASCII equivalents. The gap against standard CER isolates Turkish-alphabet errors.
- **Layout Penalty (pp):** Full-page CER minus column-cropped CER (in **percentage points**). It quantifies how much accuracy is lost purely to multi-column reading-order errors.
- **Bag-of-Words (BoW) Recall:** Ignores word order completely and asks: *"What share of reference words appear anywhere on the page?"*
- **Macro vs. Micro Average:** *Macro* weights every page equally; *Micro* pools all characters across the corpus (longer pages weigh more).
- **Oracle Layout:** Human-verified band and column boundaries (Mode B), serving as an upper bound for automated layout pipelines.
{{< /alert >}}

## Key Findings (TL;DR)

I processed six pages from the 1920 Grand National Assembly of Türkiye (TBMM) Parliamentary Minutes (*Zabıt Ceridesi*) on a **2 vCPU, 8 GB RAM, GPU-free** machine. Alongside classic OCR engines, I also benchmarked three newer lightweight CPU-native tools (**Marker 2.2.1**, **Indra OCR 1.3.1**, and **OCRia-nano-1.5**) across all six pages in both modes. Surya OCR 0.16.7 completed two full-page runs before timing out.

- **When columns are separated beforehand (Mode B)**, **Marker 2.2.1** (with Markdown syntax stripped) achieved the lowest overall error: **2.89% CER**, **12.86% WER**, **2.42 s/page**, and **843 MB RAM**. In raw Markdown output, however, table formatting on index pages raises its CER to **9.84%**.
- **For zero post-processing and minimal memory**, **Tesseract 5 `tur --psm 6`** remains the strongest classic baseline at **3.33% CER**, 7.70 s/page, and just **139 MB peak RAM** (`--psm 4` reached 14.28% WER).
- **On raw full pages (Mode A)**, **docTR** led at **18.42% CER**, followed closely by **Marker 2.2.1** at **21.55%**. For PaddleOCR 3, the gap between full-page and column-cropped CER reached **63.8 percentage points**.
- **New lightweight CPU engines are dramatically faster:** **Indra OCR 1.3.1** ran at 0.67–1.10 s/page (726 MB RAM) and **OCRia-nano-1.5** at 1.38–2.65 s/page (538 MB RAM). Crucial architectural note: **Marker 2.2.1 uses Indra 1.3.1 under the hood for recognition**, adding Surya 0.24.1 for layout and tables.
- **When Turkish diacritics are folded out**, Marker 2.2.1 led at **2.48% Folded CER**, followed by PaddleOCR 3 at **2.66%**.

## Why benchmark CPU-only open-source OCR for archives?

In archival and institutional digitization, document sensitivity often dictates your infrastructure. When data-protection regulations (such as KVKK) or institutional policies prevent sending page images to external cloud APIs, the practical question comes first: *How good is the text we can extract on our own CPU servers?*

In this CPU / On-Premise OCR benchmark, I tested open-source engines suitable for local deployment. All measurements were run on public-domain documents inside an isolated cloud CPU sandbox, so they do not certify compliance or hardware-specific throughput for any particular institution.

In my earlier post, [TBMM Digital Archive Project: Technical Architecture](/en/blog/tbmm-dijital-arsiv-teknik-mimari/), I covered the full digitization pipeline. Here I zoom in on a single stage: *What text are we actually handing to the search index?* In a Document AI pipeline, a single line pulled from a neighboring column can silently corrupt both full-text search and snippet meaning.

## Why test the same pages in two modes?

I selected the first three pages from the [first](https://www5.tbmm.gov.tr/tutanaklar/TUTANAK/TBMM/d01/c001/tbmm01001001.pdf) and [eighth](https://www5.tbmm.gov.tr/tutanaklar/TUTANAK/TBMM/d01/c001/tbmm01001008.pdf) sessions of the Parliament of Türkiye (TBMM) Term 1, Volume 1 (1920). The six-page sample spans tables of contents, the opening speech, committee lists, and a multi-column debate with signature blocks. Ignoring any embedded PDF text layer, every page was rendered to **300 DPI PNG**.

- **Mode A (Full-Page):** Feed the full page image as-is and save the text in the engine's native output order.
- **Mode B (Column-Cropped):** Divide each page into horizontal bands and crop left/right columns cleanly, run OCR per region, and concatenate in true reading order.

{{< mermaid >}}
flowchart TD
    P["Same 300 DPI page image"] --> A["Mode A: Full page"]
    P --> B["Mode B: Band & column crops"]
    A --> C["Engine's native reading order"]
    B --> D["Separate OCR per region"]
    D --> E["Concatenate in true reading order"]
    C --> F["Evaluate against same Ground Truth"]
    E --> F
{{< /mermaid >}}

### Why splitting a page down the middle is not enough

On page `001_p2` (the opening speech), the section heading *"İNTİHAPLAR"* spans the full width across both columns. Reading the entire left column from top to bottom would jump into the next section before finishing the speech above it.

Instead, you must read the upper left and right columns, then the full-width heading, then the lower left and right columns. In Mode B, the most valuable signal I gave each OCR engine was **where one column ends and the next begins**.

![Mode A (Full Page) vs Mode B (7-Region Band and Column Crops) on TBMM 1920 page 001_p2](mod_b_example_en.png)

{{< alert "circle-info" >}}
Mode A measures the real-world cost of running OCR without an external layout analyzer. Mode B uses human-verified band and column boundaries (oracle layout), establishing an upper bound on achievable gains rather than a production automated-pipeline score.
{{< /alert >}}

## Which CPU OCR engine is fastest and most accurate?

Character Error Rate (CER) divides the edit distance (insertions, deletions, substitutions) by the number of reference characters; Word Error Rate (WER) does the same at the word level. A single misread letter counts as one character error in CER, but ruins the entire word in WER.

The error rates below weight every page equally (macro average). Latency and peak memory reflect Mode B. Tesseract 5 used `tur --psm 3` for full-page Mode A in both rows; `--psm 6` and `--psm 4` apply only to cropped regions.

| Engine & Mode B setting | Mode A CER | Mode B CER | Mode B WER | s/page (B) | Peak RAM |
|---|---:|---:|---:|---:|---:|
| Marker 2.2.1 *(Markdown stripped)* | 21.55% | **2.89%** | **12.86%** | 2.42 | 843 MB |
| Tesseract 5 `tur --psm 6` | 23.61% | 3.33% | 15.12% | 7.70 | **139 MB** |
| PaddleOCR 3 `tr` | 67.73% | 3.89% | 17.62% | 29.24 | 6,105 MB |
| Tesseract 5 `tur --psm 4` | 23.61% | 4.55% | 14.28% | 7.90 | **139 MB** |
| docTR | **18.42%** | 7.97% | 40.23% | 14.56 | 1,671 MB |
| EasyOCR `tr` | 68.31% | 8.06% | 37.82% | 30.99 | 4,550 MB |
| OCRia-nano-1.5 *(LiteParse, clean)* | 43.79% | 10.94% | 26.10% | 2.65 | 538 MB |
| RapidOCR | 70.51% | 11.44% | 47.02% | 5.23 | 1,627 MB |
| Indra OCR 1.3.1 *(clean)* | 33.48% | 13.70% | 17.41% | **1.10** | 726 MB |

*(Note: Because the three newer tools output Markdown, the table shows scores after stripping formatting tokens such as `#`, `**`, and `|`. Raw Mode B CER: Marker **9.84%**, OCRia-nano-1.5 **11.49%**, Indra **14.01%**.)*

Surya OCR 0.16.7 completed only two pages in Mode A, averaging 63.88% CER, 307 s/page, and 6,244 MB peak RAM. Without Mode B measurements, it is excluded from the comparison table.

![Speed vs Pure OCR Accuracy Comparison](chart1_speed_vs_cer_en.png)

**What this chart tells us:**

- **Bottom-left is ideal:** faster inference and lower character error. Bubble size reflects peak RAM usage.
- **New lightweight CPU engines (green)** all stay under 3 s/page and 850 MB RAM. **Marker 2.2.1** (`2.89% · 2.42 s · 843 MB`) and **Tesseract `psm6`** (`3.33% · 7.70 s · 139 MB`) define the Pareto frontier.
- **Indra 1.3.1** is the fastest engine overall (1.10 s/page) and scores `1.2–2.0%` CER on prose pages, but degrades on table-of-contents pages (`001_p1`: 46.1%). **Marker 2.2.1** resolves this by layering Surya 0.24.1 layout and table handling directly on top of Indra.
- **PaddleOCR 3** and **EasyOCR** remain heavy on CPU at 29–31 s/page and 4.5–6.1 GB RAM.

### Which setting wins? It depends on how you average

{{< alert "circle-info" >}}
**What does Tesseract's `--psm` (Page Segmentation Mode) do?** It tells Tesseract how to interpret the layout of the input image:
- **`--psm 3` (Fully automatic — default):** Attempts to segment columns and blocks on its own; used here for **Mode A (Full Page)**.
- **`--psm 4` (Single column of variable text sizes):** Expects a single column with mixed font sizes and line spacing (e.g. headings + body text), preserving word continuity well on cropped columns.
- **`--psm 6` (Single uniform block of text):** Treats the entire crop as one uniform text block, minimizing per-page character errors.
{{< /alert >}}

Whether you weight every page equally (macro) or sum errors across the entire corpus (micro), the top four compare as follows:

| Mode B (Top 4) | Macro CER (per-page mean) | Micro CER (corpus-wide) |
|---|---:|---:|
| Marker 2.2.1 *(Markdown stripped)* | **2.89%** | **1.90%** |
| Tesseract 5 `--psm 6` | 3.33% | 2.70% |
| PaddleOCR 3 `tr` | 3.76% | 2.61% |
| Tesseract 5 `--psm 4` | 4.51% | 2.41% |

If every individual page must stand on its own, look at the first column. If you are estimating total manual proofreading effort across a large collection, the second column is more informative.

## What does the Layout Penalty measure?

Subtracting Mode B CER from Mode A CER isolates the **Reading-Order / Layout Penalty**. For PaddleOCR 3: 67.62% − 3.76% = **63.86 percentage points** (shown rounded to +63.9 pp on the chart).

![Full-Page vs Column-Cropped Layout Penalty](chart2_layout_penalty_en.png)

**What this chart tells us:**

- **PaddleOCR 3, EasyOCR, and RapidOCR** suffer +63.9, +60.3, and +59.1 pp penalties on full pages. Their primary bottleneck is not character recognition—it is interleaving lines across columns.
- **Newer CPU pipelines still pay a layout penalty:** **OCRia-nano-1.5** (+32.8 pp), **Indra 1.3.1** (+19.7 pp), and **Marker 2.2.1** (+18.6 pp) all lose accuracy on raw two-column historical layouts.
- **docTR** shows the smallest gap (+10.6 pp), yet its cropped-column WER remains high at 40.04%. **Tesseract 5** (+19.0 / +20.2 pp) fails mostly on the two table-of-contents (*Münderecat*) pages.

### Were the words actually lost?

When we ignore word order completely and measure **Bag-of-Words word recall**, PaddleOCR 3 scores **80.06%** on full pages and **84.55%** on cropped columns. While CER shifted by 63.86 percentage points, order-agnostic word recall changed by only 4.49 points—confirming that most words were recognized even on the full page.

{{< alert "lightbulb" >}}
Finding which page mentions *"Şerif Beyin"* and accurately quoting the speech heading from that page are two different tasks. Bag-of-words presence may suffice for the first; the second requires knowing which line belongs to which column.
{{< /alert >}}

## What happens if we ignore Turkish diacritics?

A search index can fold `ş` into `s`, `ğ` into `g`, or `ı` into `i`. A scholarly edition of 1920 parliamentary minutes cannot silently drop circumflexes from *"hükûmet"* or *"teşkilât"*.

To separate alphabet errors from general recognition errors, I recomputed **Folded CER** after mapping Turkish diacritics (`ç, ğ, ı, İ, ö, ş, ü, â, î, û`) to ASCII equivalents in both Ground Truth and OCR outputs.

![Turkish Diacritic Error Share and Top Character Confusions](chart3_turkish_diacritics_en.png)

**What this chart tells us:**

- **docTR and RapidOCR** lose **60.1%** and **50.9%** of their total character errors purely to Turkish diacritics (`ı → i`, `ş → s`, `ğ → g`).
- **Marker 2.2.1** posts the lowest Folded CER at **2.48%**, followed closely by **PaddleOCR 3** at **2.66%**. Requiring exact Turkish characters raises their error rates to 2.89% and 3.89%, respectively.
- **Tesseract 5 (`--psm 6`)** attributes only **6.5%** of its errors to Turkish diacritics, with remaining confusions concentrated on historical circumflexes (`î → i`, `û → ü`).

| Mode B | CER | Folded CER | Turkish diacritic share of errors |
|---|---:|---:|---:|
| Marker 2.2.1 *(clean)* | **2.89%** | **2.48%** | 18.1% |
| Tesseract 5 `--psm 6` | 3.33% | 3.19% | 6.5% |
| PaddleOCR 3 `tr` | 3.89% | 2.66% | 39.6% |
| Tesseract 5 `--psm 4` | 4.55% | 4.41% | 7.0% |
| docTR | 7.97% | 3.33% | 60.1% |
| EasyOCR `tr` | 8.06% | 7.21% | 11.3% |
| OCRia-nano-1.5 *(clean)* | 10.94% | 10.34% | 9.7% |
| RapidOCR | 11.44% | 6.53% | 50.9% |
| Indra OCR 1.3.1 *(clean)* | 13.70% | 13.28% | 5.0% |

The first two columns report per-page macro averages, whereas the last column is computed micro-wise across all characters in the corpus—so dividing the first two columns directly will not equal the final percentage.

In production archival systems, the best practice is dual storage: preserve the faithful orthography for display and citation, while indexing a diacritic-folded field alongside it for tolerant search.

## Inspect the same page yourself

Open page `001_p2` in the interactive viewer below and select PaddleOCR 3 in Full-Page mode. Look at the line directly above *"Meclisi açma nutku"*, then switch to Column-Cropped mode and compare.

{{< button href="/demos/tbmm-1920-ocr-karsilastirma.html" target="_blank" >}}Open Interactive 1920 Parliament of Türkiye OCR Diff Viewer{{< /button >}}

## Methodology & Limitations

- **Human-Verified Ground Truth (Gold GT v1.0):** The initial AI-assisted draft was manually verified line-by-line against the 300 DPI scans across all 6 pages (15,385 characters; 13 character edits / 0.08% changed, with zero ranking shifts). Historical spelling and print artifacts were preserved; inter-annotator agreement with a second reader was not measured.
- **Sample size:** Six pages without confidence intervals; findings should not be over-generalized to all historical Turkish prints or Ottoman-script documents.
- **Layout & scaling:** Mode B alters crop dimensions (and Tesseract's `--psm` setting) alongside region boundaries, so not 100% of the Layout Penalty is purely line reordering.
- **Language dictionaries:** The tested RapidOCR PP-OCRv4 mobile ONNX bundle lacks a Turkish model, and docTR's `crnn_vgg16_bn` vocabulary omits `ı`, `ş`, and `ğ`.
- **Marker 2.2.1 and Indra 1.3.1 are not independent recognizers:** `marker-pdf 2.2.1` delegates text recognition directly to `indra-ocr 1.3.1`, using Surya 0.24.1 for layout, tables, and reading order. Their full-page outputs on `001_p2` are byte-identical.
- **Markdown stripping impact:** The exact same Markdown cleaner (`#`, `**`, `|`, and table separators) was applied to all three newer tools. Because Marker renders index pages as `|` tables, raw Mode B CER is **9.84%** versus **2.89%** after cleaning. Leaving `>` unstripped reflects Indra's blockquote artifacts in its CER, though Indra's structural breakdown on index pages remains the main gap either way.
- **Versions & hardware limits:** Because no standalone `ocria-nano-1` PyPI package exists, we tested **OCRia-nano-1.5** (32M params, distributed via LlamaIndex `llamaindex/OCRia-nano` / LiteParse 2.26.0). Datalab's ~8.8B-parameter `chandra-ocr` did not fit in 7.7 GB RAM.
- **Surya OCR:** Only `001_p1` and `001_p2` finished within the CPU budget, and the tested 0.16.7 package does not represent the 0.24.1 layout backend inside Marker 2.2.1.
- **Measurement conditions & uncertainty:** Identical text normalization was applied to references and outputs, without warm-up runs (first-call overhead is included in inference time; model loading is tracked separately). Because a recurring `c → e` confusion (44 times) across the newer engines may stem from the draft GT, the 0.44 pp gap between Marker (2.89%) and Tesseract `psm6` (3.33%) should be read as a directional signal rather than a statistically decisive margin.

## Frequently Asked Questions (FAQ)

### Which open-source OCR should I start with for historical Turkish on CPU?

If you can separate columns and strip Markdown formatting, **Marker 2.2.1** (2.89% CER, 2.42 s/page, 843 MB RAM) delivered the best overall accuracy-to-speed ratio. If you need zero post-processing and minimal memory (139 MB RAM), **Tesseract 5 `tur --psm 6`** (3.33% CER, 7.70 s/page) remains an excellent baseline.

### What if I cannot separate columns beforehand?

On raw full pages, docTR achieved the lowest CER (18.45%), while Tesseract 5 `--psm 3` beat docTR on WER (36.76% vs 47.72%).

### Should I choose `--psm 4` or `--psm 6` in Tesseract 5?

On cropped columns, `--psm 6` won on macro CER (3.33%), while `--psm 4` won on both WER (14.17%) and corpus-wide micro CER (2.41% vs 2.70%).

### Did PaddleOCR 3 fail to read the words on full pages?

No—its order-agnostic Bag-of-Words word recall was 80.06% on full pages (84.55% on cropped columns). The 67.62% full-page CER was caused primarily by cross-column reading-order errors.

### How much do Turkish diacritics affect docTR?

On cropped columns, docTR's CER drops from 7.82% to 3.18% when diacritics are folded, meaning Turkish character distinctions account for 60.1% of its total character errors.

## Part 2: Who finds where the columns end?

In this benchmark, I spotted the *"İNTİHAPLAR"* heading myself and told the system where the upper columns stopped. For an entire archive, the pipeline has to make that decision automatically.

How much of that **+63.9 percentage-point Layout Penalty** can we recover by placing an open-source layout and reading-order engine (**DocLayout-YOLO**, **PP-StructureV3**, or **Docling Heron**) in front of OCR? In Part 2, I return to the exact same six pages without hand-drawn boundaries.

---

*If you are working on on-premise Document AI, historical document processing, or enterprise archival search architectures, feel free to connect on [LinkedIn](https://www.linkedin.com/in/sercantirnavali/).*
