# Interaction Flow: The Wednesday Loop (Text-Only)

This document outlines the sequential logic from the moment an AI Agent finishes a task to the user providing a follow-up command via voice.

---

## 🔄 The Notification Cycle

### 1. AGENT TRIGGER (The Outbound Push)
* **Actor:** AI Agent (e.g., Antigravity or Gemini via API).
* **Action:** Agent reaches a milestone or completes a long-running process.
* **Data:** Agent sends a POST request to the Wednesday Middleware Webhook.
* **Payload:** Includes "Glance," "Summary," and "Callback URL."

### 2. MIDDLEWARE PROCESSING (The Routing Brain)
* **Actor:** Wednesday Middleware (GCP Cloud Function).
* **Action:** * Authenticates the `X-Wednesday-Key`.
    * Checks User Preferences (e.g., "If Category = Dev, set Detail = Summary").
    * Formats the push notification payload for Firebase Cloud Messaging (FCM).

### 3. MOBILE ALERT (The User Touchpoint)
* **Actor:** Smartphone (Google Pixel) & Smartwatch.
* **Action:** * Phone vibrates/sounds the "Wednesday" custom alert.
    * Notification Display: Shows the "Glance" text and "Read Summary" button.
    * Smartwatch: Mirrors the "Glance" text for a quick wrist-check.

### 4. THE VOICE LOOP (VUI Interaction)
* **Actor:** User & Smartphone TTS/STT.
* **Action:**
    * **User:** Taps "Read Summary" or triggers via "Hey Google, open Wednesday."
    * **System (TTS):** Reads the "Summary" field aloud.
    * **System (VUI):** Plays a "Listen" chime and opens the microphone for 10 seconds.
    * **User:** Speaks command (e.g., "That looks good, commit the changes").

### 5. COMMAND RETURN (The Feedback Loop)
* **Actor:** Wednesday Middleware to AI Agent.
* **Action:** * Smartphone converts speech to text (STT).
    * Middleware receives the text and hits the `callback_url` provided in Step 1.
    * AI Agent receives the new prompt and resumes work.

---

## 🛠️ Error Handling & Edge Cases

| Scenario | System Response |
| :--- | :--- |
| **No Voice Input** | App times out after 10s and closes the mic; sends "No response" log. |
| **Network Loss** | Middleware retries push 3 times before flagging a delivery failure. |
| **Invalid Callback** | If Agent doesn't provide a URL, the "Reply" button is disabled. |
| **High Priority** | If `priority: high`, the phone bypasses "Do Not Disturb" (if permitted). |