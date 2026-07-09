# Resume-Suggestion-and-Ats-detection 🎯

> AI-powered resume suggestion and ATS detection system that evaluates your resume against industry-standard criteria and provides actionable suggestions to optimize your shortlisting chances.

[![Python](https://img.shields.io/badge/Python-3.10+-blue)](https://python.org)
[![Gemini](https://img.shields.io/badge/Gemini-2.5%20Flash-orange)](https://ai.google.dev)
[![Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](https://opensource.org/licenses/MIT)

## Features
- 📄 Parse PDF and DOCX resumes
- 🤖 AI analysis via Google Gemini 2.5 Flash
- 📊 ATS score (0–100) with 5-category breakdown
- 🔍 Keyword gap analysis (vs job description)
- 💡 Section-by-section fix suggestions
- ⚡ Quick wins list for immediate improvements
- 🌐 Remote CLI access via IP:port (nc / telnet)
- 📁 Export JSON + TXT report

## Quick Start

### Run in Google Colab (recommended)
1. Open the notebook in Colab
2. Set runtime to GPU (optional but faster)
3. Run all cells
4. Enter your Gemini API key when prompted
5. Upload your resume

### Connect Remotely
After running Cell 8, connect from any terminal:
```bash
nc <colab_ip_printed> 7070
# or
telnet <colab_ip_printed> 7070
```

## Requirements
google-generativeai
pymupdf
python-docx
rich

## How It Works
Resume (PDF/DOCX)
↓
Text Extraction (PyMuPDF / python-docx)
↓
Structured Prompt Engineering
↓
Gemini 2.5 Flash API Call
↓
JSON Response Parsing
↓
Rich CLI Report Display
↓
Export (JSON + TXT)

## ATS Score Breakdown
| Category | Max Score | What It Checks |
| :--- | :--- | :--- |
| Formatting | 20 | Clean structure, no tables/images |
| Keywords | 25 | Role-relevant terms present |
| Experience | 20 | Quantified achievements, action verbs |
| Skills | 20 | Technical + soft skills section |
| Education | 15 | Degree, institution, year |

## Output
- **Terminal**: Rich-formatted color report
- **JSON**: Full structured analysis at `/content/ats_report_<timestamp>.json`
- **TXT**: Plain text summary at `/content/ats_report_<timestamp>.txt`

## Get a Gemini API Key
1. Go to https://aistudio.google.com/app/apikey
2. Click "Create API Key"
3. Copy and paste when prompted by the tool

## Project Structure
```text
Resume-Suggestion-and-Ats-detection/
├── ats.ipynb                # Main Colab notebook
├── README.md                # This file
├── LICENSE                  # MIT License
├── requirements.txt         # Standalone dependencies file
├── project_report.pdf       # Standalone 5-page project report
└── test.pdf                 # Sample resume for testing
```
