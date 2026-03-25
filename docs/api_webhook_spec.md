# Wednesday API Specification v1.0

## Endpoint
`POST https://api.wednesday.tech/v1/notify`

## Headers
| Key | Value | Description |
| :--- | :--- | :--- |
| `Content-Type` | `application/json` | Standard JSON |
| `X-Wednesday-Key` | `uuid-api-key` | User Authentication |

## Request Body (JSON)
```json
{
  "agent_id": "string",         // e.g., "antigravity-01"
  "agent_name": "string",       // e.g., "Antigravity Dev"
  "priority": "normal|high",    // high triggers immediate TTS
  "content": {
    "glance": "string",         // Short status (for Watch)
    "summary": "string",        // Narrative status (for TTS)
    "full_body": "string"       // Detailed technical logs
  },
  "callback_config": {
    "reply_url": "url",         // Where to send the user's response
    "context_id": "string"      // Session ID for the agent
  }
}

```

## Response Codes
202 Accepted: Notification queued for delivery.

401 Unauthorized: Invalid API Key.

400 Bad Request: Missing required fields.