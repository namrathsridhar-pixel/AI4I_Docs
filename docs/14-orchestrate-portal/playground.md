[Home](../../README.md) › [Orchestrate Portal](README.md) › Playground

# Playground

The Playground enables users to evaluate AI services in the browser without development effort. For the User role, the menu item is **Explore**.

| | |
|---|---|
| **Objective** | Explore the available model task types and evaluate a service directly in the portal. |
| **Role** | Adopter Admin, Moderator, Institution Admin, User, Guest |
| **Navigation** | **Playground**, or **Try > Explore** |
| **Prerequisites** | At least one service is published. |

## Process flow

![Evaluate a service in the Playground: select a task type and a service, provide the input and run it.](../assets/flow-try-a-service.svg)

*Each column identifies who performs the action. The numbers correspond to the steps of the procedure.*

## Procedure

1. In the left navigation, click **Playground** to open the AI Accessibility Studio, which shows the available model task types. Click **Try it now** on a task type, for example **Large Language Model (LLM)**.
2. Select an available service from the **LLM Service** dropdown. The service name and description appear below it. Then choose its options, such as the **Source Language** and **Target Language**.
3. Enter the input for the selected service and run it. For a service set up for translation, enter the **Source Text** and click **Translate**. Other services can require different inputs. Review the output, the word counts and the response time. Use the copy icon to copy the output, or click **Clear Results** to clear it.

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

## Outcome and next step

| | |
|---|---|
| **Outcome** | The output of the selected service is displayed and can be reviewed in the portal. |
| **Next** | To integrate the service into an application, continue to [Create an API key](../07-api-key-management/create-an-api-key.md). |

---

← [Profile](profile.md) &nbsp;|&nbsp; [User guides](user-guides.md) →
