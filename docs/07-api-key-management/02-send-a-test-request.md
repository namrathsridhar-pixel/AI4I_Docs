[Home](../../README.md) › [API Key Management](README.md) › Send a test request

# Send a test request

A test request confirms that the API key, the tier, the budget and the service work together. Send it before the application is connected.

| | |
|---|---|
| **Objective** | Send the first request with an API key and confirm that the response is received. |
| **Role** | Institution Admin: applications of own institution. Adopter Admin: applications of the *default organisation* |
| **Navigation** | Command line, or any tool that can send HTTPS requests |
| **Prerequisites** | The [information for the application](01-create-an-api-key.md#information-for-the-application) is available: the API key, the AI4I Orchestrate URL and the Service ID. |

## Procedure

1. Select the sample for the task type of the service. The key must have permission for that task type.
2. Replace `https://platform.example.org` with the AI4I Orchestrate URL, `YOUR_API_KEY` with the API key and the Service ID with your own.
3. Send the request and compare the response with the sample.
4. Ask the Adopter Admin or Institution Admin to confirm that the request is listed in the [Logs Dashboard](../13-logs-dashboard/README.md).

> [!IMPORTANT]
> Send the API key only over HTTPS and only from a server. Do not include it in a web page, a mobile application or a shared document.

## Sample: LLM

The format is compatible with the OpenAI API. The Service ID is sent as `model`.

**Request**

```bash
curl https://platform.example.org/api/v1/chat/completions \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "sample-llm-8b/gpu-1",
    "messages": [
      { "role": "user", "content": "When should I sow wheat?" }
    ],
    "stream": false
  }'
```

**Response**

```json
{
  "model": "sample-llm-8b",
  "choices": [
    {
      "message": {
        "role": "assistant",
        "content": "In northern India, wheat is sown in November."
      }
    }
  ],
  "usage": {
    "prompt_tokens": 14,
    "completion_tokens": 11,
    "total_tokens": 25
  }
}
```

`model` shows the name of the model, not the Service ID. `usage` shows the tokens that count against the quota and budget.

## Sample: translation (NMT)

The Service ID is sent as `serviceId`. The languages are sent as language codes.

**Request**

```bash
curl https://platform.example.org/api/v1/nmt/inference \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "serviceId": "indic-translate/v2",
    "input": [
      { "source": "When should I sow wheat?" }
    ],
    "config": {
      "language": { "sourceLanguage": "en", "targetLanguage": "hi" }
    }
  }'
```

**Response**

```json
{
  "output": [
    {
      "source": "When should I sow wheat?",
      "target": "मुझे गेहूँ कब बोना चाहिए?"
    }
  ],
  "model": {
    "modelProvider": "Example Org",
    "modelVersion": "v2",
    "serviceId": "indic-translate/v2"
  }
}
```

`model.serviceId` shows the service that processed the request. If it differs from the requested Service ID, a [service fallback](../06-applications/03-service-fallback.md) was used.

*Illustrative requests and responses with sample data. A response can contain additional fields.*

## Error responses

A blocked request returns a status code and a message. For example, an invalid API key returns `401`:

```json
{
  "valid": false,
  "error": "UNAUTHENTICATED",
  "message": "Authentication failed."
}
```

| Code | `error` value or reason | Resolution |
|---|---|---|
| `400` | The request format is invalid | Compare the request with the sample |
| `401` | `UNAUTHENTICATED` | Check that the key is complete, and that it is not expired or revoked |
| `403` | `INSUFFICIENT_PERMISSIONS` | [Add the permission](03-edit-an-api-key.md) for the task type to the key |
| `403` | `NO_ACTIVE_TIER` or `TIER_DEACTIVATED` | The Adopter Admin [assigns an Active tier](../05-multi-tenancy/02-assign-tier-and-budget.md) to the institution |
| `403` | `BUDGET_EXPIRED` | The Adopter Admin extends the [end date of the budget](../05-multi-tenancy/02-assign-tier-and-budget.md#change-an-assignment) |
| `403` | The service is not available for the quota | The Adopter Admin maps the tier of the institution to the [service](../04-service-management/03-edit-a-service.md) |
| `404` | The service is not found | Check the Service ID, and that the service is published |
| `429` | `BUDGET_EXHAUSTED` | [Increase the budget of the API key](03-edit-an-api-key.md). If its application has no unallocated budget, increase the budget of the application first, and if needed the budget of the institution |
| `429` | `QUOTA_EXCEEDED` | Wait until the quota resets on the first day of the next month, or ask the Adopter Admin for a different tier |
| `429` | The rate limit is reached | Wait one minute, then send fewer requests per minute. The limit covers all API keys of the institution, so requests from its other applications also count |
| `502`, `503` | The service is unavailable | Send the request again later. Set a [service fallback](../06-applications/03-service-fallback.md) to reduce the effect |

## Key points

- The request path depends on the task type. For the other OpenAI-compatible endpoints, see [AI/ML Model types](../09-ai-ml-model-types/README.md#openai-compatible-endpoints).
- A test request counts against the quota and budget in the same way as any other request.
- Requests that are blocked because the key is invalid, or because a rate limit, budget or quota is reached, are not listed in the Logs Dashboard.

## Outcome and related task

| | |
|---|---|
| **Outcome** | The application receives a successful response, and the request is listed in the Logs Dashboard. |
| **Related task** | Connect the application, then track its requests in the [Usage Dashboard](../11-usage-dashboard/README.md). |

---

← [Create an API key](01-create-an-api-key.md) &nbsp;|&nbsp; [Edit an API key](03-edit-an-api-key.md) →
