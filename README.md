# # 🎮 Game Hub

A tiny arcade app with two original HTML5 games. No installs, no sign-ups, no dependencies. Just open it and play.

**▶️ Play now:** `[[Play](https://gamesetw.github.io/Flip-blob/)]`

---

## 🕹️ Games

### 🍯 Laddoo Loot
A naughty monkey is throwing mithai! Slide your thali and catch as many sweets as you can.

- 🟠 **Laddoo:** points (chain 5 in a row for a combo, up to x8)
- ⭐ **Golden laddoo:** 5 points
- 🌶️ **Chilli:** lose a life
- ☕ **Chai:** slow motion
- 🧲 **Magnet:** pulls sweets to your thali
- 🛡️ **Shield:** blocks one chilli
- ❤️ **Heart:** extra life
- 🌧️ **Laddoo Rain** and 🔥 **Chilli Storm** waves, plus a day and night sky with fireworks

**Controls:** drag your finger or mouse, or use the ← → keys.

### 🫧 Flip Blob
One rule: **tap to flip gravity.** Your blob runs forever, so dodge the spikes and grab the stars.

- 🔺 One spike hit and it's game over
- ⭐ Stars give bonus points
- Crazy events every few seconds: 🚀 Turbo, 🪩 Disco (stars x3), 🌙 Moon gravity, 🔬 Tiny blob

**Controls:** tap anywhere, click, or press Space.

---

## 🚀 Run it locally

No build step needed.

```bash
git clone https://github.com/YOUR-USERNAME/game-hub.git
cd game-hub
```

Then open `index.html` in your browser.

## 🌐 Deploy on GitHub Pages

1. Push `index.html` to a public repository.
2. Go to **Settings → Pages**.
3. Under **Source**, choose **Deploy from a branch**, then select `main` and `/ (root)`.
4. Click **Save**. Your link will be live in a minute or two.

## 🧱 Tech

- Plain HTML, CSS and JavaScript (single file)
- Canvas 2D rendering
- Web Audio API for sound effects
- `localStorage` for saving best scores
- Both games are embedded inside the hub, so only `index.html` is needed

## 📱 Use it like an app

Open the page on your phone, then use your browser menu and choose **Add to Home Screen**.

## 📁 Project structure

```
game-hub/
├── index.html   # Game Hub + both games
└── README.md
```

## 📄 License

Choose a license for your project (for example MIT) and add a `LICENSE` file.

---

Made with ❤️ and a lot of laddoos.
