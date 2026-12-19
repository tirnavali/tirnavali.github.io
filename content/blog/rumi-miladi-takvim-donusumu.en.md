---
title: "The Nuances of Converting Ottoman Rumi Calendar Dates to Gregorian"
description: "Challenges and solutions for converting Ottoman Rumi (fiscal) calendar dates to the Gregorian calendar using the open-source Tirnavali.Converter.BasicRumiToGregorian C# library."
date: 2026-06-01
tags: ["csharp", "ottoman", "calendar", "library"]
categories: ["Software"]
series: ["Tirnavali.Converter"]
author: "tirnavali"
---

## The Problem

Dates in Ottoman archival records are commonly recorded using the Rumi (fiscal) calendar. Converting these dates accurately to the Gregorian calendar is a frequent requirement in historical document processing systems.

## What Is the Rumi Calendar?

The Rumi calendar is a Julian-based calendar adopted by the Ottoman Empire in 1839 for financial and administrative records. Compared to the Gregorian calendar, it involves:

- A fixed 13-day offset (12 days before 1900)
- Differences in month names and calendar structure

## Solution: Tirnavali.Converter.BasicRumiToGregorian

This open-source C# library provides a lightweight converter for Rumi-to-Gregorian dates:

```csharp
using Tirnavali.Converter;

// Convert a Rumi date to Gregorian
var rumiDate = new RumiDate(1341, RumiMonth.Mart, 15);
DateTime gregorianDate = RumiToGregorian.Convert(rumiDate);
// Result: March 15, 1925
```

## Key Challenges

### 1. Leap Year Calculation

The Rumi and Gregorian calendars follow different leap year rules. While 1900 was not a leap year in the Gregorian calendar, the Rumi calendar has special historical rules.

### 2. Start of the Year

The Rumi year begins on March 1, which affects year-number conversion for January and February dates.

### 3. Historical Validation

Some Rumi dates may be historically invalid (for instance, during transition periods when calendar reforms took place).

## Use Cases

- Archival document digitization
- Ottoman text processing
- Historical data analysis

[NuGet package →](https://www.nuget.org/) | [GitHub →](https://github.com/tirnavali/Tirnavali.Converter.BasicRumiToGregorian)
