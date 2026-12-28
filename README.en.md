# Project: 60 Corporate AI Tools, Researched and Cleaned

**Said Salazar** · Web research, data entry and spreadsheet cleaning · Remote (UTC-5)
[LinkedIn](https://www.linkedin.com/in/saidsalazar) · [giosalma@hotmail.com](mailto:giosalma@hotmail.com) · [My profile](https://github.com/giosalma) · 🇪🇸 [Leer en español](./README.md)

> **Practice project, not a real client.** The database is my own research on real products. The 24 "raw" records are simulated. The workbook is in Spanish.

📥 **[Download the Excel file](./Analisis_Herramientas_IA_Productividad_Corporativa_2026.xlsx)**

![Executive summary of the catalog](./img/Analisis_IA_Resumen_Ejecutivo.png)

## Challenge

Comparing AI tools for a company often ends in a spreadsheet with mixed price units, duplicates, broken links and unsourced data. You can't filter it or trust its averages.

## What I did

1. **Researched 60 tools** in 9 categories: price, free plan, integrations and security certifications, each with a source link.
2. **Structured them in 16 columns** with dropdown lists, filters and frozen headers. Every price shows its unit (user, account, capacity or usage) and the date it was checked.
3. **Cleaned 24 simulated records:** 22 with errors and 2 controls. The log shows what was wrong, the fix and the rule applied.
4. **Documented** the data dictionary, the rules and the missing data.

## Results

- **Average price of $21.06 per user/month** across the 39 tools that charge per user. Mixing all units would give $29.05, a misleading figure.
- **29 of 60 tools (48%) are freemium**, and 8 only give prices by quote.
- **All 60 document SOC 2**, but 49 state it is Type II. The type is what buyers should ask about.
- **22 records corrected**, including 3 duplicates and 9 invalid prices.

## Before and after

| Field | Raw | Clean |
| :--- | :--- | :--- |
| Price | `$ 40 usd /mes` | `40.00` |
| Price | `1800` | `18.00` |
| Date | `2026/22/12` | `2026-12-22` |
| Vendor | `aNtHrOpIc` | `Anthropic` |
| URL | `htp://grammarly.com/compliance` | `https://www.grammarly.com/compliance` |

![Cleaning log with color-coded errors](./img/Analisis_IA_Datos_Crudos.png)

**Tools:** Microsoft Excel (`COUNTIFS`, `AVERAGEIFS`, `SUMPRODUCT`, `SEARCH`, data validation, charts) and web research.

## Limits

- Prices reflect the entry corporate tier checked on December 22 and 23, 2026, and may vary by segment (academic, nonprofit, enterprise), volume, or billing cycle (monthly vs. annual). Always confirm with the vendor before purchasing.
- Older references for Tabnine and Akkio come from third parties and are flagged in the workbook.
- The `Datos Crudos y Limpieza` tab (24 rows) is a simulated sample illustrating cleaning rules, not the raw input for the 60 real tools.


---

**Have a messy spreadsheet or a market to research?** Email me at [giosalma@hotmail.com](mailto:giosalma@hotmail.com) and tell me what you need.
