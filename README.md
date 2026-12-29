# Multi-Sensor Railway Crossing & Thermal Track Guard (`Group D6_3 • LJIET`)

An interactive, single-file **3D WebGL prototype simulator** for the **45 × 30 cm** Arduino UNO R3 Smart Railway Crossing & Track Guard project. Built to run smoothly on **Android**, **iOS**, and **desktop** browsers with full touch gestures, accessible keyboard navigation, live telemetry, pinout reference, build guide, and ready-to-upload Arduino sketches.

> **Live Interactive Demo (GitHub Pages):**
> Once GitHub Pages is enabled on `main` (root `/`), open:
> **[https://mauryashlok09-cmyk.github.io/railway-guard-3d/](https://mauryashlok09-cmyk.github.io/railway-guard-3d/)**

---

## Features

- **Real-time 3D Prototype Scene (Three.js r128)**
  - Scale **45 × 30 cm** sunboard base with road markings, crossing stop lines, wooden sleepers, and stainless steel ruler rails.
  - Animated miniature toy train, crossing car, SG90 barrier arm, Red/Green signal mast with visibility halos, IR beam indicator, ultrasonic pulse rings, active buzzer ripples, and thermal rail glow.
  - Toggleable **3D part labels** and click/tap **Component Inspector** with pin mappings and viva tips.
- **3 Hardware Modes**
  - **Thermal LM35** — `1.1V` internal `AREF` with 5-sample moving average and `40°C / 38°C` hysteresis.
  - **Piezo Only** — Switch between **27 mm Brass Disc + Protection PCB (`A1`)** or **SW-420 Vibration Module (`D3`)**.
  - **Hybrid Both** — Combines LM35 overheat lock, Piezo rail shock latch, Ultrasonic obstacle detection, and IR train detection in a strict safety priority tree.
- **Live Telemetry & Documentation Tabs**
  - **Live Sim:** Simulated `16×2` I2C LCD (`0x27`), servo angle, HC-SR04 distance, gate hold timer (`4.5 s`), HiDPI real-time oscilloscope, and Quick Inspect part chips.
  - **Build (6):** Interactive 6-stage assembly checklist that highlights parts in 3D and focuses the camera.
  - **Pinout:** Clickable/keyboard-accessible Arduino UNO R3 pinout table + key viva physics formulas.
  - **Code:** Mode-aware `.ino` Arduino sketches with one-click **Copy Code** and iOS/Android-safe **Download `.ino`**.
- **Mobile & Accessibility First (Android / iOS / Desktop)**
  - Safe-area inset support (`viewport-fit=cover`, `100dvh`) for notches, Dynamic Island, and gesture bars.
  - **Portrait phone:** Expandable, swipeable bottom sheet so the 3D scene stays visible above the controls.
  - **Landscape phone:** Compact slide-over side drawer with backdrop and `Escape` dismissal.
  - Unified multi-touch gestures (1-finger orbit, 2-finger pinch-zoom, 2-finger pan, single-tap inspect) with `pointercancel` recovery.
  - Semantic landmarks, ARIA `tablist` / `tabpanel` navigation, `:focus-visible` rings, `prefers-reduced-motion`, and keyboard camera controls.
  - Native **Web Share API** integration on mobile browsers.

---

## Controls

| Device | Action | Control |
| --- | --- | --- |
| **Android / iOS** | Orbit camera | 1-finger drag |
| **Android / iOS** | Zoom in / out | 2-finger pinch |
| **Android / iOS** | Pan camera | 2-finger drag |
| **Android / iOS** | Inspect a part | Tap any 3D part, label, or Pinout row |
| **Desktop** | Orbit / Zoom / Pan | Drag / Scroll / Right-drag or `Shift`+drag |
| **Keyboard** | Orbit / Zoom / Reset | `Arrow` keys / `+` `-` / `R` |
| **Keyboard** | Switch tabs | `Left` / `Right` arrows inside tab bar |
| **Keyboard** | Close inspector / drawer | `Escape` |

---

## Locked Arduino UNO R3 Pinout

| Component | Arduino Pin | Notes |
| --- | --- | --- |
| IR Obstacle Sensor | `D2` | Active LOW, 60 ms debounce, upstream detection |
| SW-420 Module *(optional)* | `D3` | Digital shock output (Piezo / Hybrid mode) |
| Red Warning LED | `D4` | Via `220 Ω` resistor on Zero-PCB |
| Green Safe LED | `D5` | Via `220 Ω` resistor on Zero-PCB |
| SG90 Servo Motor | `D6` | Smooth `3°` gate sweep (`0°` open – `90°` closed) |
| Active Piezo Buzzer | `D7` | `250 ms` pulse / continuous danger alarm |
| HC-SR04 Ultrasonic | `D9` / `D10` | `TRIG = D9`, `ECHO = D10` (3-sample median) |
| LM35 Temp Sensor | `A0` | `1.1V` internal `AREF` (`40°C / 38°C` hysteresis) |
| 27 mm Piezo Disc *(optional)* | `A1` | `1 MΩ` bleeder + `10 kΩ` series + `5.1V` Zener clamp |
| 16×2 I2C LCD (`0x27`) | `A4` / `A5` | `SDA = A4`, `SCL = A5` (cached rows, no flicker) |

---

## Key Viva Physics & Calibration

1. **LM35 with `1.1V` Internal Reference:**
   ```text
   V_mV     = avgADC × (1100 / 1024) ≈ 1.074 mV/step
   Temp (°C) = V_mV / 10.0
   ```
   Provides ~4.5× finer resolution than the default 5V reference and stays immune to servo current sag.
2. **Thermal Steel Rail Expansion:**
   ```text
   ΔL = α · L₀ · ΔT   (Steel α = 1.2 × 10⁻⁵ /°C)
   ```
   A 100 m steel rail expands by `3.6 cm` at `ΔT = 30°C`.
3. **Ultrasonic Time-of-Flight:**
   ```text
   d (cm) = (duration_µs × 0.0343) / 2
   ```
   A 3-sample median filter rejects stray single-frame echo glitches.

---

## URL Parameters (Shareable Presets)

You can deep-link directly to a specific mode and piezo sensor variant:

- `?mode=thermal` — Thermal LM35 mode *(default)*
- `?mode=piezo&sensor=disc` — Piezo 27 mm brass disc mode
- `?mode=piezo&sensor=sw420` — SW-420 vibration module mode
- `?mode=hybrid&sensor=disc` — Hybrid LM35 + Piezo disc mode

---

## Repository Structure

```text
railway-guard-3d/
├── index.html   # Self-contained 3D simulator (HTML, CSS, JS, Arduino sketches)
├── README.md    # Documentation, pinout, controls, and live link
└── .nojekyll    # Serve static files directly on GitHub Pages
```

## Notes

- **Offline behavior:** An internet connection is required once to load Three.js (`r128`) from CDN for the 3D WebGL view. All other tools (LCD simulator, telemetry scope, build steps, pinout, and Arduino code) remain functional offline with a retry button.
- **License / Attribution:** Created for **Group D6_3 • LJIET** prototype demonstration and viva preparation.
