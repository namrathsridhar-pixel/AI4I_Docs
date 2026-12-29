[Home](../../README.md) › [Orchestrate Portal](README.md) › Playground

# Playground

The Playground allows users to explore and test available models in the browser. For the User role, the menu item is **Explore**.

| | |
|---|---|
| **Objective** | Explore the available model task types and try a service directly in the portal. |
| **Role** | Adopter Admin, Moderator, Institution Admin, User, Guest, Anonymous user |
| **Navigation** | Adopter Admin, Moderator and Institution Admin: **Playground**<br/>User and Guest: **Try > Explore**<br/>Anonymous user: portal home page |
| **Prerequisites** | At least one service is published. |

## Conditions

| Condition | If it is not met |
|---|---|
| At least one service of the task type is published | No service is listed for the task type |
| The user is signed in, or the service is available to guests or anonymous users | **Sign in required** is shown |
| The input is within the [input limits](#input-limits) | An error is shown for the input |

## Process flow

![Test a service in the Playground: select a task type and a service, provide the input and run it.](../assets/flow-try-a-service.svg)

*Each column identifies who performs the action. The numbers correspond to the steps of the procedure.*

## Procedure

1. In the left navigation, click **Playground** (for the User role, **Explore**) to open the AI Accessibility Studio, which shows the available model task types. Click **Try it now** on a task type, for example **Large Language Model (LLM)**.
2. Select an available service from the **LLM Service** dropdown. The service name and description appear below it. Then choose its options, such as the **Source Language** and **Target Language**.
3. Enter the input for the selected service and run it. LLM and NMT services are tested with translation: enter the **Source Text** and click **Translate**. For other task types, see [Actions by task type](#actions-by-task-type). Review the output, the word counts and the response time. Use the copy icon to copy the output, or click **Clear Results** to clear it.

## Screen reference

The Playground opens with the available task types.

![The Playground home page, titled AI Accessibility Studio, with one card for each task type and a Try it now button.](../assets/screen-playground.svg)

*Illustrative screen with sample data.*

The following example uses a large language model.

![Trying an LLM service: select the service and languages, enter the source text, click Translate and see the result and response time.](../assets/screen-playground-llm.svg)

*Illustrative screen with sample data.*

| # | Element | Description |
|---|---|---|
| 1 | **LLM Service** | Selects the service to test |
| 2 | **Source Language** and **Target Language** | Define the languages |
| 3 | **Source Text** | Accepts the input text. Click **Translate** to submit it |
| 4 | **Output** | Shows the result, the word counts of the request and response, and the response time. Use the copy icon to copy the result, or **Clear Results** to clear it |

## Actions by task type

| Task type | Options | Input | Button |
|---|---|---|---|
| **LLM**, **NMT** | Source and target language | Text | **Translate** |
| **ASR** | Inference mode, language | Audio, recorded with **Record** or uploaded | **Transcribe** |
| **TTS** | Language, voice, audio format | Text | **Generate Audio** |
| **OCR** | - | Image, uploaded or referenced by URL | **Extract Text** |
| **Transliteration** | Source and target language | Text | **Transliterate** |
| **NER** | Language | Text | **Detect Entities** |
| **Text language detection** | - | Text | **Detect Language** |
| **Audio language detection** | - | Audio | **Submit for Detection** |
| **Speaker diarization**, **Language diarization** | - | Audio | **Submit for Diarization** |

To use an LLM service for other tasks, such as questions and summaries, [send a request](../07-api-key-management/02-send-a-test-request.md) with an API key.

## Input limits

| Input | Limit |
|---|---|
| **Text** | 512 characters |
| **Audio** | MP3 or WAV, 1-60 seconds, up to 10 MB. Recorded in the browser or uploaded |
| **Image** | JPEG or PNG, up to 10 MB. Uploaded or referenced by URL |

## Key points

- Playground requests do not use any budget and are not counted in the Usage Dashboard.
- The Playground lists every published service, for any tier. An API key can use only the services of the tier of its institution.
- The results of LLM, NMT, ASR and OCR can be copied. Speech output and transcripts can be downloaded.
- These input limits apply to the Playground only, not to API requests.

## Troubleshooting

| Issue | Resolution |
|---|---|
| **Sign in required** is shown | The service requires a signed-in user. [Sign in](01-authentication.md) first |
| No service is listed | No service of this task type is published. Ask the Adopter Admin or a Moderator to publish one |
| The **Translate** button is disabled | Select a service, a source language and a different target language, and enter the text |
| An error is shown for the input | The input exceeds a limit. Reduce the text length or file size |

## Outcome and related task

| | |
|---|---|
| **Outcome** | The output of the selected service is shown and can be reviewed in the portal. |
| **Related task** | To integrate the service into an application, the Adopter Admin or Institution Admin continues to [Create an API key](../07-api-key-management/01-create-an-api-key.md). Other roles ask one of them for a key. |

---

← [Profile](04-profile.md) &nbsp;|&nbsp; [User guides](06-user-guides.md) →
