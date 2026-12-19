---
title: "TBMM Digital Archive Project: Technical Architecture"
description: "Technical architecture behind digitizing and indexing millions of Turkish parliamentary archival records using .NET Core, PostgreSQL, Apache Solr, RabbitMQ, and Tesseract OCR."
date: 2026-05-20
tags: ["digital-archive", "tbmm", "net-core", "solr"]
categories: ["Archive Management"]
author: "tirnavali"
---

## Project Overview

This post outlines the technical architecture used to digitize and make accessible millions of historical documents from the Grand National Assembly of Turkey (TBMM) parliamentary archive.

## Architecture Components

### Backend

- **.NET Core** — Core application framework
- **PostgreSQL** — Relational database
- **Apache Solr** — Full-text search engine
- **RabbitMQ** — Asynchronous message queue

### Digitization Pipeline

```mermaid
graph LR
    A[Scanning] --> B[OCR Processing]
    B --> C[Metadata Extraction]
    C --> D[Solr Indexing]
    D --> E[User Interface]
```

### OCR Pipeline

Custom OCR workflow tailored for Ottoman Turkish and modern Turkish documents:

1. Scanned image preprocessing (noise removal, thresholding)
2. Integration of custom language models into the Tesseract OCR engine
3. Output quality control and manual correction interface

### Search Architecture

Customized Apache Solr schema:

- **Multilingual analysis:** Text processing chains for Turkish and Ottoman Turkish
- **Faceting:** Document type, date range, language
- **Fuzzy matching:** Handling character variations in Ottoman Turkish

## Lessons Learned

1. An asynchronous architecture is essential for large-scale document processing
2. Solr tuning is critical for query performance
3. A human-in-the-loop workflow is necessary for OCR quality assurance

For more information about the project, see the [Anadolu Agency article](https://www.aa.com.tr/tr/gundem/turkiyenin-parlamento-tarihi-dijital-arsive-aktariliyor/3403354).
