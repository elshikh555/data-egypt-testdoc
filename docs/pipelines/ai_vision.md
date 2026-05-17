# AI Vision Pipeline

The AI Vision Pipeline (`master_ai_pipeline.py`) is designed to extract data from highly complex Arabic statistical bulletins where traditional programmatic extraction fails due to heavily merged cells and unpredictable layouts.

## Architecture

Instead of parsing XML or raw Excel structures, this pipeline "reads" the document visually.

1. **Excel to PDF Rendering:** Uses `win32com` to silently "print" the Excel sheet to a PDF. This ensures the table looks exactly as it does to a human reader, preserving all visual layout hierarchy.
2. **Image Conversion:** Uses `PyMuPDF (fitz)` to render the PDF pages into high-resolution images (2x zoom).
3. **VLM Extraction:** Sends the image via Base64 encoding to the **NVIDIA NIM API**, utilizing the `nvidia/nemotron-nano-12b-v2-vl` Visual Language Model.
4. **Sanitization:** Cleans the AI's Markdown output (stripping stray XML tags like `<bbox>`) and converts it into a structured Pandas DataFrame.

## The VLM Prompt Logic

The secret to this pipeline's success is its highly constrained system prompt (`vlm_prompt.txt`). 

It instructs the AI to:
* Ignore footnotes and document metadata.
* Flatten all multi-level or merged headers into a single header row using underscores (e.g., `Enrolled_Males`).
* Ensure the first column is the primary row identifier.
* Remove commas from numbers and handle empty cells.
* **Return ONLY a valid Markdown table**, ensuring the Python parser never crashes on conversational fluff.
