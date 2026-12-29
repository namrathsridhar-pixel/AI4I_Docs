[Home](../../README.md) › [Orchestrate Portal](README.md) › Playground

# Playground

The Playground lets you try any service in the browser, without writing code. Users without an admin role see it as **Explore**.

| | |
|---|---|
| **Who** | Everyone except Usage Viewers |
| **Where** | **Playground**, or **Try > Explore** |
| **Cost** | Free. It is not billed and does not appear in the Usage Dashboard |

## Flow

```mermaid
flowchart TB
  S([Open the Playground]) --> A[Choose a task type]
  A --> B[Click Try it now]
  B --> C[Select a service<br/>and its options]
  C --> D[Enter text, audio<br/>or an image]
  D --> E{Within the limits?}
  E -->|No| F[Error shown]:::bad
  F --> D
  E -->|Yes| G[See the result and<br/>response time]:::ok
  class S start
  class A,B,C,D step
  class E ask
  classDef start fill:#ffffff,stroke:#111827,color:#111827
  classDef step fill:#0B66E4,stroke:#0B4FB3,color:#ffffff
  classDef ask fill:#FDEBA6,stroke:#A87C12,color:#111827
  classDef ok fill:#2E9B4F,stroke:#1F7A3A,color:#ffffff
  classDef warn fill:#B45309,stroke:#8A3F06,color:#ffffff
  classDef bad fill:#CC2A26,stroke:#9B1F1C,color:#ffffff
  classDef mute fill:#E5E7EB,stroke:#6B7280,color:#111827
```

## Input limits

| Input | Limit |
|---|---|
| **Text** | 512 characters |
| **Audio** | MP3 or WAV, 1-60 seconds, up to 10 MB. Record in the browser or upload a file |
| **Image** | JPEG or PNG, up to 10 MB. Upload a file or give a link |

These limits apply to the Playground only.

## Saving results

- Copy the text from LLM, translation, ASR and OCR results.
- Download the ASR transcript as a text file, or the TTS audio.

---

← [Profile](profile.md) &nbsp;|&nbsp; [User guides](user-guides.md) →
