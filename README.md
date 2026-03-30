# ⚠️ Deprecated Project — Book Translation Tool (Legacy Version)

This repository contains an **earlier implementation** of a PDF translation tool using Large Language Models (LLMs).

👉 **New and improved version available here:**  
[Agentic Literary Translation Pipeline](https://github.com/luca-dalessandro/gemini-book-translator-2.0)

---

## Why this project is deprecated

This project was an initial exploration of LLM-based translation.

The new version introduces a significantly more advanced approach:

- modular architecture
- agentic workflow (analysis → translation)
- stylistic modeling (idiolect detection)
- glossary-driven consistency
- rolling context for long-form coherence

> This repository is kept for historical and educational purposes.

---

## Context

This project was developed as an early-stage attempt to solve document translation using LLMs.

It focuses on:
- page-by-page translation
- prompt-based control
- basic context preservation (previous page)

While effective, this approach revealed key limitations:
- weak long-range coherence
- no control over style or terminology
- limited scalability

These limitations led to a complete redesign of the system in a newer project.

---

## Comparison with New Version

| Aspect | This Project (Legacy) | New Pipeline |
|------|----------------------|-------------|
| Architecture | Single script | Modular system |
| Workflow | Prompt-based | Agentic pipeline |
| Context | Previous page | Rolling multi-chapter context |
| NLP Features | None | Style + glossary extraction |
| Output Control | Limited | High (structured + guided) |

---

## Overview

A Python tool to translate PDF documents page-by-page using Google Gemini, maintaining basic translation context.

---

## Features

- **Intelligent Translation**  
  Uses **Google Gemini** for high-quality translations

- **Context Preservation**  
  Feeds the previous page translation into the next request

- **Structured Output**  
  Saves results in **JSON Lines (`.jsonl`)** format

- **Advanced Error Handling**  
  Handles API errors and rate limits with retry logic

- **Detailed Logging**  
  Provides timestamped logs for debugging and monitoring

---

## Installation and Configuration

### 1. Clone the repository

```bash
git clone https://github.com/<your-username>/book-translation-tool.git
cd book-translation-tool
````

### 2. Create a virtual environment (recommended)

**macOS / Linux**

```bash
python3 -m venv .venv
source .venv/bin/activate
```

**Windows**

```bash
python -m venv .venv
.\\.venv\\Scripts\\activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Configure API Key

```bash
cp .env.example .env
```

Edit `.env`:

```env
API_KEY=\"your_gemini_api_key\"
```

Get your key from: [Google AI Studio - API keys](https://aistudio.google.com/app/api-keys)

---

## Usage

1. Place your PDF file (e.g., `book.pdf`) in the root folder
2. Create or select a prompt file (`prompt.txt`)
3. Run the script:

```bash
python bookTranslation.py
```

4. Provide input/output paths when prompted

The script will process the document page by page.

---

## Output Format

The output `.jsonl` file contains one object per page.

### Successful page

```json
{
   "page_number": 1,
   "status": "success",
   "original_text_preview": "In principio era il Verbo...",
   "translated_text": "In the beginning was the Word...",
   "error_message": null
}
```

### Failed page

```json
{
   "page_number": 2,
   "status": "error",
   "original_text_preview": "This page was empty or unreadable...",
   "translated_text": null,
   "error_message": "Page did not contain any extractable text."
}
```

---

## Contributing

Contributions are welcome.

Feel free to:

* open issues
* suggest improvements
* submit pull requests

---

## License

MIT License — see `LICENSE` file for details.

---

## Author

**Luca D'Alessandro**
Mathematical Sciences for AI — Sapienza University of Rome

* GitHub: [https://github.com/luca-dalessandro](https://github.com/luca-dalessandro)
* LinkedIn: [https://www.linkedin.com/in/luca-d-alessandro-904o13d4/](https://www.linkedin.com/in/luca-d-alessandro-904o13d4/)

---

<p align=\"center\">
  This project represents the first step in a broader exploration of LLM-based systems.
</p>
