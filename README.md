# 🌸 Her Garden: "she loves flowers… so I coded her a garden that never wilts"

A 20-second 3D animated reel built entirely with code — no video editing, no design tools, just React and Three.js.

The camera spirals down from the sky into a valley of 950 real flowers, watches golden hour melt into a blue night, and ends with fireflies writing "for you" in the air with glowing hearts.

## 🌐 Live Demo

👉 [akshaylinson.github.io/garden_for_her](https://akshaylinson.github.io/garden_for_her/)

| URL | What you see |
|---|---|
| `/` | Interactive garden — scroll to walk, click a flower |
| `/?reel` | The reel fullscreen |
| `/?reel&code` | The reel with code typing below |

Add `&q=medium` or `&q=low` if it runs slow on your device.

## ✨ What's in it

- 950 flowers (rose, peony, tulip, ranunculus, marigold, lotus, lavender, mogra) — each with a glowing night twin
- 200,000 blades of grass
- Full day → golden hour → sunset → night sky transition
- A rising moon, stars, and drifting fireflies
- Fireflies fly in and write "for you" with little glowing hearts at the end
- The reel loops every 20 seconds automatically

## 🛠 Tech Stack

- [React](https://react.dev/) + [React Three Fiber](https://docs.pmnd.rs/react-three-fiber)
- [Three.js](https://threejs.org/)
- [Vite](https://vitejs.dev/)
- Deployed on GitHub Pages

## 🚀 Run locally

You need **Node.js 18+**.

```bash
git clone https://github.com/Akshaylinson/garden_for_her.git
cd garden_for_her
npm install
npm run dev
```

Then open `http://localhost:5173` in Chrome.

## 📦 Deploy

```bash
npm run deploy
```

Builds and pushes to the `gh-pages` branch automatically.

## 🗂 Project Structure

```
src/
├── night/
│   ├── Reel.jsx          # camera, timeline, titles
│   ├── tod.js            # time of day logic
│   ├── DayNightFlowers.jsx
│   ├── RealGrass.jsx
│   ├── FireflyHearts.jsx # fireflies + "for you"
│   ├── NightGrade.jsx    # moonlight colour grade
│   └── CodeEditor.jsx    # the typing code overlay
├── world/                # terrain, sky, atmosphere
└── garden/               # photo flowers
public/
├── garden/atlas.webp
└── night/daynight-atlas.png
```

## 🎨 Customise it

| What | Where |
|---|---|
| Words the fireflies write | `src/night/FireflyHearts.jsx` → `text = 'for you'` |
| The POV text at the start | `src/night/Reel.jsx` → `ReelOverlay` |
| Day/night timing & colours | `src/night/tod.js` → `todAt` |
| Camera move | `src/night/Reel.jsx` → `camPose` |
| Flowers | `public/night/daynight-atlas.png` |

## 📹 Export as MP4 (optional)

```bash
pip install playwright imageio-ffmpeg
playwright install chromium
python render.py
```

Outputs `her_garden_reel.mp4` at 1080×1920, 30fps.
