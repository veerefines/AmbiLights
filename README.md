# 🌈 AmbiLights

**Make the wall behind your monitor glow with the colours on your screen.**

AmbiLights is a do-it-yourself ambient lighting project for PCs. An LED strip sits on the back of your monitor, and its lights follow the colours at the edges of whatever you are watching or playing. The light spills onto the wall around the screen, so the picture feels bigger and more immersive.

---

## 💡 What it does

- 🎬 **Films feel bigger.** A sunset on screen turns the wall orange too.
- 🎮 **Games feel more immersive.** Explosions, neon cities and skyboxes reach past the edges of the monitor.
- 👀 **Easier on the eyes.** A soft light behind the screen reduces the harsh contrast of a bright monitor in a dark room.

## ⚙️ How it works

```
 Your screen ──► read the colours along each edge
                         │
                         ▼
              average them into a few zones
                         │
                         ▼
     send each zone's colour to the matching LEDs
                         │
                         ▼
          the wall behind the monitor lights up
```

1. The PC looks at the pixels along the top, bottom, left and right edges of the screen.
2. Each edge is split into small zones, and every zone gets one average colour.
3. Those colours are sent to an LED strip stuck to the back of the monitor, one LED group per zone.
4. This repeats many times a second, so the lights keep up with what is on screen.

## 🚧 Project status

This repository is the home for the AmbiLights build. The wiring guide, parts list and sync code will be added here as the project grows.

Want to follow along or build your own? ⭐ Star the repo to get updates, or open an issue with your questions and ideas.
