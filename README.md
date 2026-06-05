# 🥷 Ninja Fruit Cutter

> A browser-based Fruit Ninja game controlled by your **bare hands** — no controller, no app, no install needed.  
> Just open the HTML file in Chrome, allow camera access, and start slicing! ✂️🍎

---

## 🎮 Live Demo

Download `ninja-fruit-cutter.html` → open in **Chrome or Edge** → allow camera → play instantly.

No server. No dependencies. No build tools. Just one file.

---

## 📸 How It Looks

| Start Screen | Blade Mode | Game Over |
|---|---|---|
| Camera fills the screen, show your hand to reveal START button | Point one finger → orange slash trail appears | Miss 10 fruits or hit a bomb → score shown |

---

## ✨ Features

- 🖐️ **Real-time hand tracking** powered by Google MediaPipe Hands AI
- ☝️ **One finger = blade** — point your index finger to activate slice mode
- ✋ **Open hand = safe** — fruits pass through harmlessly
- 🎯 **Finger hover to START** — hover your fingertip over the START button to trigger it (no mouse needed)
- 🍎 **10 fruit types** — Apple, Orange, Lemon, Grapes, Strawberry, Mango, Peach, Pineapple, Kiwi, Cherry
- 💣 **Bombs** — slice one and it's instant game over
- ✨ **Rich slice effects** — juice particles, glitter sparks, shockwave rings, fruit halves flying apart
- 🔥 **Combo system** — slice multiple fruits quickly for x2 and x3 score multipliers
- 📈 **Progressive difficulty** — fruits spawn faster and more frequently as your score grows
- 📷 **Webcam as background** — your live camera feed fills the entire screen
- 🖱️ **Mouse/touch fallback** — works without camera too (hold click or touch to slice)

---

## 🚀 Getting Started

### Option 1 — Direct Download (Easiest)
1. Download `ninja-fruit-cutter.html` from this repo
2. Double-click the file to open in your browser
3. Click **Allow** when the browser asks for camera permission
4. Show your hand to the camera — the START button will appear
5. Hover your index finger over the START button to begin
6. Point **one finger** to slice fruits!

### Option 2 — Clone the Repo
```bash
git clone https://github.com/YOUR_USERNAME/ninja-fruit-cutter.git
cd ninja-fruit-cutter
# Then just open ninja-fruit-cutter.html in your browser
```

> ⚠️ **Best experience in Google Chrome or Microsoft Edge.**  
> Firefox may have limited MediaPipe support.

---

## 🕹️ How to Play

### Controls

| Gesture | Action |
|---|---|
| ☝️ One finger extended | **Blade ON** — swipe to slice fruits |
| ✋ All fingers open | **Blade OFF** — fruits pass through |
| 🖱️ Hold mouse click + drag | Blade ON (fallback without camera) |
| 👆 Touch + drag | Blade ON (mobile fallback) |

### Rules

- Fruits launch upward from the bottom of the screen
- Slice them before they fall back down
- **Miss 10 fruits** → Game Over
- **Slice a bomb** → Instant Game Over
- The more you score, the faster and more fruits appear

### Scoring

| Action | Points |
|---|---|
| Slice a common fruit 🍎🍊 | +1 |
| Slice a rare fruit 🍋🍇🥭🥝🍑 | +2 |
| Slice a special fruit 🍓🍍🍒 | +3 |
| 3× Combo | ×2 multiplier |
| 5× Combo | ×3 multiplier |
| Hit a bomb 💣 | Game Over |

---

## 🧠 How the Hand Tracking Works

This game uses **Google MediaPipe Hands** running entirely in your browser — no data is ever sent to any server.

### Detection Pipeline

```
Webcam feed
    ↓
MediaPipe Hands (AI model, runs locally in browser)
    ↓
21 hand landmarks detected per frame
    ↓
Finger extension counted using two methods:
  1. Y-position: fingertip higher than mid-knuckle?
  2. Wrist distance: fingertip 1.8x farther from wrist than knuckle?
    ↓
1–2 fingers extended = BLADE MODE
3+ fingers extended  = SAFE MODE
    ↓
Index fingertip (landmark #8) position mapped to screen
    ↓
Slash trail points recorded and tested against fruits
```

### Fast Motion Fix

MediaPipe runs at ~15–20 fps which means fast hand swipes create large gaps between detected points. The game solves this with:

- **Sub-point interpolation** — fills in a point every 12px between frames
- **Segment-based collision** — tests fruit against the full LINE between points, not just the tip
- **40-point trail history** — stores enough history to cover a full fast swipe
- **+20px hitbox buffer** — slightly generous hit detection so fast slices feel satisfying

### Start Button Finger Click

On the start screen a glowing dot follows your index fingertip. Hold it over the circular START button — a green progress ring fills up over ~1 second and auto-triggers the game. This means you never need to touch your keyboard or mouse.

---

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| **HTML5 Canvas** | All game rendering (fruits, particles, trail) |
| **Vanilla JavaScript** | Game engine, physics, collision detection |
| **CSS3** | UI screens, animations, transitions |
| **MediaPipe Hands** | Real-time hand landmark detection |
| **MediaPipe Camera Utils** | Webcam capture and frame feeding |
| **Google Fonts** | Zen Dots (scores/HUD) + Noto Sans JP (UI) |

No frameworks. No npm. No bundler. Pure HTML + CSS + JS in **one single file**.

---

## 📁 Project Structure

```
ninja-fruit-cutter/
│
├── ninja-fruit-cutter.html   ← The entire game (single file)
└── README.md                 ← This file
```

Everything — HTML, CSS, JavaScript, game engine, physics, hand tracking setup — lives inside that one HTML file. Open it and it works.

---

## ⚙️ Configuration (for developers)

Inside the `<script>` section you can tweak these values:

```javascript
// Difficulty
const MAX_MISSED = 10;       // How many fruits you can miss before game over
this.gravity = 0.38;         // How fast fruits fall back down
const spd = 18 + Math.random() * 10;  // Launch speed of fruits

// Hand tracking sensitivity
minDetectionConfidence: 0.5  // Lower = detects more hand poses (less accurate)
minTrackingConfidence: 0.4   // Lower = keeps tracking during fast motion

// Slice detection
const hit = (f.r + 20) * (f.r + 20);  // Hitbox size (radius + buffer)

// Finger click speed
const HOLD_FRAMES = 25;      // Frames to hold over START button (~1 second)
```

---

## 🌐 Browser Compatibility

| Browser | Support |
|---|---|
| ✅ Google Chrome | Full support (recommended) |
| ✅ Microsoft Edge | Full support |
| ⚠️ Firefox | Partial (MediaPipe may be slow) |
| ⚠️ Safari | Limited WebRTC support |
| 📱 Chrome Mobile | Works with touch fallback |

> Camera access requires **HTTPS** or **localhost**. Opening the file directly from disk (`file://`) works in Chrome with local file permissions.

---

## 🔒 Privacy

- Your camera feed **never leaves your device**
- MediaPipe runs the AI model **100% locally in your browser**
- No video is recorded, stored, or transmitted anywhere
- No backend, no database, no analytics

---

## 🐛 Known Issues & Fixes

| Problem | Fix |
|---|---|
| Hand not detected | Make sure you have good lighting facing your hand |
| Fruits hard to see | The game draws solid colored circles behind each fruit — if they still blend in, improve room lighting |
| Slice not registering | Use a deliberate sweeping motion; very tiny movements may not cross the fruit hitbox |
| Camera permission denied | Go to browser settings → Site permissions → Camera → Allow |
| Game runs slow | Close other tabs; MediaPipe is GPU-accelerated but needs resources |

---

## 🚧 Future Ideas

- [ ] High score leaderboard (localStorage)
- [ ] Multiple game modes (Zen mode, Arcade mode)
- [ ] Two-hand support (slice with both hands)
- [ ] Custom fruit skins
- [ ] Sound effects and background music
- [ ] Multiplayer via WebRTC

---

## 🙏 Credits

| Tool | Credit |
|---|---|
| Hand AI | [MediaPipe Hands by Google](https://google.github.io/mediapipe/solutions/hands) |
| Fonts | [Google Fonts — Zen Dots & Noto Sans JP](https://fonts.google.com) |
| Inspired by | Fruit Ninja by Halfbrick Studios |

---

## 📄 License

This project is open source under the **MIT License** — feel free to use, modify, and share it.

```
MIT License — do whatever you want, just keep the credit. 🥷
```

---

<div align="center">

**Made with ☕ and a lot of finger-pointing**

⭐ Star this repo if you enjoyed slicing fruits with your bare hands!

</div>
