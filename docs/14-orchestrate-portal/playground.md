[Home](../../README.md) › [Orchestrate Portal](README.md) › Playground

# Playground

The Playground enables users to evaluate AI services in the browser without development effort. For the User role, the menu item is **Explore**.

| | |
|---|---|
| **Role** | Adopter Admin, Moderator, Institution Admin, User, Guest |
| **Navigation** | **Playground**, or **Try > Explore** |
| **Prerequisites** | At least one service is published |
| **Outcome** | The output of the service is available for assessment |

## Process flow

![Evaluate a service in the Playground: select a task type and a service, provide the input and run it.](../assets/flow-try-a-service.svg)

*Each column identifies who performs the action. The numbers correspond to the steps of the procedure.*

## Procedure

1. Open the **Playground** and click **Try it now** for a task type.
2. Select a service and its options, such as the source and target language.
3. Provide text, audio or an image, and run the service.

## Task type selection

![The Playground home page, titled AI Accessibility Studio, with one card for each task type and a Try it now button.](../assets/screen-playground.svg)

*Illustrative screen with sample data.*

## Field reference

The following example uses a large language model.

![Trying an LLM service: select the service and languages, enter the source text, click Translate and see the result and response time.](../assets/screen-playground-llm.svg)

*Illustrative screen with sample data.*

| # | Element | Description |
|---|---|---|
| 1 | **LLM Service** | Selects the service to evaluate |
| 2 | **Source Language** and **Target Language** | Define the languages |
| 3 | **Source Text** | Accepts the input text. Click **Translate** to submit it |
| 4 | Result | Displays the output, word count and response time |

## Input limits

| Input | Limit |
|---|---|
| **Text** | 512 characters |
| **Audio** | MP3 or WAV, 1-60 seconds, up to 10 MB. Recorded in the browser or uploaded |
| **Image** | JPEG or PNG, up to 10 MB. Uploaded or referenced by URL |

## Key points

- Playground requests are free of charge. They do not consume budget and are excluded from the Usage Dashboard.
- Text results can be copied. Speech output and transcripts can be downloaded.
- These input limits apply to the Playground only, not to API requests.

## Troubleshooting

| Issue | Resolution |
|---|---|
| **Sign in required** is displayed | The service requires a signed-in user. [Sign in](authentication.md) first |
| No service is listed | No service of this task type is published |
| The input is rejected | The input exceeds a limit. Reduce the text length or file size |

## Next step

To integrate the service into an application, [create an API key](../07-api-key-management/create-an-api-key.md).

---

← [Profile](profile.md) &nbsp;|&nbsp; [User guides](user-guides.md) →
