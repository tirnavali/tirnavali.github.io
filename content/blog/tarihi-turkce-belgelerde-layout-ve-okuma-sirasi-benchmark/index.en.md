---
title: "Reading Order in Historical Turkish OCR: Same Boxes, Different Results"
slug: "historical-turkish-layout-reading-order-benchmark"
date: 2027-01-02T02:00:00+03:00
description: "On 1920 records of the Parliament of Türkiye (TBMM), six CPU pipelines show how XY-Cut reduced OCR error from 45.35% to 5.23% on the same DocLayout-YOLO boxes."
summary: "An OCR system can recover nearly the same words and produce a very different transcript. Two pages from 1920 show when XY-Cut helps and when it fails."
tags: ["document-ai", "layout-analysis", "reading-order", "doclayout-yolo", "pp-structure", "docling", "xy-cut", "digital-archive"]
categories: ["Document AI"]
series: ["Document AI for Historical Turkish Archives"]
series_order: 2
author: "tirnavali"
showTableOfContents: true
draft: false
---

In [Part 1: Historical Turkish CPU OCR Benchmark](/en/blog/historical-turkish-cpu-ocr-benchmark/), we cropped columns by hand (Mode B). Character error rates fell from **23.49% to 3.33%** for Tesseract and from **67.62% to 3.76%** for PaddleOCR. Who will crop the columns on millions of archival pages?

Imagine jumping to the right column halfway through a speaker’s sentence. You could read every word correctly and still attribute a sentence to the speaker that they never uttered. Is a good box detector enough, or can the choice between a top-to-bottom sort, XY-Cut and the engine’s own reading order reverse the result?

{{< alert "lightbulb" >}}
**Key concepts in 60 seconds**

- **Layout detection:** A detector draws boxes around regions such as paragraphs, headings and lists. It answers “Where?”
- **Reading order:** This determines how the text from individual boxes fits together. It answers “What comes next?”
- **Naive (y, x) / XY-Cut / Native order:** The first sorts top to bottom, breaking ties left to right. XY-Cut recursively splits the page at gaps; native order follows the engine’s block sequence.
- **Layout penalty recovery (%):** How much of the error reduction from manual cropping did automation recover? A negative score means full-page OCR did better.
- **Cross-column trespass:** A body box reaches across the gutter and picks up material from the neighbouring column. A genuine spanning heading is a different case.
- **Kendall’s τ (tau):** This checks whether pairs of blocks appear in reference order. A score of 1 means no inversions among the compared blocks; it says nothing about the text inside each box.
- **Bag-of-words (BoW) recall:** Put the words in a bag and forget their order. Count how many reference words you recovered, including repeated occurrences.
{{< /alert >}}

## Key findings (TL;DR)

> On six pages of 1920 proceedings from the Parliament of Türkiye (TBMM), switching from naive sorting to XY-Cut on the same DocLayout-YOLO boxes reduced the character error rate (CER) from 45.35% to 5.23%. Word recall barely moved, from 89.3% to 89.4%.

- **Lowest error:** DocLayout-YOLO + XY-Cut recovered 90.6% of the manual cropping gain on the original scale and 90.4% on the rerun.
- **Fastest learned detector:** PP-DocLayoutV2 ONNX took 0.85 seconds per page for layout. It registered no column trespasses but did not achieve the lowest CER.
- **XY-Cut did not suit every detector:** PP-StructureV3 and Docling Heron did better in native order. A few pixels around a section heading help explain why.

## What changed when OCR stayed fixed?

I took the first three pages each from the [first sitting](https://www5.tbmm.gov.tr/tutanaklar/TUTANAK/TBMM/d01/c001/tbmm01001001.pdf) and the [eighth sitting](https://www5.tbmm.gov.tr/tutanaklar/TUTANAK/TBMM/d01/c001/tbmm01001008.pdf) of the Grand National Assembly of Türkiye (TBMM). I rendered the records as 300 DPI greyscale PNGs with PyMuPDF. Every engine, including Docling, received images rather than the PDF’s embedded text.

I compared six main configurations across five tools. I cropped each box with 4 px of padding, read it with **Tesseract 5** using `tesseract -l tur --psm 6`, and joined the outputs with newlines in the selected order. Some tools also ran OCR to build boxes or determine their order. The scored transcript always came from Tesseract.

{{< mermaid >}}
flowchart TD
  A["300 DPI PNG"] --> B["Layout detection and filtering"]
  B --> C["Tesseract 5 on each crop"]
  B --> D{"Reading order"}
  D --> E["Naive (y, x)"]
  D --> F["XY-Cut"]
  D --> G["Native order"]
  E --> H["Assemble transcript"]
  F --> H
  G --> H
  C --> H
  H --> I["Normalise and compare with reference"]
{{< /mermaid >}}

**What does this chart tell us?** Recognising the words in a box and deciding when to read that box are separate decisions. Reordering the same boxes lets us examine the second decision.

### Why report two recovery scales?

In Mode A, Tesseract reads the full page without an external layout detector (`--psm 3`). In Mode B, we supply manual column boundaries (`--psm 6`). This “oracle” gets the regions up front, not a perfect transcript.

| Reference | CER | WER | BoW recall |
|---|---:|---:|---:|
| Original · A | 23.49% | 36.76% | 88.4% |
| Original · B | 3.33% | 15.08% | 91.8% |
| Rerun · A | 13.76% | 26.09% | 89.0% |
| Rerun · B | 4.33% | 18.45% | 90.1% |

`Recovery (%) = (CER_A − CER_X) / (CER_A − CER_B) × 100`

X is the pipeline under test. I did not have the original `evaluate.py` script. Repeating the settings yielded different results, especially on the two covers. The language data (this time `tessdata/main`), rendering and normalisation are plausible explanations. I could not isolate the cause.

**R1** preserves the comparison with the original study. **R2** answers the operational question: would I choose this pipeline over full-page OCR under the same conditions? I used the recovery values in the CSVs rather than recomputing them from rounded table entries.

## OCR results for six pipelines

CER measures errors at the character level and WER at the word level. Lower is better for both. I averaged the page scores equally, so a long speech carried no more weight than a short index.

| Pipeline | CER ↓ | WER ↓ | R1 | R2 | BoW ↑ |
|---|---:|---:|---:|---:|---:|
| **DocLayout-YOLO + XY-Cut** | **5.23%** | **15.69%** | 90.6% | 90.4% | 89.4% |
| PP-StructureV3 · native | 9.32% | 20.27% | 70.3% | 47.1% | 89.1% |
| PP-DocLayoutV2 ONNX + XY-Cut | 12.37% | 21.22% | 55.2% | 14.8% | 88.5% |
| Docling Heron · native | 14.54% | 24.06% | 44.4% | −8.3% | 85.4% |
| DocLayout-YOLO + Naive (y, x) | 45.35% | 56.27% | −108.4% | −335.2% | 89.3% |
| LiteParse · block list | 50.14% | 72.06% | −132.2% | −385.8% | 78.9% |

![Share of the manual cropping gain recovered by automated pipelines](chart1_layout_recovery_en.png)

**What does this chart tell us?** Docling’s 14.54% CER beats the original full-page score but trails the rerun. The same transcript therefore earns 44.4% on one scale and −8.3% on the other. Only the baseline changed.

### What happened when only the ordering changed?

The naive sort uses `(round(y1), x1)`. If a box on the right starts just above the next box on the left, it jumps right before finishing the left column. The text can look neatly aligned while breaking up a speech.

Strict XY-Cut looks for gaps of at least 8 px in the box projections. It first tries to separate horizontal bands along the Y axis, then columns along the X axis if needed. It repeats this within each group and falls back to naive sorting where no cut is possible.

| Same boxes | Alternative order: CER | XY-Cut: CER |
|---|---:|---:|
| DocLayout-YOLO | Naive 45.35% | 5.23% |
| PP-DocLayoutV2 | Naive 54.97% | 12.37% |
| PP-StructureV3 | Native 9.32% | 15.67% |
| Docling Heron | Native 14.54% | 17.45% |
| LiteParse | Block list 50.14% | 64.63% |

XY-Cut beat both naive sorts. Replacing the existing order in the other three tools increased error. Two pages illustrate where things went wrong.

{{< button href="/demos/tbmm-1920-layout-karsilastirma.html" target="_blank" >}}Open Interactive Layout & Reading Order Viewer{{< /button >}}

## Two pages, two different errors

### `001_p1`: The error is inside the box

Follow an entry in “Münderecat”, the table of contents. The subject is on the left, dots lead across the line, and a page number sits on the right. The pattern repeats in the other column. To tell which number belongs to which subject, you must first keep each line together.

![Boxes crossing the gutter in the table of contents on 001_p1](overlay_001_p1.png)

**What does this chart tell us?** PP-StructureV3 joined the columns in a single `text` box and Docling in one `document_index` box. YOLO’s error was narrower: its right box reached over to include page numbers from the left column. Once Tesseract read that crop as one block, reordering boxes could no longer separate the lines.

PP-DocLayoutV2 was the only tool to separate this index without a recorded trespass. Yet CER reached 21.8% on the page: XY-Cut split the entry, dot leaders and page number into fragments. I would next test reassembling those lines and looking for a second gutter inside boxes that span both columns.

| Page | Mode B rerun · CER | YOLO + XY-Cut · CER |
|---|---:|---:|
| `001_p1` | 11.58% | 22.37% |
| `001_p2` | 1.71% | 1.60% |
| `001_p3` | 1.20% | 0.88% |
| `008_p1` | 4.95% | 3.48% |
| `008_p2` | 4.10% | 1.97% |
| `008_p3` | 2.45% | 1.09% |

On the other five pages, YOLO + XY-Cut achieved roughly 0.9–3.5% CER and beat the rerun of Mode B every time. That includes the other cover, `008_p1`. The gap on `001_p1` was large enough to give Mode B the better six-page mean. I kept the difficult page in the average.

### `001_p2`: The error falls between boxes at İNTİHAPLAR

Here, reading the left column all the way down would also be wrong. Finish the left and right columns above the heading, read **İNTİHAPLAR**, then restart on the left below it. YOLO, PP-StructureV3 and Docling all correctly isolated the heading.

![The İNTİHAPLAR heading spanning both columns on 001_p2](overlay_001_p2.png)

**What does this chart tell us?** A few pixels of overlap between adjacent PP and Docling boxes erased the gap strict XY-Cut needed. It fell back to naive order. YOLO’s tighter boxes left enough space to separate the bands above and below the heading.

On this page, YOLO scored 43.61% CER with naive sorting and 1.60% with XY-Cut. Switching from native order to XY-Cut raised error from 2.27% to 19.66% for PP-StructureV3 and from 1.74% to 19.21% for Docling. An overlap-tolerant XY-Cut is worth testing, but I did not evaluate it here.

## Was text missing or out of order?

| Pipeline | Trespasses | Mean τ | Inversions |
|---|---:|---:|---:|
| YOLO + XY-Cut | 1/103 | 1.000 | 0 |
| YOLO + Naive | 1/103 | 0.827 | 75 |
| PP-StructureV3 | 1/89 | 0.967 | 1 |
| PP-DocLayoutV2 + XY-Cut | 0 | 0.946 | 37 |
| Docling Heron | 1/93 | 0.965 | 2 |
| LiteParse | 13 | 0.881 | 98 |

![Box quality, cross-column trespasses and block ordering](chart2_bbox_quality_en.png)

**What does this chart tell us?** YOLO’s boxes stayed the same, so its trespass count did too. Yet naive sorting reversed 75 block pairs. A perfect τ of 1.000 with XY-Cut still misses the page numbers that slipped inside the wrong index box.

Docling had τ = 0.965 but the lowest BoW recall among the learned detectors at 85.4%. On `001_p3` and `008_p2`, some lines fell outside the boxes or broke into fragments small enough to be filtered out. I would check for missing lines first. BoW alone cannot establish the cause: a misrecognised word also fails to match.

## CPU cost: What does time per page include?

I used no GPU. The machine had 2 vCPUs and roughly 8 GB of RAM (7.7 GB in the supplementary run, 7 GB in the main report). In the main experiment, I ran each engine in a separate Python 3.11 environment and sampled resident process memory (RSS) every 50 ms.

| Tool | Layout time (s/page) | Peak RSS (MB) |
|---|---:|---:|
| PP-DocLayoutV2 ONNX | 0.85 | 497 |
| Docling Heron | 1.27 | 1,227 |
| LiteParse (includes internal OCR) | 1.63 | 241 |
| DocLayout-YOLO (both orders) | 1.65 | 796 |
| PP-StructureV3 | 3.62 | 6,922 |

![CPU layout time versus character error rate](chart3_layout_speed_vs_cer_en.png)

**What does this chart tell us?** PP-DocLayoutV2 leads on layout speed, while YOLO + XY-Cut leads on CER. Both YOLO runs pay the same detection cost. Choosing the wrong order can wipe out the benefit of that work.

The 3.62 seconds for PP-StructureV3 cover only `PP-DocLayout_plus-L`. Native ordering also runs PP-OCRv5, bringing the tool’s end-to-end time to **55.97 s/page**. Its memory figure includes those models. Docling took 1.27 seconds for the `layout` stage and 13.77 seconds for the whole tool. The shared Tesseract crop pass was not timed separately, so I would not extrapolate total archive processing time from this table.

### Why treat LiteParse and Surya differently?

**LlamaIndex LiteParse 2.26.0** builds blocks by applying rules to the words from its own Tesseract pass. I used the block list because it supplied no separate reading order. The run recorded 13 trespasses and 58 nested or duplicate box pairs. The learned layout model belongs to LlamaParse, a closed cloud service. I did not evaluate LlamaParse in this local-only experiment.

**Datalab Surya 0.24.1** does not offer a separate lightweight layout detector. In this setup a vision-language model (VLM) generated JSON through `llama.cpp`. Processing `001_p1` took about 170 seconds. The JSON array never closed and the parser returned 0 boxes. I did not run Marker 2.2.1 separately because it uses the same backend. This was impractical on this CPU setup, not a CER score. It warrants a rerun on a GPU with vLLM and per-page retries.

## Method and limitations

### Models and versions

- **DocLayout-YOLO:** `doclayout_yolo_docstructbench_imgsz1024.pt`, `imgsz=1024`, `conf=0.2`.
- **PP-StructureV3:** PaddleOCR 3.x, `paddlepaddle==3.0.0`, `PP-DocLayout_plus-L`, `PP-OCRv5_server_det` and `latin_PP-OCRv5_mobile_rec`. Order came from `parsing_res_list`. Table, formula, seal and chart modules were off. I did not independently verify the `lang='tr'` output.
- **PP-DocLayoutV2:** ONNX, `rapid-layout 1.2.1`. Model loading took 5.9 seconds.
- **Docling:** `docling 2.159.2`, `docling-ibm-models 4.0.6`, `docling-project/docling-layout-heron@main` (not Heron-101). I used `iterate_items()` order, Turkish Tesseract CLI and `force_full_page_ocr=True`, with table structure disabled.

### Which evaluation choices mattered?

- **Reference text:** The sample spans six pages from two sittings. The draft ground truth (`gt_draft`) assumes one possible order for the index. I did not test for statistical significance.
- **Text scoring:** I normalised Unicode to NFC, rejoined words hyphenated at line breaks and collapsed whitespace. I used Levenshtein distance for CER and WER. For BoW, I divided the size of the word multiset intersection by the reference word count.
- **Main-run filtering:** I removed page numbers, numeric labels, images, formulae, seals, charts, boxes below the 15 × 10 px threshold and boxes more than 90% contained in a larger box. I kept text, headings, lists, captions and page headers. I retained YOLO’s `abandon` class because the reference includes lines such as `DEVRE : I`. Removing it hurt performance. I assessed that choice on these same pages, so it needs independent validation.
- **Duplicates:** After filtering in the main run, no same-page pair had IoU > 0.5. The supplementary run excluded images, figures and lines and used an 80% containment threshold.
- **Trespass:** In the main run, a body box had to cross the gutter by more than 5% of page width on each side and overlap a full-width region by less than 50%. The supplementary run required more than 30% vertical overlap with a reference column and more than 50 px of spill on each side.
- **Kendall’s τ:** In the main run I located the first 80 characters of blocks at least 8 characters long in the reference with `partial_ratio_alignment` (score ≥ 60). The supplementary run used manual region → y → x order. I therefore avoid ranking tools across runs by small differences in τ or trespasses.

## Frequently asked questions (FAQ)

### Which pipeline would I try first for two-column proceedings?

I would start with DocLayout-YOLO + XY-Cut. I would sample body pages, covers and indexes from my own collection and report errors separately for each type.

### Does order matter if I only search for keywords?

A single keyword can still match a scrambled transcript. If you quote a speech or supply context to a RAG system, you also need to check which sentences surround the match.

### How can automatic crops beat manual ones?

Manual boundaries identify columns. A smaller paragraph crop may fit Tesseract’s single-block assumption better than a whole column. I did not test that explanation separately.

### Does negative recovery mean OCR read no words?

No. It means character error exceeded the selected full-page baseline. Correctly recognised words can still appear in the wrong place.

### How would I handle indexes in an automated workflow?

I would first check whether each entry stays on the same line as its page number. If that link breaks, I would route the region to table structure recognition or human review.

## A question for archive teams

What most often disrupts reading order in your collection: boxes that cross the gutter or headings that interrupt columns? If you have tried a solution on a similar page, I’d be glad to [hear about it on LinkedIn](https://www.linkedin.com/in/sercantirnavali/).
