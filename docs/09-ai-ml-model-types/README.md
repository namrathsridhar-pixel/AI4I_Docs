[Home](../../README.md) › AI/ML Model types

![Implementation path, step 3 of 6: Configure the AI service catalogue.](../assets/strip-3.svg)

# AI/ML Model types

The model task type defines the task that a model performs. It determines the request format, the unit of measurement and the pricing of the service.

## Text

| Task type | Input | Output | Unit |
|---|---|---|---|
| **LLM**<br/>Large language model | Text | Generated text, such as answers, summaries and translations | Tokens |
| **NMT**<br/>Neural machine translation | Text | Translated text | Characters |
| **NER**<br/>Named entity recognition | Text | Names, locations, dates and organisations | Characters |
| **Transliteration** | Text | The same text in another script | Characters |
| **Text language detection** | Text | Language of the text | Characters |

## Speech and audio

| Task type | Input | Output | Unit |
|---|---|---|---|
| **ASR**<br/>Automatic speech recognition | Audio | Transcribed text | Audio minutes |
| **TTS**<br/>Text to speech | Text | Audio | Characters |
| **Audio language detection** | Audio | Spoken language | Audio minutes |
| **Speaker diarization** | Audio | Speaker segments with timestamps | Audio minutes |
| **Language diarization** | Audio | Language segments with timestamps | Audio minutes |

## Images

| Task type | Input | Output | Unit |
|---|---|---|---|
| **OCR**<br/>Optical character recognition | Image or document | Extracted text | Images |

## OpenAI-compatible endpoints

LLM and speech services are also available in the OpenAI API format. An existing OpenAI-compatible application requires three configuration changes: the platform URL, an AI4I Orchestrate API key, and the **Service ID** as the model name.

| Purpose | Endpoint |
|---|---|
| Chat completion, with optional streaming | `POST /api/v1/chat/completions` |
| Speech transcription | `POST /api/v1/audio/transcriptions` |
| Speech translation to English | `POST /api/v1/audio/translations` |
| Speech synthesis | `POST /api/v1/audio/speech` |
| List of available LLM services | `GET /api/v1/models` |

## Key points

- The available task types are configured for each deployment.
- Pipelines, which combine several task types in one request, are not available in the current product.

## Next step

[Register a model](../02-model-management/register-a-model.md), or evaluate a service in the [Playground](../14-orchestrate-portal/playground.md).

---

← [Resource-level access control](../08-rbac/resource-access.md) &nbsp;|&nbsp; [Model Inferencing and Serving](../10-model-inferencing-and-serving/README.md) →
