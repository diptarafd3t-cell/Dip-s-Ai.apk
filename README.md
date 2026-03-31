# 🤖 D-Ai: The Future of Creation

![D-Ai Banner](https://drive.google.com/file/d/11kldtkrzZXpBFiiy6bLFGDqN5yBasaG0/view?usp=drivesdk)
![Tech](https://img.shields.io/badge/Stack-React%2019%20%2B%20Firebase-orange?style=for-the-badge)
![Design](https://img.shields.io/badge/Design-Glassmorphism-cyan?style=for-the-badge)

**D-Ai** is a powerful, mobile-first AI-driven web application designed for high-intelligence assistance and creative media generation. From generating cinematic videos to composing high-fidelity music, D-Ai brings the power of Google's latest models into a single, sleek interface.

---

## 🚀 Key Features

### 🖼️ Wallpaper & Visual Engine
*   **Vibe-Based Generation:** Create unique 9:16 mobile wallpapers by describing a "vibe" (e.g., *Cyberpunk Neon Rain*).
*   **Remix System:** Use existing images as style references for new variations.
*   **Full-Screen Preview:** Optimized for mobile displays with high-resolution detail.

### 🤖 Intelligent Assistant
*   **Deep Reasoning:** Powered by `gemini-3.1-pro` for multi-turn, complex conversations.
*   **Real-World Grounding:** Integrated with **Google Search** and **Google Maps** for real-time accuracy.
*   **Persistent Memory:** Chat history is securely synced via Firebase Firestore.

### 🎵 Creative Suite
*   **Music (Lyria):** Generate 30s clips or full tracks with high-fidelity audio.
*   **Video (Veo):** Transform text prompts into cinematic video clips.
*   **Speech (TTS):** D-Ai communicates via a clear digital voice using `gemini-2.5-flash-tts`.

### 🎙️ Voice Interaction
*   **Wake Word "007":** Hands-free activation for voice-led assistance.
*   **Digital Aesthetic:** Features a dark-themed UI using **Space Grotesk** and **JetBrains Mono** fonts for a modern developer vibe.

---

## 🛠️ Tech Stack

| Layer | Technology |
| :--- | :--- |
| **Frontend** | React 19, Vite, Tailwind CSS 4, Framer Motion |
| **Backend** | Firebase (Auth, Firestore) |
| **LLM (Chat)** | `gemini-3.1-pro-preview` |
| **Image Gen** | `gemini-3.1-flash-image-preview` |
| **Audio/Video** | `lyria-3-pro` & `veo-3.1-fast` |

---

## ⚙️ Installation & Setup

1. **Clone the Repository**
   ```bash
   git clone [https://github.com/your-username/D-Ai.git](https://github.com/your-username/D-Ai.git)
   cd D-Ai
