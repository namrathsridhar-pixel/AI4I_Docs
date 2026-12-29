[Home](../../README.md) › AI/ML Model types

# AI/ML Model types

A model task type describes the kind of work a model does. It decides how the model is called, how usage is counted and how it is priced.

Each deployment chooses which task types to offer, so you may not see all of them in your portal.

## Text

| Type | Input → Output | Counted in |
|---|---|---|
| **LLM**<br/>Large language model | Text → text. General chat, including translation, summarising and answering questions | Tokens |
| **NMT**<br/>Neural machine translation | Text → text in another language | Characters |
| **NER**<br/>Named entity recognition | Text → names, locations, dates and organisations found in it | Characters |
| **Transliteration** | Text → the same words in another script, keeping the pronunciation | Characters |
| **Text Language Detection** | Text → the language it is written in | Characters |

## Speech and audio

| Type | Input → Output | Counted in |
|---|---|---|
| **ASR**<br/>Automatic speech recognition | Speech → text | Audio minutes |
| **TTS**<br/>Text to speech | Text → speech | Characters |
| **Audio Language Detection** | Audio → the language spoken | Audio minutes |
| **Speaker Diarization** | Audio → who spoke when | Audio minutes |
| **Language Diarization** | Audio → which language was spoken when | Audio minutes |

## Images

| Type | Input → Output | Counted in |
|---|---|---|
| **OCR**<br/>Optical character recognition | Image → the text in it | Images |

## Combined

| Type | Input → Output | Availability |
|---|---|---|
| **Pipeline** | Several task types run one after another, for example speech → text → translated text → speech | Not available yet |

## Standard API formats

LLM and speech services can also be called in the widely used OpenAI format. Applications already built for it need few changes: point them to your Orchestrate address, use an Orchestrate API key, and give the **Service ID** as the model name.

| Purpose | Route |
|---|---|
| Chat, with optional streaming | `POST /api/v1/chat/completions` |
| Speech to text | `POST /api/v1/audio/transcriptions` |
| Speech to English text | `POST /api/v1/audio/translations` |
| Text to speech | `POST /api/v1/audio/speech` |
| List of available LLM services | `GET /api/v1/models` |

---

← [Resource-level access control](../08-rbac/resource-access.md) &nbsp;|&nbsp; [Model Inferencing and Serving](../10-model-inferencing-and-serving/README.md) →
