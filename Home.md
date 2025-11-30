# Gemini-DeepResearch-Archiver Wiki

Welcome to the **Gemini-DeepResearch-Archiver** Wiki!

This project provides a complete local archiving system for Google Gemini's  
**Deep Research** feature — capturing raw network responses via mitmproxy,  
extracting the final Deep Research report, and converting it to  
**Obsidian-ready Markdown with YAML frontmatter**.

This wiki contains detailed guides, examples, and advanced features  
to help you use and extend the archiver effectively.

---

## 📘 What This Project Does

- Captures Gemini Deep Research from network layers (not DOM)
- Extracts the final Deep Research report (not reasoning steps)
- Converts it into clean Markdown with YAML
- Links each report to its chat session and vice versa
- Organizes everything for easy import into Obsidian
- Provides a foundation for future automation (Chrome extension + local service)

---

## 📁 Quick Links

- **[Project on GitHub](https://github.com/oimus1976/Gemini-DeepResearch-Archiver)**
- **[README (English)](https://github.com/oimus1976/Gemini-DeepResearch-Archiver/blob/main/README.md)**
- **[README (Japanese)](https://github.com/oimus1976/Gemini-DeepResearch-Archiver/blob/main/README.ja.md)**

---

## 🚀 Getting Started

### 1. Install Requirements
- Python 3.9–3.12  
- mitmproxy (`pip install mitmproxy`)

### 2. Install Root Certificate
Run:


