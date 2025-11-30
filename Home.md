# Gemini-DeepResearch-Archiver Wiki

English | [日本語 (Japanese)](Home-(日本語))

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
```
mitmproxy
```
Then open:
```
http://mitm.it
```
Install the certificate for your OS and browser.

### 3. Start Capture
```
setup/start_capture.bat
```
This will:
- Start mitmproxy  
- Automatically open Google Gemini  
- Save all traffic into `captured_data/`

### 4. Generate Markdown
```
python dr_chat_batch_parse.py
```
This produces:
- `dr_output/` (Deep Research notes)
- `chat_output/` (Chat session notes)

---

## 🔧 Project Structure Overview
```
Gemini-DeepResearch-Archiver/
├ addon_raw_logger.py
├ dr_chat_batch_parse.py
├ captured_data/
├ dr_output/
├ chat_output/
├ setup/
├ example/
├ docs/
├ LICENSE
└ README.md
```

---

## 💡 Advanced Topics (Coming Soon)

- Full automation:
  - Chrome/Edge extension
  - Local control server
  - Automatic start/stop for mitmproxy
- Extracting chat messages
- Exporting for RAG systems (JSON/chunks)
- Obsidian autosync integration
- GitHub Actions integration
- PyPI distribution

---

## 🤝 Contributing

Contributions are welcome!  
Please open an Issue or Pull Request if you’d like to help improve the project.

---

## 📄 License

This project is licensed under the **MIT License**.
See the LICENSE file for details.

