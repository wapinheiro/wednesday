
# Project Wednesday: Implementation Roadmap

This document serves as the master sequence for building the Wednesday Middleware and Mobile ecosystem.

---

## 🏔️ Phase 1: Minimal Viable Middleware (MVM)
**Goal:** Establish the core webhook and push notification pipeline.

### 1.1 Backend Infrastructure (GCP)
- [ ] Initialize `/middleware` project with Python 3.12+
- [ ] Implement `POST /v1/notify` Cloud Function
- [ ] Add API Key validation (X-Wednesday-Key)
- [ ] Implement JSON Schema validation for the `NotificationPayload`

### 1.2 Push Notification Bridge (FCM)
- [ ] Configure Firebase Project for Wednesday
- [ ] Integrate `firebase-admin` SDK into the Cloud Function
- [ ] Map `glance` and `summary` fields to FCM data payload structure

### 1.3 Local Testing Suite
- [ ] Create `scripts/simulate_agent_push.sh` to test the endpoint
- [ ] Set up `functions-framework` for local execution

---

## 📱 Phase 2: Mobile Client Foundation (Flutter)
**Goal:** Create the Android app capable of receiving and displaying alerts.

### 2.1 Project Initialization
- [ ] Scaffold Flutter project in `/mobile_app`
- [ ] Configure Android manifest for high-priority notifications

### 2.2 FCM Integration
- [ ] Integrate `firebase_messaging` package
- [ ] Implement background message handler
- [ ] Basic "Notification Inbox" UI to view historical alerts

---

## 🗣️ Phase 3: The Voice-Command Loop (VUI)
**Goal:** Implement the "listen-and-respond" cycle described in the Interaction Flow.

### 3.1 TTS (Text-to-Speech)
- [ ] Integrate `flutter_tts` package
- [ ] Add "Read Aloud" button to notification alerts
- [ ] Logic to auto-play "Summary" for high-priority alerts

### 3.2 STT (Speech-to-Text) & The "Hot Mic"
- [ ] Integrate `speech_to_text` package
- [ ] Implement 10-second countdown timer after TTS completion
- [ ] Visual indicator for "Wednesday is listening..."

### 3.3 Command Callback
- [ ] Logic to `POST` transcribed text to the `callback_url` provided by the agent
- [ ] Error handling for failed callbacks or empty responses

---

## ⌚ Phase 4: Wearable & Polish
**Goal:** Optimize for Smartwatches and refine the user experience.

### 4.1 Wear OS Mirroring
- [ ] Optimize notification style for wrist-based "Glance" viewing
- [ ] Implement quick-reply buttons on the watch interface

### 4.2 Security & Multi-Tenancy
- [ ] Add JWT-based user authentication for the mobile app
- [ ] Implement per-user webhook endpoint generation
