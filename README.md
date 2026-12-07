# 🦊 CodeCritters Quest

A playful, kid-friendly coding website designed for **Grade 1–3 beginners** (including early readers!). Students pick an animal buddy, solve colorful grid coding puzzles with visual blocks and audio read-aloud, save their own progress, adjust difficulty anytime, and cheer on their friends live!

---

## ✨ Features for Grade 1–3 Students

1. **Kid-Friendly Accounts & Saved Progress**
   - Visual **Profile Picker** with animal buddies (🦊, 🐼, 🦖, 🐶, 🐱, 🐸, 🦁, 🐰).
   - Optional **2-Picture Secret Key** (tap 2 fun emojis instead of typing passwords) or **1-Tap Play** for young learners.
   - Pre-seeded demo classmates (**Maya** `MAY-12`, **Leo** `LEO-24`, **Zoe** `ZOE-33` — Maya's key `🍓🚀`, Leo's `🍎⭐`, Zoe's `🌈🐱`).
   - All stars, gems, unlocked hats/gear, badges, and per-level progress are saved in SQLite (`data/codecritters.db`).

2. **3 Adjustable Difficulty Tiers (Changeable Anytime!)**
   - **🌱 Easy (Grade 1):** Compass Arrow blocks (`⬆️ Up`, `⬇️ Down`, `⬅️ Left`, `➡️ Right`, `🦘 Hop`), gentle mazes, and intro Repeat loops.
   - **🚀 Medium (Grade 2):** Robot Turn blocks (`⬆️ Forward`, `↩️ Turn Left`, `↪️ Turn Right`, `🦘 Hop`) and Repeat Loops (`🔁 ×2 / ×3 / ×4`).
   - **🏆 Hard / Challenge (Grade 3+):** Keys 🔑 & Locked Gates 🚧, Magic Portals 🌀, and efficiency par challenges!

3. **Designed for Early Readers**
   - Large icons + short labels on every block and button.
   - **🔊 Read Aloud** button on screens, level goals, hints, and encouragement messages (using browser speech synthesis + playful Web Audio sound effects).
   - **🐢 Slow / 🐇 Fast** playback toggle so kids can watch each block light up step by step.

4. **Friends Clubhouse & Creative Level Maker**
   - **Live Friends Leaderboard** powered by Server-Sent Events (`/api/events`) so classmates see progress update in real time across devices!
   - **High-Fives & Cheers** (`🙌`, `🎉`, `⭐`) to encourage friends safely without text chat.
   - **Friend Codes** (e.g., `LEO-24`) to add best friends.
   - **🎨 Make Level:** Students paint their own 5×5 puzzle maps and share them with friends!

---

## 🚀 How to Run Locally

```powershell
cd "kids-coding-quest"
npm install
npm start
```

Then open:
- **Student Game Site:** `http://localhost:3000` (or share the local Wi-Fi IP printed in the terminal so students on tablets/laptops on the same Wi-Fi can play together!)
- **Teacher Command Center (Super-Account):** `http://localhost:3000/teacher`
  - Default login: Username `teacher` · Password `teach123` (changeable in Settings)
  - Add, edit, or remove student accounts, reset forgotten picture keys, award bonus gems, observe live classroom progress & 24-level matrices, record observation notes, and print/export CSV or PDF progress reports!

---

## ☁️ Deploy to Netlify

This project is pre-configured for **Netlify** using:
- [netlify.toml](file:///c:/Users/Bintang/Downloads/Maps%20Project/kids-coding-quest/netlify.toml) (`publish = "public"`, `functions = "netlify/functions"`, redirects `/api/*` and `/teacher`)
- [netlify/functions/api.mjs](file:///c:/Users/Bintang/Downloads/Maps%20Project/kids-coding-quest/netlify/functions/api.mjs) powered by **Netlify Blobs (`@netlify/blobs`)** — no external database setup required!

### Option A: Deploy via GitHub + Netlify Dashboard
1. Push the `kids-coding-quest` folder to a GitHub repository.
2. In Netlify, click **Add new site -> Import an existing project**.
3. If `kids-coding-quest` is inside a parent repo, set **Base directory** to `kids-coding-quest` (otherwise leave blank).
4. Netlify automatically detects `netlify.toml` (`Publish directory: public`, `Functions directory: netlify/functions`). Click **Deploy site**!

### Option B: Deploy via Netlify CLI
```powershell
cd "kids-coding-quest"
npm install
npx netlify-cli login
npx netlify-cli init
npx netlify-cli deploy --prod
```

*(Optional)* Set an environment variable `SESSION_SECRET` in Netlify Site Settings for custom cookie signing, though a persistent secret is automatically generated in Netlify Blobs if omitted.
