# 🎥 AI Video Assistant

An AI-powered video analysis tool that transcribes YouTube videos or local video files, generates summaries, extracts key insights, and lets you **chat with the content** using Retrieval-Augmented Generation (RAG).

---

## ✨ Features

- 🔗 **YouTube & Local File Support** — paste a YouTube URL or provide a local video/audio file path
- 🎙️ **Automatic Transcription** — powered by OpenAI Whisper (supports English, Hindi, Hinglish)
- 📝 **AI Summarization** — concise summary of the entire video
- ✅ **Action Items Extraction** — automatically identifies tasks and next steps
- 🏛️ **Key Decisions** — highlights important decisions made in the video
- ❓ **Open Questions** — surfaces unresolved questions from the discussion
- 💬 **RAG-powered Q&A** — chat with the transcript using natural language
- 🖥️ **Two Interfaces** — CLI (`main.py`) and Web UI (`app.py` via Streamlit)

---

## 🏗️ Project Architecture

```
AI-Video-Assistant/
├── app.py                        ← Streamlit web UI
├── main.py                       ← CLI entry point
├── requirements.txt              ← Python dependencies
├── .env                          ← API keys (create this yourself)
├── utils/
│   └── audio_processor.py        ← Download + chunk audio (yt-dlp + FFmpeg)
└── core/
    ├── transcriber.py            ← Speech → Text (Whisper)
    ├── summarizer.py             ← LLM summarization + title generation
    ├── extractor.py              ← Action items, decisions, questions
    └── rag_engine.py             ← Vector store + Q&A chain (LangChain + FAISS)
```

### Pipeline Flow

```
YouTube URL / Local File
        ↓
  Audio Processing        ← yt-dlp downloads, FFmpeg splits into chunks
        ↓
   Transcription          ← Whisper converts speech to text
        ↓
  LLM Processing          ← Title, Summary, Action Items, Decisions, Questions
        ↓
   RAG Chain Built        ← Transcript embedded into FAISS vector store
        ↓
  Interactive Q&A         ← Ask anything about the video
```

---

## 🛠️ Tech Stack

| Component | Technology |
|---|---|
| Web UI | Streamlit |
| Speech-to-Text | OpenAI Whisper |
| LLM | OpenAI GPT / Groq |
| RAG Framework | LangChain |
| Vector Store | FAISS |
| Audio Download | yt-dlp |
| Audio Processing | FFmpeg + pydub |
| Environment | Python 3.12 |

---

## ⚙️ Setup & Installation

### Prerequisites

- Python 3.12 (recommended)
- [FFmpeg](https://www.gyan.dev/ffmpeg/builds/) installed and added to PATH
- OpenAI or Groq API key

### Step 1 — Clone the repository

```bash
git clone https://github.com/AkarshVyas/AI-Video-Assistant-.git
cd AI-Video-Assistant-
```

### Step 2 — Create a virtual environment

**Using Conda (recommended):**
```bash
conda create -n video-agent python=3.12
conda activate video-agent
```

**Using venv:**
```bash
python -m venv .venv
.venv\Scripts\activate      # Windows
source .venv/bin/activate   # Mac/Linux
```

### Step 3 — Install dependencies

```bash
pip install -r requirements.txt
```

### Step 4 — Install FFmpeg

Download from: https://www.gyan.dev/ffmpeg/builds/

- Extract the zip and add the `bin` folder to your system PATH
- Verify installation: `ffmpeg -version`

### Step 5 — Configure API keys

Create a `.env` file in the project root:

```env
OPENAI_API_KEY=your_openai_api_key_here
GROQ_API_KEY=your_groq_api_key_here
```

> ⚠️ Never commit your `.env` file to GitHub. It is already listed in `.gitignore`.

---

## 🚀 Usage

### Web UI (Streamlit)

```bash
streamlit run app.py
```

Then open your browser at `http://localhost:8501`

1. Paste a YouTube URL or local file path in the sidebar
2. Select language (English / Hinglish)
3. Click **Analyse**
4. View summary, action items, decisions, and questions
5. Use the chat interface to ask anything about the video

### CLI

```bash
python main.py
```

Follow the prompts:
```
Enter YouTube URL or local file path: https://youtu.be/...
Language (english/hinglish): english
```

After processing, enter the interactive Q&A loop. Type `exit` to quit.

---

## 📋 Supported Languages

| Language | Code to enter |
|---|---|
| English | `english` |
| Hindi / Hinglish | `hinglish` |

---

## ⚠️ Known Limitations

- Transcription runs on **CPU by default** — slower for long videos. A GPU significantly speeds this up.
- FAISS vector store is **in-memory** — restarting the app clears it.
- Very long videos (2+ hours) may hit LLM token limits during summarization.
- Requires FFmpeg installed separately — not bundled with the package.

---

## 🔧 Troubleshooting

| Error | Fix |
|---|---|
| `ffprobe and ffmpeg not found` | Add FFmpeg `bin` folder to system PATH and restart terminal |
| `No module named 'audioop'` | You're on Python 3.13+. Downgrade to Python 3.12 |
| `No module named 'pyaudioop'` | Same as above — use Python 3.12 |
| `streamlit: command not found` | Run `pip install streamlit` |
| Whisper model downloading slowly | First run downloads the model (~461MB for `small`). Subsequent runs are instant |

---

## 📄 License

This project is open source and available under the [MIT License](LICENSE).

---

## 🙏 Acknowledgements

- [OpenAI Whisper](https://github.com/openai/whisper) — speech recognition
- [LangChain](https://github.com/langchain-ai/langchain) — LLM framework
- [yt-dlp](https://github.com/yt-dlp/yt-dlp) — YouTube audio extraction
- [Streamlit](https://streamlit.io/) — web UI framework
- [FAISS](https://github.com/facebookresearch/faiss) — vector similarity search
