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
*│ NovaCortex │  (Ollama Local Inference)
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