# 🕰️ Digital Grandfather Clock Engine

[![Live Demo](https://img.shields.io/badge/Live_Demo-hjertis.github.io%2Fmodern--clock-0ea5e9?style=for-the-badge&logo=githubpages&logoColor=white)](https://hjertis.github.io/modern-clock/)
[![License: MIT](https://img.shields.io/badge/License-MIT-22c55e?style=for-the-badge)](LICENSE)
[![TypeScript + Three.js](https://img.shields.io/badge/Frontend-TypeScript%20%2B%20Three.js-3178c6?style=for-the-badge&logo=typescript&logoColor=white)](#)
[![Rust + MQTT](https://img.shields.io/badge/Backend-Rust%20%2B%20Axum%20%2B%20MQTT-f97316?style=for-the-badge&logo=rust&logoColor=white)](#-backend-ingestion-daemon-rust--axum--mqtt)

An open-source, local-first **Digital Grandfather Clock** designed for portrait **1080 × 1920** displays (wall-mounted kiosk screens, Raspberry Pi builds, and Home Assistant smart-home dashboards).

<p align="center">
  <a href="https://hjertis.github.io/modern-clock/">
    <img src="public/og-preview.png" alt="Digital Grandfather Clock — 10 Portrait 2D/3D Themes" width="100%" />
  </a>
</p>

> ### 🚀 [**Launch Live Interactive Demo → `hjertis.github.io/modern-clock`**](https://hjertis.github.io/modern-clock/)
>
> Switch between all **10 built-in 2D/3D themes**, preview `Active` / `Night` / `Sleep` presence modes, and trigger sample doorbell & security notifications directly in your browser.

### ✨ Highlights

- **10 Pluggable Portrait Themes** — From Three.js 3D horology (`Tourbillon 3D`, `Celestial Orrery`, `Chrono-Containment Reactor`) to `Nixie Chronograph`, `PCB-2049`, `Vector CRT Oscilloscope`, `Mariana Abyss`, and `Vienna Classic`.
- **Real Astronomical Ephemeris** — `Celestial Astrolabe & Orrery` computes live planetary & lunar positions via `astronomy-engine`.
- **Epoch-Locked Pendulum Physics** — Drift-free simple harmonic motion synced to true wall-clock time.
- **Procedural Web Audio** — Theme-aware mechanical ticks, chimes, and alert tones.
- **Smart-Home Ready (Rust + MQTT)** — Lightweight Axum daemon bridges Home Assistant, MQTT sensors, and HTTP webhooks directly to the clock's glance notification chamber over WebSockets.
- **Presence & Sleep Modes** — Automatic `Active` / `Night` / `Sleep` scheduling with Screen Wake Lock for 24/7 wall kiosks.

---

## 🎨 Built-in Theme Gallery

<table>
  <tr>
    <td align="center" width="25%">
      <img src="docs/screenshots/orrery_3d.png" alt="Celestial Astrolabe & Orrery 3D" width="100%" /><br />
      <strong>🪐 Celestial Orrery 3D</strong><br />
      <sub>Live planetary ephemeris</sub>
    </td>
    <td align="center" width="25%">
      <img src="docs/screenshots/tourbillon_3d.png" alt="Horological Tourbillon 3D" width="100%" /><br />
      <strong>⚙️ Tourbillon 3D</strong><br />
      <sub>Skeletonized 3D brass movement</sub>
    </td>
    <td align="center" width="25%">
      <img src="docs/screenshots/reactor_3d.png" alt="Chrono-Containment Reactor 3D" width="100%" /><br />
      <strong>☢️ Chrono-Containment Reactor</strong><br />
      <sub>Plasma arc pendulum & glow</sub>
    </td>
    <td align="center" width="25%">
      <img src="docs/screenshots/nixie_hybrid.png" alt="Nixie Chronograph" width="100%" /><br />
      <strong>🔥 Nixie Chronograph</strong><br />
      <sub>IN-18 tubes + walnut regulator</sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="25%">
      <img src="docs/screenshots/pcb_2049.png" alt="PCB-2049 Industrial Silicon" width="100%" /><br />
      <strong>⚡ PCB-2049 / Silicon</strong><br />
      <sub>4-layer ENIG PCB + wafer bob</sub>
    </td>
    <td align="center" width="25%">
      <img src="docs/screenshots/vector_oscilloscope.png" alt="Vector CRT Oscilloscope" width="100%" /><br />
      <strong>📈 Vector CRT Oscilloscope</strong><br />
      <sub>XY Lissajous phosphor scope</sub>
    </td>
    <td align="center" width="25%">
      <img src="docs/screenshots/mariana_abyss.png" alt="Mariana Abyss" width="100%" /><br />
      <strong>🌊 Mariana Abyss</strong><br />
      <sub>Deep-sea caustics & sonar</sub>
    </td>
    <td align="center" width="25%">
      <img src="docs/screenshots/vienna_classic.png" alt="Vienna Classic" width="100%" /><br />
      <strong>🕰️ Vienna Classic</strong><br />
      <sub>Traditional regulator dial</sub>
    </td>
  </tr>
</table>

> Also includes **🟢 Silicon Master // Rev B** (`pcb_2049_emerald`) and **🎛️ Hybrid Analog/Digital** (`hybrid_base`). Want to build your own 2D or 3D theme? See [`documentation/CREATING_THEMES.md`](documentation/CREATING_THEMES.md).

---

## 🏛️ Architecture: Host vs. Skin Pattern

The system strictly decouples the clock engine from visual themes:

```
┌────────────────────────────────────────────────────────┐
│                      HOST ENGINE                       │
│  - Synchronized Master Clock Loop (requestAnimationFrame)│
│  - Simple Harmonic Motion Physics θ(t) = θ_max cos(ωt)  │
│  - Epoch-locked drift-free synchronization              │
│  - Dynamic Placement Engine (left/top/transform-origin)│
│  - Dynamic Notification & Glance Chamber Queue         │
│  - Developer Debug & Calibration HUD (Press H)         │
└──────────────────────────┬─────────────────────────────┘
                           │ Loads theme.json & SVG assets
┌──────────────────────────▼─────────────────────────────┐
│                      SKIN / THEME                      │
│  - themes/<theme-name>/theme.json                      │
│  - Case background (assets/case_back.svg)              │
│  - Dial face with chapter rings (assets/dial.svg)      │
│  - Hour, minute, second hands (assets/hand_*.svg)      │
│  - Pinion cap (assets/cap.svg)                         │
│  - Pendulum assembly & rating bob (assets/pendulum.svg)│
└────────────────────────────────────────────────────────┘
```

---

## 📐 Fixed 1080 × 1920 Canvas Reference

The internal coordinate space is strictly fixed at **1080 × 1920 (portrait)**:

- During development on desktop monitors, CSS containment auto-scales the canvas using hardware-accelerated transforms to fit any viewport while preserving the native 1080 × 1920 internal coordinate system.
- On a native 1080 × 1920 kiosk display or in fullscreen (`F11`), the canvas renders 1:1 pixel-perfect.

### Layered DOM Hierarchy

```
Layer 7: Debug Overlay & Calibration Crosshairs (#debug-crosshairs)
Layer 6: Pinion / Center Cap (#hand-cap)
Layer 5: Clock Hands (#hand-hour, #hand-minute, #hand-second)
Layer 4: Dial Face (#clock-dial)
Layer 3: Dynamic Notification / Glance Chamber (#notification-zone)
Layer 2: Pendulum Assembly (#clock-pendulum) [DIMS when Layer 3 active]
Layer 1: Background Wood Case (#clock-bg)
```

---

## 📜 Theme Manifest Specification (`theme.json`)

Every theme resides in `themes/<theme-name>/` (and mirrored in `public/themes/<theme-name>/`):

```json
{
  "name": "Vienna Classic",
  "version": "1.0.0",
  "author": "Maker",
  "background": "assets/case_back.svg",
  "dial": {
    "image": "assets/dial.svg",
    "center": { "x": 540, "y": 540 }
  },
  "hands": {
    "hour": {
      "image": "assets/hand_hour.svg",
      "pivot": { "x": 20, "y": 280 }
    },
    "minute": {
      "image": "assets/hand_minute.svg",
      "pivot": { "x": 16, "y": 420 }
    },
    "second": {
      "image": "assets/hand_second.svg",
      "pivot": { "x": 8, "y": 420 },
      "mode": "tick"
    },
    "cap": {
      "image": "assets/cap.svg",
      "center": { "x": 25, "y": 25 }
    }
  },
  "pendulum": {
    "image": "assets/pendulum.svg",
    "pivot": { "x": 540, "y": 820 },
    "anchor": { "x": 50, "y": 20 },
    "periodSeconds": 2.0,
    "maxAngleDeg": 6.0
  },
  "notificationZone": {
    "x": 140,
    "y": 1250,
    "width": 800,
    "height": 450
  }
}
```

### Dynamic Placement Engine Math

1. **Dial Alignment**: Centered directly over `dial.center` in canvas coordinates.
2. **Hand Rotation**: Positioned at `left = dial.center.x - pivot.x`, `top = dial.center.y - pivot.y` with `transform-origin: ${pivot.x}px ${pivot.y}px`. The hand rotates precisely around the dial center without drifting.
3. **Pendulum Hinge**: Positioned at `left = pendulum.pivot.x - anchor.x`, `top = pendulum.pivot.y - anchor.y` with `transform-origin: ${anchor.x}px ${anchor.y}px`.
4. **Pendulum Simple Harmonic Motion**:
   $$\theta(t) = \theta_{\max} \cdot \cos\left(\frac{2\pi}{T} \cdot t\right)$$
   where $t$ is locked to true epoch time in seconds, guaranteeing natural, non-drifting harmonic oscillation.

---

## 🔔 Dynamic Notification Chamber & Public API

The engine exposes a public API at `window.clock`:

```javascript
// Trigger a notification (e.g. from Home Assistant, Webhook, or MQTT script)
window.clock.notify({
  title: "Front Doorbell",
  message: "Motion detected at front entrance — package arrived.",
  category: "doorbell", // 'doorbell' | 'alert' | 'calendar' | 'weather' | 'info'
  timeoutMs: 6500,
});

// Toggle between discrete ticking and continuous sweep
window.clock.toggleMode(); // 'tick' or 'sweep'

// Fast forward time by 10x for inspection
window.clock.setTimeMultiplier(10.0);
```

While notifications are displayed in the glance chamber, the pendulum behind it is smoothly dimmed and softly blurred via CSS transitions (`transition: opacity 0.65s, filter 0.65s`).

---

## 🛠️ Developer Debug & Calibration HUD

Press **`H`** on your keyboard (or click the floating pill button) to open the HUD:

- **Live Dial Calibration**: Sliders and numeric inputs to live-tweak `dial.center.x` and `dial.center.y`.
- **Live Pivot Calibration**: Tweak `pivot.x` and `pivot.y` for hour, minute, and second hands.
- **Pendulum Tuning**: Adjust hinge pivot, anchor, oscillation period $T$, and max amplitude $\theta_{\max}$.
- **Alignment Crosshairs**: Toggle red visual crosshairs on dial center, hand pivots, pendulum hinge, and notification boundaries.
- **Interactive Triggers**: "Simulate Doorbell", "Toggle Tick / Sweep", "10x Fast-Forward", and "Copy theme.json" (copies calibrated configuration directly to your clipboard).

---

## 🚀 Getting Started

### 1. Install Dependencies

```bash
npm install
```

### 2. Run the Development Server

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

### 3. Build for Production

```bash
npm run build
npm run preview
```

Output is bundled cleanly into `dist/`.

---

## ⚡ Backend Ingestion Daemon (Rust + Axum + MQTT)

The backend ingestion daemon connects local MQTT sensors/Home Assistant and external HTTP webhooks directly to the portrait frontend over WebSockets.

### Start with Docker Compose

```bash
MQTT_HOST=192.168.1.50 docker compose -f compose.yaml up -d --build
```

### Test Alert Delivery via cURL

```bash
curl -X POST http://localhost:8088/api/notify \
  -H "Content-Type: application/json" \
  -d '{
    "title": "Front Door",
    "message": "Package delivered",
    "category": "doorbell",
    "priority": "normal",
    "durationMs": 8000
  }'
```

_(If `API_TOKEN` is configured, include `-H "Authorization: Bearer <API_TOKEN>"`.)_

### Environment Variables

| Variable                         | Default                                          | Description                                                                                                 |
| :------------------------------- | :----------------------------------------------- | :---------------------------------------------------------------------------------------------------------- |
| `PORT`                           | `8088`                                           | HTTP & WebSocket listen port                                                                                |
| `STATIC_DIR`                     | `./static`                                       | Directory serving the built frontend bundle                                                                 |
| `RUST_LOG`                       | `grandfather_clock_backend=info,tower_http=info` | Structured log filter                                                                                       |
| `API_TOKEN`                      | _(unset)_                                        | Optional Bearer token for `POST /api/notify`, `POST /api/config`, and authenticated `/ws` `register_themes` |
| `ALLOWED_ORIGINS`                | _(unset / same-origin)_                          | Comma-separated CORS & WebSocket `Origin` allowlist                                                         |
| `MQTT_HOST` / `MQTT_BROKER_HOST` | `127.0.0.1` (`mosquitto` in `compose.yaml`)      | MQTT broker hostname or IP                                                                                  |
| `MQTT_PORT` / `MQTT_BROKER_PORT` | `1883`                                           | MQTT broker port                                                                                            |
| `MQTT_CLIENT_ID`                 | `<prefix>_backend_<pid>`                         | MQTT client identifier                                                                                      |
| `MQTT_USER` / `MQTT_USERNAME`    | _(unset)_                                        | Optional MQTT username                                                                                      |
| `MQTT_PASS` / `MQTT_PASSWORD`    | _(unset)_                                        | Optional MQTT password                                                                                      |
| `MQTT_PREFIX`                    | `grandfather_clock`                              | Base MQTT topic prefix                                                                                      |
| `VITE_WS_URL`                    | _(auto from `window.location.host`)_             | Optional build-time WebSocket URL override for frontend                                                     |

See [`backend/README.md`](backend/README.md) for full endpoint specifications, MQTT topics, and WebSocket schemas.
