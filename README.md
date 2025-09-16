# 🎉 PROMPTER

A neon‑bright, fast‑paced party guessing game for the browser. Players take turns as the **guesser** while teammates give hints to make them guess prompts from random categories before time runs out.

## ✨ Features
- ⚡ High‑energy rounds with timer, scores, and bouncy sound effects
- 📁 Load your own category data (JSON) or use the embedded demo set
- 🧠 Difficulty (Easy/Hard) and optional bonus challenges
- 👥 2–20 players with live score tracking and round history
- 🌓 Light/Dark theme, local storage for players & last JSON
- ⌨️ Keyboard controls for speedy play

## 🚀 Quick Start
1. Open **`prompter.html`** in any modern browser (no server needed).
2. Click **Upload Data File** and select **`categories.json`** _or_ choose **Use Embedded Demo**.
3. Add 2–20 players, set **Timer**, **Difficulty**, and **Bonus** frequency.
4. **Start Game** → Pick a **Guesser** → Choose a **Category** → Play!

## ⌨️ Keyboard Controls
- **→ / Space** — Got It
- **↓ / S** — Skip
- **P** — Pause
- **Esc** — End

## 📚 Data Format
Supply a JSON file with categories and prompts:
```json
{
  "categories": {
    "animals": {
      "name": "Animals",
      "prompts": ["Elephant", "Tiger", "Penguin"]
    },
    "bollywood_movies": {
      "name": "Bollywood Movies",
      "prompts": ["3 Idiots", "Lagaan", "DDLJ"]
    }
  }
}
```
> Tip: Every category must have a unique key, a display **name**, and a **prompts** array.

## 🧩 Game Flow
- Choose a **Guesser** (they look away during category selection).
- Teammates give hints (no saying the word!) while the timer runs.
- Use **Got It** / **Skip**; results and scoreboard update automatically.

## 🛠️ Files
- **`prompter.html`** — single‑file app (UI, logic, audio)
- **`categories.json`** — optional external data file (customizable)

## 👤 Credits
Developed by **Saumyak Mukherjee, 2025** (with the help of ChatGPT and Claude).

---
Have ideas for new categories or house rules? Add them to `categories.json` and play! 🎈
