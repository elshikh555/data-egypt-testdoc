# Classic Unpivot Pipeline

The Classic Unpivot Pipeline (`unpivot_pipeline_1.py`) is a high-performance programmatic ETL engine. It is designed to handle thousands of rows and sheets quickly, mapping deeply nested Arabic tabular data into standard relational columns.

## Key Features

### 1. Semantic Header Classification
Instead of extracting generic columns like `Header_L1` or `Header_L2`, the pipeline uses a rule-based engine to classify dimensions semantically.
It parses row and column headers and automatically sorts keywords into logical dimensions:
* **`النوع` (Gender):** ذكور, اناث, إناث
* **`القطاع` (Sector):** عام, ازهر, مصريون, وافدون
* **`الفئة` (Category):** طلاب, مدارس, خريجين, كليات

It is "sibling-aware", meaning it accurately determines where a "جملة" (Total) field belongs based on the surrounding data in the column (e.g., if the column holds Gender data, the total is placed under Gender).

### 2. Global Metadata Extraction
The pipeline dynamically hunts for the `تعريف_def` (Definition) sheet in every Excel workbook. It automatically extracts:
* Publication Name (`اسم الإصدار`)
* Publication Type (`نوع الإصدار`)
* Year (`السنة`) 

It appends this global metadata to every row it unpivots, ensuring all data is fully traceable.

### 3. Column Unification Engine
Arabic text can be incredibly varied due to grammatical nuances and keyboard layouts. Before saving the final output, the pipeline normalizes all dimensional columns:
* Stripping English suffixes (e.g., "السنوات Years" -> "السنوات").
* Normalizing Hamza and Alif (`أإآ` -> `ا`).
* Removing Kashida/Tatweel (e.g., `الــدول` -> `الدول`).
* Merging singular/plural variations (`جامعة` -> `جامعات`).

This ensures the final output table is perfectly clean and unified for downstream BI reporting (like ClickHouse/Metabase).
