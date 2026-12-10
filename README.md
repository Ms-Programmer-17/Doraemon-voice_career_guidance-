# 🔔 Doraemon: Your Voice-First Career Friend

A voice-first career guidance web app for Indian college students. Talk or type about what you enjoy, and it suggests realistic career paths, practical first steps and one 20-minute task for today.

It supports **English, తెలుగు, हिंदी and தமிழ்**.

## ✨ Features

- 🎤 **Voice conversation** using the browser's speech recognition and text-to-speech
- 🔁 **Hands-free auto-listen**, so you don't need to tap the mic after every reply
- 🌐 **4 languages** for greetings, replies and quick-start chips
- 🎭 **3 conversation styles:** Gentle, Funny and Strict
- 🗣️ **Female or male voice** preference (depends on the voices on your device)
- 🧠 **Local memory** of your name, studies, interests and chat history
- 🎯 **14 interest areas** matched to job roles and first steps
- ⏱️ **20-minute focus timer** for the daily task
- 🤖 **Optional Gemini AI mode** for open-ended conversations
- ⌨️ **Text input** when voice isn't available

## 🧭 Interest Areas

Technology, Painting & Design, Cooking, Farming, Sports, Teaching, Business, Healthcare, Engineering, Writing, Music & Media, Finance, Social Work and Gaming.

## 🛠️ Built With

- HTML5, CSS3 and JavaScript (no framework)
- [Tailwind CSS](https://tailwindcss.com/) (CDN)
- [Lucide Icons](https://lucide.dev/)
- Google Fonts (Inter and Noto Sans)
- Web Speech API
- localStorage
- Gemini API (optional)

## 🚀 Getting Started

No installation or build step is needed.

1. Download or clone this repository.
2. Make sure the main file is named `index.html`.
3. In the project folder, start a local server:

   ```bash
   python -m http.server 8000
   ```

4. Open `http://localhost:8000` in Chrome or Edge.
5. Allow microphone access when asked.

An internet connection is needed to load the styles, icons and fonts.

## 💬 How to Use

1. Choose your language, style and voice.
2. Tap the mic or type a message.
3. Share your name, what you study and what you enjoy.
4. Check the suggested careers and steps.
5. Start the timer and finish your 20-minute task.

Example: *"Hi, I'm Ravi, final year BSc. I enjoy cooking and farming."*

## 🤖 Optional Gemini Mode

Click **Built-in Mode** at the top, paste your Gemini API key and save. If the request fails, the app falls back to the built-in replies.

> ⚠️ The key is stored in your browser's localStorage. Don't use this on a shared computer, and never commit your key to GitHub. For a public production app, call the API through a backend server.

## 🔒 Privacy

- Your profile and chat history are saved in your browser. **Reset Memory** deletes them.
- Speech recognition may send audio to the browser provider's servers.
- In Gemini mode, your message and profile details (name, studies, interests) are sent to Google.

## ⚠️ Known Limitations

- Voice recognition support varies by browser.
- Some devices don't have Telugu, Hindi or Tamil voices.
- Job titles, steps and daily tasks are in English, even when another language is selected.
- Built-in mode relies on keyword matching, so it can misread a message.
- Career suggestions are a starting point and do not guarantee a job.

## 🔮 Future Improvements

- Translate career details into all four languages
- Improve interest and name detection
- Add a secure backend for the API key
- Track daily task streaks

## 👩‍💻 Author

**Anitha, uma**

## 📌 Disclaimer

This is a non-commercial educational project. Doraemon is a character owned by its respective rights holders, and this project is not affiliated with or endorsed by them.
