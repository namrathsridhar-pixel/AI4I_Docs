[Home](../../README.md) › AI/ML Model types

# AI/ML Model types

A model task type describes the kind of work a model does. It decides how a model is called, how its use is counted and how it is priced.

## Text

| Type | What goes in | What comes out | Counted in |
|---|---|---|---|
| **LLM**<br/>Large language model | Text | Text: answers, summaries, translations | Tokens |
| **NMT**<br/>Neural machine translation | Text | The text in another language | Characters |
| **NER**<br/>Named entity recognition | Text | Names, places, dates and organisations | Characters |
| **Transliteration** | Text | The same words in another script | Characters |
| **Text language detection** | Text | The language it is written in | Characters |

## Speech and audio

| Type | What goes in | What comes out | Counted in |
|---|---|---|---|
| **ASR**<br/>Automatic speech recognition | Speech | Text | Audio minutes |
| **TTS**<br/>Text to speech | Text | Speech | Characters |
| **Audio language detection** | Audio | The language spoken | Audio minutes |
| **Speaker diarization** | Audio | Who spoke, and when | Audio minutes |
| **Language diarization** | Audio | Which language was spoken, and when | Audio minutes |

## Images

| Type | What goes in | What comes out | Counted in |
|---|---|---|---|
| **OCR**<br/>Optical character recognition | An image or document | The text in it | Images |

## Standard API formats

LLM and speech services can also be called in the widely used OpenAI format. An application already built for it needs only three changes: your platform's address, an AI4I Orchestrate API key, and the **Service ID** as the model name.

| Purpose | Route |
|---|---|
| Chat, with optional streaming | `POST /api/v1/chat/completions` |
| Speech to text | `POST /api/v1/audio/transcriptions` |
| Speech to English text | `POST /api/v1/audio/translations` |
| Text to speech | `POST /api/v1/audio/speech` |
| List the available LLM services | `GET /api/v1/models` |

## Good to know

- Each deployment chooses which task types to offer, so your portal may show fewer.
- Combining several task types in one call (a pipeline) is not available yet.

## Next

[Register a model](../02-model-management/register-a-model.md), or try one in the [Playground](../14-orchestrate-portal/playground.md).

---

← [Resource-level access control](../08-rbac/resource-access.md) &nbsp;|&nbsp; [Model Inferencing and Serving](../10-model-inferencing-and-serving/README.md) →
