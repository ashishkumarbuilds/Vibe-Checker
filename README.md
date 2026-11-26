# Vibe-Checker
AI-powered mood-to-song recommender built with Vanilla JS &amp; Google Gemini API, featuring Hinglish support, dynamic mood theming, and one-click Spotify links.
# 🎧 Vibe Tuner

An AI-powered mood-to-song recommendation web app that turns any moment—in English or Hinglish—into a curated 8-track playlist with one-click Spotify links.

🔗 **Live Demo:** [https://ashishkumarbuilds.github.io/vibe-tuner/](https://ashishkumarbuilds.github.io/vibe-tuner/)

---

## ✨ Features

- **Google Gemini AI Recommendations:** Uses the Gemini REST API (`gemini-3.5-flash-lite`) with structured JSON output (`responseMimeType: "application/json"`) for fast, accurate song picks.
- **English & Hinglish Prompts:** Understands natural moments like *"night study"*, *"baarish aur chai"*, *"long bus ride"*, or *"gym pump"*.
- **Multi-Language Filter:** Switch between Any Mix, Hindi, Punjabi, English, or Instrumental.
- **Dynamic Mood Theming:** Automatically adapts the UI color palette and dark/light mode to match the detected mood.
- **One-Click Spotify Search:** Jump straight to any recommended track or matching Spotify playlists.
- **Offline Fallback Engine:** Includes a built-in 90+ song library so the app works immediately even without an API key or internet connection.
- **Privacy-First (BYOK):** Your Gemini API key is stored locally in your browser's `localStorage` and is never sent to any third-party server.

---

## 🚀 How to Use AI Recommendations

1. Open the [Live Demo](https://ashishkumarbuilds.github.io/vibe-tuner/).
2. Get a free API key from [Google AI Studio](https://aistudio.google.com/apikey) (no billing required).
3. Click **Add Gemini API Key** in the app, paste your key, and click **Save**.
4. Type your mood or pick a quick chip to get fresh AI-curated songs.

---

## 🛠️ Tech Stack

- **Frontend:** HTML5, CSS3 (Custom Properties, Responsive Grid, Animations), Vanilla JavaScript (ES6+)
- **AI Integration:** Google Gemini API (`fetch` + `AbortController`)
- **Storage:** Browser `localStorage` (API key & language preference)

---

## 💻 Run Locally

No build tools or dependencies required.

```bash
git clone [https://github.com/ashishkumarbuilds/vibe-tuner.git](https://github.com/ashishkumarbuilds/vibe-tuner.git)
cd vibe-tuner
```

Open `index.html` directly in your browser.

---

## 📄 Disclaimer

This project is not affiliated with or endorsed by Spotify. "Find on Spotify" opens standard Spotify search links.
