# 🧠 WhatsApp AI Health Assistant (n8n + Gemini + Google APIs)

A personal AI-powered health assistant built using **n8n**, **Google Fit**, **Weather API**, **Google Calendar**, **Gemini AI**, and **WhatsApp Cloud API**.  
The workflow collects daily health and context data, generates personalized coaching insights using Gemini AI, and sends them directly to WhatsApp.

---

## 🚀 Features

- 📊 Fetches **daily health metrics** from Google Fit  
  - Steps  
  - Heart Rate  
  - Sleep (when available)
- 🌦️ Retrieves **current weather conditions**
- 📅 Reads **upcoming calendar events**
- 🤖 Uses **Gemini AI** to act as a friendly health coach
- 💬 Sends a **personalized daily summary to WhatsApp**
- ⏰ Can be triggered manually or scheduled via Cron

---

## 🧩 Workflow Overview

Manual Trigger / Cron  
→ Google Fit (Steps)  
→ Google Fit (Heart Rate)  
→ Google Fit (Sleep)  
→ Weather API  
→ Google Calendar  
→ Data Normalization  
→ Prompt Builder  
→ Gemini AI  
→ WhatsApp Cloud API

---

## 🛠️ Tech Stack

| Component | Technology |
|---------|------------|
| Orchestration | n8n (Cloud – Free) |
| Health Data | Google Fit API |
| Weather | MET / YR Weather API |
| Calendar | Google Calendar API |
| AI Model | Gemini 2.0 Flash |
| Messaging | WhatsApp Business Cloud API |

---

## 🔐 Credentials Required

### Google OAuth2 (Fit + Calendar)

Scopes:
- https://www.googleapis.com/auth/fitness.activity.read
- https://www.googleapis.com/auth/fitness.sleep.read
- https://www.googleapis.com/auth/fitness.heart_rate.read
- https://www.googleapis.com/auth/calendar.readonly

### Gemini API
- Generative Language API enabled
- Model: models/gemini-2.0-flash

### WhatsApp Cloud API
- Meta Developer Account
- WhatsApp Business App
- Test number or production number

---

## 📤 Sample WhatsApp Output

Great job hitting your step goal today!  
Try to get closer to 7 hours of sleep tonight.  
Bundle up and stay active — you’re doing great! 💪

---

## 👤 Author

**Deepika Elangovan**  
Built with ❤️ using n8n, Gemini AI, and Google APIs
