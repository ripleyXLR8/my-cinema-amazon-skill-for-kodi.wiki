# 🎬 Welcome to the My Cinema Wiki

**My Cinema** is a dockerized Amazon Alexa Skill designed to provide intelligent voice control for your Kodi media center. By leveraging **TMDB Helper** as an abstraction layer, it allows you to start movies and TV shows using your favorite video player add-on (like Fen Light).

## ✨ Why My Cinema?

Unlike basic remote control skills, My Cinema acts as a smart middleware bridging Amazon Alexa, Trakt.tv, TheMovieDB, and your local Kodi instance. 

With its major **2.0 update**, the project introduces a modern Web UI Control Panel, making deployment and monitoring easier than ever.

## 🚀 Key Features

* **🗣️ Voice-Activated Playback:** Launch movies or specific episodes using natural language (English & French supported).
* **🧠 Smart Resume (Trakt.tv):** Ask to *"Resume [Show]"*, and the skill will automatically fetch your *Next Up* episode from your Trakt history and play it.
* **🖥️ Web UI Dashboard:** Monitor your TMDB API status, Kodi connectivity, and authorize your Trakt account without writing a single manual API request.
* **⚡ Intelligent Power Management:** The skill ensures your device is awake before sending playback commands:
  * **Android TV (Nvidia Shield):** Uses Wake-on-LAN (WoL) and ADB Wakeup commands.
  * **LibreELEC / OpenELEC:** Uses native Kodi JSON-RPC and HDMI-CEC.
* **🛠️ Fen Light Auto-Patcher:** Includes an automated background task (via ADB or SSH) that patches the Fen Light add-on to allow external library calls, ensuring your skill works even after the add-on is updated.

## 📱 Platform Support

My Cinema is optimized for two main ecosystems:
1. **Android TV** (Focus on Nvidia Shield TV) - Controlled via ADB & WoL.
2. **LibreELEC / OpenELEC** (Focus on Raspberry Pi) - Controlled via SSH & native Kodi API.

## 📚 Where to start?

Follow our step-by-step guide to get your skill running:

1. [Prerequisites](1.-Prerequisites)
2. [Kodi & TMDB Helper Setup](2.-Kodi-&-TMDB-Helper-Setup)
3. [Docker Deployment](3.-Docker-Deployment)
4. [Trakt & Alexa Configuration](4.-Trakt-&-Alexa-Configuration)
5. [Voice Commands](5.-Voice-Commands)

---
*Built with ❤️ and Vibe Coding (Google Gemini).*