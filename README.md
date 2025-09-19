# PDF Parser - Structured Content Extraction Tool

A Python tool that extracts structured content from PDF files and converts it into hierarchical JSON format, preserving document organization and identifying different content types.

## Features

- **Hierarchical Structure Preservation**: Maintains document sections, sub-sections, and page organization
- **Multi-Type Content Detection**: Identifies paragraphs, tables, charts, footers, and axis labels
- **Advanced Chart Detection**: Uses both text-based and image-based detection methods
- **Intelligent Section Parsing**: Recognizes section hierarchies with arrow separators (→) and other patterns
- **Robust Noise Filtering**: Filters out disclaimers, page numbers, and other document noise
- **Metadata Extraction**: Captures document title, creation date, and other metadata
- **Comprehensive Table Extraction**: Preserves table structure and data

## Installation

### Prerequisites

- Python 3.7 or higher
- pip package manager

### Install Dependencies
```bash
pip install -r requirements.txt 
```
Or install packages individually:
```bash
pip install pdfplumber>=0.11.0 PyMuPDF>=1.26.0 pandas>=2.0.0
```
### Usage

# Command Line Interface
```bash
python pdf_parser.py <input_pdf> <output_json> [options]
```
### Parameters
input_pdf: Path to the input PDF file
output_json: Path where the JSON output will be saved

### Content Types

paragraph: Regular text content with section hierarchy
table: Structured tabular data with preserved formatting
chart: Detected charts and graphs (text-based or image-based)
footer: Document footers, disclaimers, and page numbers
axis_label: Numeric labels typically found in charts

### Technical Details

# Chart Detection Methods

Text-based Detection: Searches for keywords like "Chart", "Graph", "Performance", "NAV Movement"

Image-based Detection: Uses PyMuPDF to detect embedded images and graphics

# Section Hierarchy Recognition
Detects ALL CAPS section headers

Recognizes arrow separators (→) for sub-sections

Identifies numbered sections (1., 2., etc.)

Maintains context across pages

# Noise Filtering
Automatically filters out:

Standard disclaimers

Page numbers and footers

Repetitive legal text

Chart axis numbers when appropriate

# Error Handling
The parser includes robust error handling for:

Malformed PDF files

Missing dependencies

File permission issues

Memory limitations with large files

# Performance Considerations
Memory usage scales with document size

Complex documents with many images may take longer to process

Large tables are preserved in full detail
