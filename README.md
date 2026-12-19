# Tackelo AI

**Tackelo AI** is a real-time interview copilot that listens strictly to **incoming interviewer audio** (from Zoom, Microsoft Teams, Google Meet, Octo / Welocity AI, or any browser/desktop call), detects the question type automatically, and streams grounded, first-person spoken answers or single-column Python 3 solutions tailored to your **Candidate Resume**, **Job Description (JD)**, and **Prepared Q&A (RAG)** documents.

---

## Key Features

- **Incoming-Only Audio Capture (Laptop Mic Disabled)**:
  - **System / Meeting Audio**: Captures tab or system audio via `getDisplayMedia` for any browser or desktop call (Zoom, Teams, Google Meet, Octo Welocity AI, Karat, HireVue, etc.).
  - **Virtual Loopback Mode**: Supports Stereo Mix, VB-Audio Virtual Cable, and BlackHole while explicitly blocking physical laptop microphones so your own voice and room noise are never transcribed.
  - **Instant "Answer Now" Flush**: Click **Answer Now** at any time to flush the buffered speech immediately with zero silence delay.
- **3-Source Context Grounding (Resume + JD + Prepared Q&A)**:
  - Upload `.pdf`, `.docx`, or `.txt` files once in **Tab 1: Document Uploads**.
  - Documents are pre-extracted server-side (`unpdf` for PDFs, `mammoth` for DOCX) and cached in memory so questions only send lightweight text payloads for ultra-low latency.
- **Automatic Response Classification (`Direct` · `Hint` · `STAR` · `Code`)**:
  - **Direct** (`stream=True`): Natural first-person spoken response (10–35 words for quick factual/logistical questions; 125–225 words / 60–90s for conversational questions).
  - **Hint**: 3–5 concise bullet-point cues (`• ...`) with bold keywords so you can glance and speak in your own words.
  - **STAR**: Behavioral story capped at 375 words (~2.5 minutes spoken), structured as **20% Situation · 10% Task · 50% Action · 20% Result**.
  - **Code**: Strictly outputs a runnable **Python 3 program** aligned in a **single vertical column** (no inline right-hand comments, no extra commentary), with an interactive **Run Python** button to inspect stdout.
  - Each Q&A card also supports one-click format switching (`Direct`, `Hint`, `STAR`, `Code`).
- **Floating HUD Modes**:
  - **Pop-Out Always-On-Top HUD**: Opens a Document Picture-in-Picture window (or pre-warmed OS Video Picture-in-Picture window inside iframes) that floats over Zoom, Teams, IDEs, and other tabs, complete with keyboard/button scrolling and `MediaSession` track controls.
  - **In-Page Translucent Glass HUD**: Draggable overlay with adjustable transparency slider, **Ghost (92% transparent)** and **Clear (78% transparent)** presets, font sizing (`SM` / `BASE` / `LG`), and live controls.
- **Session History & Markdown Export**:
  - Review all recorded Q&As in **Tab 3: History & Export** and download a formatted `.md` script report.
- **Configurable Gemini Models & Automatic Quota Rotation**:
  - Choose answer and transcription models, thinking depth (`MINIMAL`, `LOW`, `MEDIUM`), temperature (`0.0`–`1.0`), and automatic multi-model fallback in **Tab 4: Settings & Models**.

---

## Tech Stack

- **Frontend**: React 19, TypeScript, Vite, Tailwind CSS v4, Lucide Icons
- **Backend**: Node.js, Express (`server.ts` via `tsx`), `@google/genai` SDK
- **Document Extraction**: `unpdf` (PDF), `mammoth` (DOCX), native UTF-8 decoding (TXT)
- **Code Execution**: Local `python3` / `python` subprocess (`execFile`) with Gemini sandbox fallback

---

## Prerequisites

- **Node.js** 18+ (or 20+ recommended)
- **Gemini API Key** (`GEMINI_API_KEY`)
- Optional: Python 3 installed on the host for native local code execution via **Run Python**

---

## Setup & Running Locally

1. **Install dependencies**:
   ```bash
   npm install
   ```

2. **Configure environment variables**:
   Copy `.env.example` to `.env` and set your API key:
   ```env
   GEMINI_API_KEY="YOUR_GEMINI_API_KEY"
   GEMINI_ANSWER_MODEL="gemini-3.1-flash-lite"
   GEMINI_AUDIO_MODEL="gemini-3.5-transcribe"
   GEMINI_TEMPERATURE="0.3"
   ```

3. **Start the development server** (runs Express + Vite middleware on port `3000`):
   ```bash
   npm run dev
   ```

4. **Build and run in production**:
   ```bash
   npm run build
   npm start
   ```

5. **Type-check / Lint**:
   ```bash
   npm run lint
   ```

---

## Passcode Lock

- On startup (or after clicking **Lock** in the header), Tackelo AI prompts for the access code: **`0507`**.
- Authentication state is stored in `sessionStorage` (`tackelo_auth_verified`) for the active browser session.

---

## Project Structure

```text
.
├── server.ts          # Express API server, Gemini streaming/STT, PDF/DOCX extraction, Python runner
├── src/
│   ├── App.tsx        # Main React SPA, VAD audio pipeline, HUDs (Glass & PiP), and 4-tab UI
│   ├── main.tsx       # React entrypoint
│   └── index.css      # Tailwind CSS imports & base styles
├── index.html         # HTML shell
├── metadata.json      # App metadata and browser permissions (microphone, display-capture)
├── package.json       # Scripts and dependencies
├── .env.example       # Environment variable template
├── README.md          # Project overview and quickstart
└── HOW_IT_WORK.md     # Deep-dive architecture and workflow documentation
```
