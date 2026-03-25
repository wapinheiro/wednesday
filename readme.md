# 🛡️ Project Wednesday
> **The Mission Control for your Autonomous AI Workforce.**

Project Wednesday is a middleware notification layer designed to bridge the gap between long-running AI agents (like **Antigravity**, **Gemini**, and **Custom GPTs**) and your mobile/wearable devices. It provides real-time status updates with configurable verbosity and a built-in voice-command loop.

---

## 🚀 The Scenario
1. **Trigger:** You assign a complex task to an agent (e.g., refactoring a module or deep-market research).
2. **Execution:** You step away from your desk, go for a hike in the Utah mountains, or start another task.
3. **Notification:** Your phone pings. Your smartwatch shows a "Glance" status.
4. **Interaction:** You tap "Read Aloud." Wednesday summarizes the result via Text-to-Speech (TTS).
5. **Command:** You reply via voice: *"Great, now deploy that to the staging environment."* Wednesday routes the command back to the agent.

---

## 🛠️ Tech Stack
- **Backend:** Python (Google Cloud Functions / GCP)
- **Mobile:** Flutter (Targeting Google Pixel & Android Wear)
- **Messaging:** Firebase Cloud Messaging (FCM)
- **Standards:** Webhooks & Model Context Protocol (MCP)

---

## 📦 Project Structure
- `/middleware`: Python source code for the GCP Cloud Functions.
- `/mobile_app`: Flutter project for the Android/iOS client.
- `/docs`: Full PRD, API Spec, and Agent System Instructions.
- `/examples`: Sample webhook payloads for different AI platforms.

---

## 🔗 The Wednesday Protocol (Quick Start)
To make any agent "Wednesday-Compatible," point its notification tool to:
`POST https://api.wednesday.tech/v1/notify`

### Sample Payload:
```json
{
  "agent_id": "antigravity-dev",
  "priority": "high",
  "content": {
    "glance": "Build Success",
    "summary": "The auth module refactor passed all unit tests. No regressions found.",
    "full_body": "View logs: [https://console.cloud.google.com/](https://console.cloud.google.com/)..."
  },
  "callback_config": {
    "reply_url": "[https://agent-gateway.com/v1/input](https://agent-gateway.com/v1/input)"
  }
}