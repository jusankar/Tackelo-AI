# How Tackelo AI Works

This document explains the end-to-end architecture, audio capture pipeline, prompt grounding, response classification, streaming protocol, and Floating HUD mechanics inside **Tackelo AI**.

---

## 1. High-Level Architecture

Tackelo AI runs as a single full-stack Node.js server (`server.ts`) on port `3000`:
- **In Development (`npm run dev`)**: Express serves all `/api/*` endpoints and mounts Vite in middleware mode for the React SPA.
- **In Production (`npm run build && npm start`)**: Express serves the compiled `dist/` static bundle alongside the `/api/*` backend routes.
- **Server-Side AI Calls**: All `@google/genai` calls execute strictly on the server so `GEMINI_API_KEY` is never exposed to the browser.

```text
[Meeting Tab / Desktop Call]
        │  (getDisplayMedia / Virtual Loopback — Laptop Mic Blocked)
        ▼
[Browser Web Audio Pipeline]
  High-pass (95Hz) ─► Low-pass (4200Hz) ─► Gain (1.35x) ─► RMS VAD Loop (70ms)
        │  (750ms silence hangover or "Answer Now" click)
        ▼
POST /api/interview/transcribe-audio  ──►  Gemini 3.5 Transcribe (Strict Verbatim + Anti-Hallucination)
        │
        ▼ (Client Echo & Question Filters)
POST /api/interview/process (SSE stream=True)
  ├─ Context: Prepared Q&A (RAG) + Candidate Resume + Job Description
  ├─ Auto-Classifier: Direct ─► Hint ─► STAR ─► Code
  └─ Streamed via Server-Sent Events (SSE) ──► Tab 2 Cards + Glass HUD + OS PiP Canvas
```

---

## 2. Document Ingestion & Fast Context Caching (`Tab 1`)

When you upload a **Candidate Resume**, **Job Description**, or **Prepared Q&A** document (`.pdf`, `.docx`, or `.txt`), the frontend sends the base64 payload to `POST /api/interview/upload-doc`:

1. **Zero-Quota Local Extraction First**:
   - `.txt`: Decoded directly as UTF-8.
   - `.docx`: Parsed locally using `mammoth`.
   - `.pdf`: Parsed locally using `unpdf` (`extractText`).
   - *Scanned PDF Fallback*: Only if local PDF extraction yields fewer than 20 characters does the server fall back to Gemini PDF OCR.
2. **In-Memory Server & Client Cache**:
   - Extracted text is stored in both `serverContext` (`server.ts`) and React state (`src/App.tsx`).
   - During live Q&A (`POST /api/interview/process`), once `extractedText` exists, the client **skips sending raw PDF base64**, keeping request payloads tiny and eliminating PDF re-tokenization delay.

---

## 3. Incoming-Only Audio & Voice Activity Detection (VAD)

Tackelo AI is engineered to **never capture your physical laptop microphone**:

1. **Two Capture Modes**:
   - **System / Meeting Audio (`getDisplayMedia`)**: Captures audio from any browser tab (Zoom Web, Google Meet, Octo / Welocity AI, etc.) or entire screen.
   - **Virtual Loopback (`getUserMedia`)**: Enumerates audio inputs and filters out physical mics (`/microphone|internal mic|built-in|macbook|headset|airpods.../i`), accepting only loopback devices (`Stereo Mix`, `VB-Audio`, `BlackHole`, etc.).
2. **Web Audio Filtering & VAD (`setupVadAndRecorder`)**:
   - Audio passes through a `95 Hz` high-pass filter and `4200 Hz` low-pass filter with `1.35x` gain into an `AnalyserNode` (`fftSize = 1024`).
   - `MediaRecorder` (`audio/webm;codecs=opus`) records in `150ms` slices.
   - Every `70ms`, RMS energy is checked against `FLOAT_SPEECH_THRESHOLD = 0.018`:
     - Silent buffers are recycled every `3500ms` (`IDLE_RESET_MS`) with zero server requests.
     - Once human speech is detected (`>= 8` active ticks and `peakRms >= 0.025`), pausing for **`750ms`** (`SILENCE_HANGOVER_MS`)—or reaching `18s` (`MAX_SPEECH_SEGMENT_MS`)—stops the cycle and sends the audio blob to `/api/interview/transcribe-audio`.
     - Clicking **Answer Now** calls `flushCurrentUtteranceNow()` to stop and transcribe immediately with `0ms` silence wait.

---

## 4. Anti-Hallucination Transcription & Echo Rejection

1. **Server-Side (`POST /api/interview/transcribe-audio`)**:
   - Calls `gemini-3.5-transcribe` (with optional fallback to `gemini-3.1-flash-lite` / `gemini-flash-latest`) at `temperature: 0.0`.
   - **No Resume or JD context is passed to the transcription model**, preventing the STT model from inventing fake interview questions during quiet pauses.
   - Returns structured JSON: `{ hasClearSpeech, isQuestionOrPrompt, transcript }`.
   - `isLikelyQuestionOrInterviewPrompt()` filters out filler greetings (`"thank you"`, `"can you hear me"`, `"okay"`, etc.), short noise (< 3 words), and repetitive loops.
2. **Client-Side (`src/App.tsx`)**:
   - `isGenuineVoiceQuestion()` verifies question/prompt intent.
   - `isEchoOfGeneratedAnswer()` compares incoming transcripts against the last 5 generated answers (checking substring and >=65% word overlap) so reading an answer aloud never re-triggers the copilot.
   - An 8-second deduplication window prevents identical overlapping segments from firing twice.

---

## 5. Automatic Response Type Classification & Pacing

When `Interview Response Type` is set to **Auto (Agent Detects)**, both client and server classify the question via `detectInterviewResponseType` in the priority order **Direct · Hint · STAR · Code** (checking Code → STAR → Hint → Direct):

| Mode | Trigger Examples | Output Format & Pacing Rules |
| :--- | :--- | :--- |
| **Code** | `"Write a Python program..."`, `"implement"`, `"algorithm"`, `"leetcode"`, `"two sum"`, `"decorator"` | **Python 3 code only** inside a single ```` ```python ```` block. Normalized by `formatPythonSingleColumn()` so inline `#` comments move onto their own line above statements—keeping code strictly in one vertical column. |
| **STAR** | `"Tell me about a time..."`, `"biggest challenge"`, `"conflict"`, `"production incident"`, `"failure"` | 4 structured `[S]`, `[T]`, `[A]`, `[R]` lines capped at **375 words (~2.5 min spoken)**: **20% Situation · 10% Task · 50% Action · 20% Result**. |
| **Hint** | `"quick hint"`, `"key points only"`, `"bullet points"`, or short `<=5`-word `"What is ..."` checks | **3–5 concise bullet hints** (`• ...`) with bolded anchor keywords, zero headers or extra paragraphs. |
| **Direct** *(default)* | Technical concepts, architecture, `"Tell me about yourself"`, system design, follow-ups | First-person spoken paragraphs ready to read aloud (`stream=True`). **10–35 words** (1–2 sentences) for quick factual/logistical questions; **125–225 words** (60–90s spoken) for conversational questions; never exceeds 450 words without asking to go deeper. |

You can also override the detected format per-question directly on any answer card (`Direct`, `Hint`, `STAR`, `Code`), or click **Write Python** to force a single-column Python 3 solution.

---

## 6. Streaming, Model Fallback & Caching (`POST /api/interview/process`)

1. **Zero-Latency Type Badge**: The server opens an SSE (`text/event-stream`) connection and immediately emits `{ responseType, autoDetected }` before tokens arrive.
2. **Response Cache**: Identical questions with the same model, response type, and document context lengths hit `answerCache` and stream instantaneously from memory without consuming API quota.
3. **Model Fallback & Local RAG Synthesis**:
   - Primary streaming uses `answerModel` (default `gemini-3.1-flash-lite` with `ThinkingLevel.MINIMAL`).
   - If `autoFallback` is enabled and a model returns an error or quota limit, the server rotates through `gemini-3.1-flash-lite` → `gemini-flash-latest` → `gemini-3.8-flash`.
   - If all remote models are unavailable, `synthesizeLocalFromDocuments()` constructs an immediate fallback answer locally from your uploaded Prepared Q&A, Resume, and JD.

---

## 7. Python 3 Execution (`POST /api/interview/run-python`)

Clicking **Run Python** on any Python code block executes the code server-side:
1. Attempts `execFile('python3', ['-c', code], { timeout: 4500 })` (then `python`).
2. Captures and returns `stdout` / `stderr` directly inside the card.
3. If no Python binary is available in the container, falls back to evaluating expected console stdout via Gemini (`temperature: 0.0`).

---

## 8. Floating HUD Architecture

Tackelo AI provides two floating teleprompter modes (`openSeparateAlwaysOnTopHud` and `openTranslucentOverlayHud`):

1. **Pop-Out Always-On-Top Floating HUD**:
   - **Document Picture-in-Picture** (when running in a top-level supported browser tab): Creates an interactive `500x620` always-on-top window via `documentPictureInPicture.requestWindow()` with cloned stylesheets and a React Portal (`createPortal`).
   - **OS Video Picture-in-Picture Fallback** (works inside iframes and floats over all OS apps): Renders the live HUD—header, audio status, detected type badge, wrapped answer text, and single-column Python code—onto an offscreen `<canvas>` (`820x540`) streamed via `canvas.captureStream(30)` into `<video>.requestPictureInPicture()`.
   - Supports scrolling via the in-page **HUD Status Bar** buttons, `ArrowUp` / `ArrowDown` keys, and OS PiP `MediaSession` `previoustrack` / `nexttrack` buttons.
2. **In-Page Translucent Glass HUD**:
   - A draggable overlay (`hudPosition`) with configurable background opacity (`3%`–`95%`), **Ghost (92% transparent)** / **Clear (78% transparent)** quick presets, font size controls, mode switcher, and **Answer Now** button.

---

## 9. API Reference

| Endpoint | Method | Purpose |
| :--- | :--- | :--- |
| `/healthz` | `GET` | Health probe returning `{ status: "ok", service: "tackelo-ai" }` |
| `/api/interview/settings` | `GET` / `POST` | Read or update model, temperature, thinking level, response style, and fallback settings |
| `/api/interview/context` | `GET` | Inspect currently cached server-side Resume, JD, and RAG document texts |
| `/api/interview/upload-doc` | `POST` | Upload and extract text from `.pdf`, `.docx`, or `.txt` documents |
| `/api/interview/remove-pdf` | `POST` | Remove Resume, JD, or a specific Prepared Q&A document from server memory |
| `/api/interview/transcribe-audio` | `POST` | Transcribe incoming interviewer audio with anti-hallucination filtering |
| `/api/interview/process` | `POST` | Classify question and stream SSE grounded response (`Direct`, `Hint`, `STAR`, or `Code`) |
| `/api/interview/run-python` | `POST` | Execute Python 3 code and return console `stdout`/`stderr` |
