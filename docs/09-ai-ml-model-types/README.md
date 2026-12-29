[Home](../../README.md) › AI/ML Model types

# AI/ML Model types

AI4I Orchestrate supports large language models (LLM) and NLP models for language, speech and image tasks. The model task type defines the task that a model performs. It determines the request format, the unit of measurement and the pricing of the service.

## Text

| Task type | Input | Output | Unit | Value in the model file |
|---|---|---|---|---|
| **LLM**<br/>Large language model | Text | Generated text, such as answers, summaries and translations | Tokens | `llm` |
| **NMT**<br/>Neural machine translation | Text | Translated text | Characters | `nmt` |
| **NER**<br/>Named entity recognition | Text | Names, locations, dates and organisations | Characters | `ner` |
| **Transliteration** | Text | The same text in another script | Characters | `transliteration` |
| **Text language detection** | Text | Language of the text | Characters | `language-detection` |

## Speech and audio

| Task type | Input | Output | Unit | Value in the model file |
|---|---|---|---|---|
| **ASR**<br/>Automatic speech recognition | Audio | Transcribed text | Audio minutes | `asr` |
| **TTS**<br/>Text to speech | Text | Audio | Characters | `tts` |
| **Audio language detection** | Audio | Spoken language | Audio minutes | `audio-lang-detection` |
| **Speaker diarization** | Audio | Speaker segments with timestamps | Audio minutes | `speaker-diarization` |
| **Language diarization** | Audio | Language segments with timestamps | Audio minutes | `language-diarization` |

## Images

| Task type | Input | Output | Unit | Value in the model file |
|---|---|---|---|---|
| **OCR**<br/>Optical character recognition | Image or document | Extracted text | Images | `ocr` |

## OpenAI-compatible endpoints

LLM and speech services are also available in the OpenAI API format. An existing OpenAI-compatible application requires three configuration changes: the AI4I Orchestrate URL, an AI4I Orchestrate API key, and the **Service ID** as the model name.

| Purpose | Endpoint |
|---|---|
| Chat completion, with optional streaming | `POST /api/v1/chat/completions` |
| Speech transcription | `POST /api/v1/audio/transcriptions` |
| Speech translation to English | `POST /api/v1/audio/translations` |
| Speech synthesis | `POST /api/v1/audio/speech` |
| List of available LLM services | `GET /api/v1/models` |

## Key points

- The available task types are configured for each deployment.
- The speech endpoints in the OpenAI format work only with services whose model server is OpenAI-compatible.
- The list of LLM services can include services outside the tier of the institution. Requests to those services return `403`.
- Pipelines, which combine several task types in one request, are not available in the current product.

## Related task

[Register a model](../02-model-management/01-register-a-model.md), or test a service in the [Playground](../14-orchestrate-portal/05-playground.md).

---

← [Resource-level access control](../08-rbac/04-resource-access.md) &nbsp;|&nbsp; [Model Inferencing and Serving](../10-model-inferencing-and-serving/README.md) →
