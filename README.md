# Syntrix AI

**Smarter. Deeper. Always Here.**

A private AI assistant that runs entirely on your own computer. Syntrix AI uses local language models through [Ollama](https://ollama.com), so there are no subscriptions, no API fees and no accounts. It has three specialist modes (automotive engineering, programming and general knowledge), a polished "liquid glass" web interface, saved chats, file attachments and a Settings panel.

![Python](https://img.shields.io/badge/Python-3.14-3776AB?logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-backend-009688?logo=fastapi&logoColor=white)
![Ollama](https://img.shields.io/badge/Ollama-local%20models-000000)
![Runs on CPU](https://img.shields.io/badge/Runs%20on-CPU%20only-6e56cf)

<!-- Add a screenshot of the app here, for example:
![Syntrix AI](docs/screenshot.png)
-->

---

## Table of contents

- [Features](#features)
- [The three modes](#the-three-modes)
- [How it works](#how-it-works)
- [Tech stack](#tech-stack)
- [Getting started](#getting-started)
- [Using Syntrix AI](#using-syntrix-ai)
- [Project structure](#project-structure)
- [API reference](#api-reference)
- [Performance notes](#performance-notes)
- [Privacy](#privacy)
- [Known limitations](#known-limitations)
- [Roadmap](#roadmap)
- [Troubleshooting](#troubleshooting)
- [Author](#author)

---

## Features

- **Fully local AI.** The language models run on your machine through Ollama. No cloud AI service is involved.
- **Three specialist modes.** Each mode uses the model and the knowledge source that suit its job.
- **Retrieval-augmented generation (RAG).** AutoMobile mode looks up answers in a curated Q&A knowledge base before replying.
- **Grounded web search.** General mode searches the web, answers from the results, and lists its sources under the answer.
- **Streaming replies.** Answers appear word by word as the model writes them.
- **Saved chats.** Every conversation is stored in a local SQLite database, with its own memory and its own follow-up context. Your chats are listed in the sidebar.
- **File attachments.** Attach a PDF, text file or code file and ask questions about it.
- **Settings panel.** Choose answer length (Short, Normal or Long), switch web search on or off, switch between dark and light themes, and clear all chats.
- **Collapsible sidebar** that remembers whether you left it open or closed.
- **No front-end framework.** The whole interface is one custom HTML, CSS and JavaScript file.

---

## The three modes

| Mode | Model | Knowledge source | Best for |
| --- | --- | --- | --- |
| **AutoMobile** | `qwen2.5:3b` | Top 3 matches from a ChromaDB knowledge base of automotive Q&A pairs | Diagnostics, repairs, trouble codes, how car systems work |
| **Programming** | `qwen2.5-coder:1.5b` | None (the model alone) | Writing, explaining and debugging code |
| **General** | `qwen2.5:7b` | Live web search (top 4 results), with sources listed | Science, maths, history, technology and everyday questions |

All three modes follow the same pattern: **collect useful context, put it in the prompt, then ask the model.**

---

## How it works

```mermaid
flowchart LR
    UI["Browser UI<br/>static/chat.html"] -->|"POST /chat/stream"| API["FastAPI server<br/>main.py"]
    API <--> DB[("SQLite<br/>syntrix.db")]
    API -->|"Programming"| M1["qwen2.5-coder:1.5b"]
    API -->|"AutoMobile"| RAG["ChromaDB<br/>knowledge base"]
    RAG --> M2["qwen2.5:3b"]
    API -->|"General"| WEB["Web search<br/>(ddgs)"]
    WEB --> M3["qwen2.5:7b"]
```

1. The page sends your message, the chosen mode, your settings and (if present) an attached file to the server.
2. The server gathers context for that mode: knowledge-base matches (AutoMobile), web search results (General), or the attached file's text.
3. It builds the prompt from a system message, the last 10 messages of the chat, and your question, then streams the model's reply back to the page.
4. The reply and the chat are saved to SQLite, so you can reopen the conversation later.

**Design choices worth knowing**

- **Grounding.** In General mode the model is told to base facts only on the search results and to say "the sources do not say" when they do not contain the answer. If the search returns nothing, the reply starts with a visible warning that it comes from the model's memory only.
- **Short keyword searches.** Questions are turned into short keyword queries, with retries on shorter versions, because the free search source often returns nothing for long sentences.
- **Follow-up questions.** General mode remembers the subject of the last standalone question in each chat, so "when was he born?" searches for the right person.
- **File handling.** Uploaded files are read on the server (PDFs with `pypdf`). The text is limited to the first 6,000 characters so it fits in the model's memory, and the page tells you when a file was cut. The file stays attached to its chat, so follow-up questions work.
- **Answer length.** The Short / Normal / Long setting scales the token limit for each mode and adds a matching instruction to the prompt.

---

## Tech stack

| Layer | Technology |
| --- | --- |
| Backend | Python, FastAPI, Uvicorn |
| Language models | Ollama (Qwen 2.5 family) |
| Retrieval | ChromaDB, sentence-transformers (`all-MiniLM-L6-v2`) |
| Web search | `ddgs` (DuckDuckGo, no API key) |
| Chat storage | SQLite (built into Python) |
| File reading | `pypdf`, `python-multipart` |
| Frontend | HTML, CSS and JavaScript in a single file, no framework |

---

## Getting started

### Prerequisites

- **Python 3** (developed on Python 3.14)
- **[Ollama](https://ollama.com/download)** installed and running
- **Git**
- About **16 GB of RAM** is recommended for the 7B model. A GPU is not required.

### 1. Clone the repository

```powershell
git clone https://github.com/odejeprince-cpu/syntrix.ai.git
```

```powershell
cd syntrix.ai
```

### 2. Create and activate a virtual environment

```powershell
python -m venv .venv
```

```powershell
.venv\Scripts\activate
```

On macOS or Linux, activate with `source .venv/bin/activate` instead. Your prompt should now start with `(.venv)`.

### 3. Install the dependencies

```powershell
pip install fastapi uvicorn ollama chromadb sentence-transformers ddgs pypdf python-multipart
```

### 4. Download the language models

```powershell
ollama pull qwen2.5-coder:1.5b
```

```powershell
ollama pull qwen2.5:3b
```

```powershell
ollama pull qwen2.5:7b
```

### 5. Build the knowledge base

This reads `data/amck.json` and builds the ChromaDB index used by AutoMobile mode. Run it from the project root.

```powershell
python rag\build_index.py
```

### 6. Start the server

```powershell
uvicorn main:app --reload
```

Look for a startup line such as `RAG ready: ... automotive Q&A pairs indexed.`, then open **http://127.0.0.1:8000/chat** in your browser. Interactive API documentation is available at **http://127.0.0.1:8000/docs**.

---

## Using Syntrix AI

- **Pick a mode** with the tabs at the top (AutoMobile, Programming or General).
- **Start a new chat** with the **New Chat** button. Past chats are listed in the sidebar. Click one to reopen it, or use the trash icon to delete it.
- **Attach a file** with the paperclip. A chip above the message bar shows the file name. Supported files are PDFs and text or code files such as `.txt`, `.md`, `.py`, `.json` and `.csv` (up to 5 MB).
- **Open Settings** to change the answer length, switch web search on or off for General mode, change the theme, or clear all chats.
- **Close the sidebar** with the icon at the top left when you want more room.

**Tips**

- Programming mode is the fastest mode, so it is a good one to try first.
- Turn web search off in Settings for maths and concept questions to save a few seconds.
- Reply with "continue" when an answer is cut short.

---

## Project structure

```text
syntrix.ai/
├── main.py                # FastAPI server: modes, RAG, web search, uploads, chat storage
├── static/
│   ├── chat.html          # The whole user interface (HTML, CSS, JavaScript)
│   └── img/               # Logos and artwork
├── data/
│   └── amck.json          # Automotive Q&A knowledge base
├── rag/                   # Knowledge-base scripts (merge Q&A batches, build the index)
├── chroma_db/             # Vector index (generated, git-ignored)
├── syntrix.db             # Saved chats (generated, git-ignored)
└── .venv/                 # Virtual environment (git-ignored)
```

---

## API reference

| Method | Route | Description |
| --- | --- | --- |
| `GET` | `/chat` | Serves the web interface |
| `POST` | `/chat/stream` | Sends a message and streams the reply. The chat id is returned in the `X-Chat-Id` response header |
| `POST` | `/chat` | Same as above but waits for the full reply (handy for testing in `/docs`) |
| `POST` | `/api/upload` | Reads a PDF or text file and returns its text (max 5 MB) |
| `GET` | `/api/chats` | Lists saved chats, newest first |
| `GET` | `/api/chats/{id}` | Loads one chat with its messages |
| `DELETE` | `/api/chats/{id}` | Deletes one chat and its files |
| `DELETE` | `/api/chats` | Deletes all chats, messages and files |

**Request body for `/chat/stream`**

```json
{
  "message": "Why do my brakes squeal?",
  "mode": "auto",
  "chat_id": null,
  "length": "normal",
  "use_web": true,
  "attachment_name": null,
  "attachment_text": null
}
```

`mode` is `auto`, `code` or `general`. `length` is `short`, `normal` or `long`.

---

## Performance notes

Syntrix is designed to run on ordinary hardware, so speed depends on your CPU.

- On a CPU-only machine the 7B model produces roughly 3 tokens per second, so General mode is the slowest. The 1.5B Programming model is the fastest.
- Answers about an attached file start more slowly, because the model must read the file first. Expect a delay of up to a minute in General mode.
- The **Long** answer setting is much slower than **Normal**.
- Models stay loaded in memory for 30 minutes after use, so follow-up questions start faster.
- If you have a GPU, Ollama will use it automatically, and everything gets faster.

---

## Privacy

- The AI models run entirely on your machine.
- Your chats and attached files are stored locally in `syntrix.db`, which is excluded from Git.
- The only data that leaves your computer is the short keyword query sent to DuckDuckGo when General mode searches the web. You can turn this off in Settings.

---

## Known limitations

- **Accuracy.** Small local models can make confident mistakes, even with search results. Check important facts against the sources Syntrix lists.
- **AutoMobile answers are only as good as the knowledge base.** The Q&A pairs are general mechanical guidance, not a replacement for a repair manual or a qualified mechanic.
- **Web search is unofficial.** `ddgs` is a free scraper and can return nothing. Syntrix retries and warns you when this happens.
- **Files are truncated.** Only the first 6,000 characters of an attached file are read. Scanned PDFs contain only pictures, so they have no text to read.
- **No image understanding yet.** Screenshots and photos cannot be attached.
- **Narrow windows.** The sidebar is hidden on windows narrower than about 820 px.
- **Settings are per browser.** They are stored in the browser, not on the server.

---

## Roadmap

- [ ] Syntax highlighting and copy buttons for code blocks
- [ ] Rename chats
- [ ] A sidebar that works on narrow windows
- [ ] Larger automotive knowledge base
- [ ] Automatically skip web search for questions that do not need it
- [ ] Image attachments with a local vision model
- [ ] Faster or quantized models for General mode

---

## Troubleshooting

**The page looks old after an update.** Hard refresh the browser with `Ctrl + Shift + R`.

**`No module named ...` when starting the server.** The virtual environment is probably not active. Check that your prompt starts with `(.venv)`, activate it, and install the dependencies again.

**General mode says web search returned no results.** The free search source sometimes fails. Try rephrasing with fewer words, or try again in a moment.

**Not sure which version of the server is running.** Check the startup messages in the terminal. `main.py` prints a build line when it loads.

**AutoMobile mode does not know about new Q&A pairs.** After editing `data/amck.json`, stop the server, run `python rag\build_index.py`, and start the server again.

---

## Author

Built by **Prince** ([@odejeprince-cpu](https://github.com/odejeprince-cpu)).