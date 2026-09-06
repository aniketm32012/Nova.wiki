# Nova Architecture Overview

Nova operates on a modular pipeline designed to minimize dependencies and maximize performance on Windows machines.

* [User Voice Input]
* │
* ▼
* ┌──────────┐
* │ NovaEar  │  (Chrome / Selenium STT)
* └────┬─────┘
* │ Text Stream
* ▼
* ┌────────────┐
*│ NovaCortex  │  (Ollama Local Inference)
* └────┬───────┘
* │ Text Response
* ▼
* ┌────────────────┐
* │ Nova AI MODELS │  (Groq LLM Models)
* └────┬───────────┘
* │ Text Response
* ▼
* ┌──────────┐
* │ NovaVox  │  (edge-tts Speech Generation)
* └──────────┘

## Module Breakdown

### 1. NovaEar (Speech-to-Text)
* Utilizes a headless instance of Google Chrome via Selenium.
* Captures real-time audio input using the Web Speech API without external API key dependencies.

### 2. NovaCortex (Core Intelligence)
* Interfaces directly with the local Ollama HTTP endpoint (`http://localhost:11434`).
* Formats prompts and routes system instructions to local language models.

### 2.5 Nova AI Models
* Interfaces directly with Groq
* Gives Reasonable, Correct And Fast Answers

### 3. NovaVox (Text-to-Speech)
* Leverages `edge-tts` to convert assistant response text into high-quality audio files asynchronously.
* Plays responses back through local Windows audio output.
