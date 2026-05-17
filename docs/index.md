# Welcome to Data Egypt Documentation

This documentation site covers the ETL (Extract, Transform, Load) pipelines built for extracting data from complex Arabic statistical bulletins.

## Overview

Statistical bulletins in Egypt are often published in complex Excel formats with merged headers, irregular spacing, and deep hierarchies. To tackle this, we have developed two distinct pipelines:

### 1. The Classic Unpivot Pipeline
A robust Pandas-based script that recursively scans folders, normalizes messy hierarchical headers into specific categories (`النوع`, `القطاع`, `الفئة`), detects variables based on keyword mapping, and outputs a standardized, flat tabular format.

* [Read more about the Classic Pipeline](pipelines/classic.md)

### 2. The AI Vision Pipeline (NVIDIA Nemotron)
For highly complex tables where programmatic parsing fails, we built an AI-first approach. This pipeline prints the Excel sheet as an image and uses a Visual Language Model (VLM) to "read" the table exactly like a human, flattening headers perfectly into Markdown.

* [Read more about the AI Vision Pipeline](pipelines/ai_vision.md)
