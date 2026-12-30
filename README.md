# Multi-Sensor Railway Crossing & Thermal Track Guard (`Shlok Maurya`)

An interactive, single-file **3D WebGL prototype simulator** for the **45 × 30 cm** Arduino UNO R3 4-Sensor Smart Railway Crossing & Track Guard project (**IR + HC-SR04 + LM35 + MQ-2 Gas & Smoke**, with optional **SW-420** vibration module on `D8`). Built to run smoothly on **Android**, **iOS**, and **desktop** browsers as well as directly via `file://`.

> **Live Interactive Demo (Android, iOS & Desktop):**
> **[https://mauryashlok09-cmyk.github.io/railway-guard-3d/](https://mauryashlok09-cmyk.github.io/railway-guard-3d/)**

---

## Features

- **Real-time 3D Prototype Scene (Three.js r128, classic global UMD)**
  - Scale **45 × 30 cm** sunboard base with road markings, crossing stop lines, wooden sleepers, and stainless steel ruler rails.
  - Realistic **3D MQ-2 Gas & Smoke Sensor Module** raised on header pins for airflow, with cylindrical metallic `SnO₂` mesh dome, blue trimmer potentiometer, `LM393` comparator, `PWR` & `DO` LEDs, visibly capped **`AO` (`N/C`)** pin, and **animated smoke/vapor particles** during smoke alerts.
  - Animated miniature toy train, crossing car, SG90 barrier arm, Red/Green signal mast with visibility halos, IR beam indicator, ultrasonic pulse rings, active buzzer ripples, and thermal rail glow.
  - Toggleable **3D part labels** and clickable/tappable **Component Inspector** with pinouts, working principles, heater power notes, calibration, and lab-safe Test T8 instructions.
- **5-State Safety Priority Tree (1:1 Match with Arduino `.ino`)**
  1. **`SMOKE_ALERT`** — MQ-2 `DO` LOW (`80 ms` debounce) or Smoke sim ON → Gate `90°`, Red ON, continuous buzzer (`2200 Hz`), LCD: `ALERT:FIRE/SMOKE` / `CROSSING LOCKED!`
  2. **`OVERHEAT`** — LM35 `≥ 40.0°C` (clears `≤ 38.0°C`) → Gate `90°`, Red ON, continuous buzzer (`2000 Hz`), LCD: `ALERT:RAIL HEAT!` / `Temp: XX.X C`
  3. **`CAR_STUCK`** — `trainActive` AND `dist < 15.0 cm` → Gate `90°`, Red ON, continuous buzzer (`2500 Hz`), LCD: `DANGER:CAR STUCK` / `Dist:XXcm ALERT!`
  4. **`TRAIN_COMING`** — IR debounced LOW (`60 ms`) or `4.5 s` `GATE_HOLD_MS` → Gate `90°`, Red ON, pulsed buzzer (`250 ms`, `1200 Hz`), LCD: `GATE: CLOSED` / `TRAIN COMING!`
  5. **`IDLE`** — Safe default → Gate `0°`, Green ON, buzzer OFF, LCD: `GATE:OPEN CLEAR` (or `GATE:OPEN (BUSY)`) / `T:XX.XC D:XXcm`
- **Live Telemetry, Serial Monitor & Documentation Tabs**
  - **Live Sim:** `16×2` I2C LCD (`0x27`), servo angle, HC-SR04 distance, LM35 temp, MQ-2 status badge, `4.5 s` hold timer, 5-state priority display (showing `OVERRIDDEN` badges), HiDPI oscilloscope with digital **Smoke** trace, interactive **Serial Monitor Simulator** (`s`, `t`, `h`, `f`, `r`), and Quick Inspect chips.
  - **Build (7):** Interactive 7-stage guide covering MQ-2 clearance (`1–2 cm`), `AO N/C` wiring, `9V 1A` power, `1–2 min` warm-up + pot calibration, and **Test T8** (lab-safe alcohol swab).
  - **Pinout & Schematic:** Clickable UNO R3 pinout table, **inline SVG wiring schematic**, power/safety callouts, viva physics formulas, and **BOM summary** (MQ-2 ~₹95, 9V 1A adapter ~₹120).
  - **Code:** Copy-ready & downloadable `.ino` sketch + **Download standalone `.html`** button.

---

## Controls

| Device | Action | Control |
| --- | --- | --- |
| **Android / iOS** | Orbit / Zoom / Pan | 1-finger drag / 2-finger pinch / 2-finger drag |
| **Android / iOS** | Inspect a part | Tap any 3D part, label, or Pinout row |
| **Desktop** | Orbit / Zoom / Pan | Drag / Scroll / Right-drag or `Shift`+drag |
| **Keyboard** | Toggle MQ-2 Smoke / Fire | `F` *(outside text inputs)* |
| **Keyboard** | Orbit / Zoom / Reset camera | `Arrow` keys / `+` `-` / `R` *(when 3D viewport focused)* |
| **Keyboard** | Close inspector / drawer | `Escape` |
| **Serial Monitor** | Sim commands (`9600` baud) | `s` status, `f` smoke, `t` train, `h` heat, `r` reset |

---

## Locked Arduino UNO R3 Pinout

| Component | Arduino Pin | Notes |
| --- | --- | --- |
| IR Obstacle Sensor | `D2` | `INPUT_PULLUP`, Active LOW, `60 ms` debounce |
| **MQ-2 Gas & Smoke (`DO`)** | **`D3`** | `INPUT_PULLUP`, Active LOW, `80 ms` debounce |
| **MQ-2 Analog Out (`AO`)** | **`N/C`** | **LEAVE UNCONNECTED** (`1.1V` `INTERNAL` AREF active!) |
| Red Warning LED | `D4` | Via `220 Ω` resistor on Zero-PCB |
| Green Safe LED | `D5` | Via `220 Ω` resistor on Zero-PCB |
| SG90 Servo Motor | `D6` | Smooth `3°` / `12 ms` sweep (`0°` open – `90°` closed) |
| Active Piezo Buzzer | `D7` | `250 ms` pulse / continuous danger alarm |
| SW-420 Vibration *(opt.)* | **`D8`** | Reassigned from `D3` so MQ-2 `DO` stays locked on `D3` |
| HC-SR04 Ultrasonic | `D9` / `D10` | `TRIG = D9`, `ECHO = D10` (3-sample median) |
| LM35 Temp Sensor | `A0` | `1.1V` internal `AREF` (`40°C / 38°C` hysteresis) |
| 16×2 I2C LCD (`0x27`) | `A4` / `A5` | `SDA = A4`, `SCL = A5` (cached rows, no flicker) |

> **Power & Safety Note:** Because the MQ-2 `SnO₂` heater draws **`~150–160 mA`** continuously alongside the LCD backlight and SG90 servo, use a **9V 1A DC barrel adapter** instead of relying solely on laptop USB. Keep the metal mesh **1–2 cm clear** of foam board, chart paper, or PVC tape.

---

## URL-Hash Shareable State Presets

State is automatically saved in the URL hash (works on both GitHub Pages and `file://`):

- `#mode=core&smoke=0&heat=0&car=0&temp=28.5` — Default 4-sensor clean-air state
- `#mode=core&smoke=1&heat=0&car=0&temp=28.5` — Opens directly in `SMOKE_ALERT`
- `#mode=sw420&smoke=0&heat=1&car=0&temp=44.0` — Overheat lock with optional `SW-420 (D8)`

---

## Repository Structure

```text
railway-guard-3d/
├── index.html   # Self-contained 3D simulator (HTML, CSS, SVG schematic, JS, .ino sketch)
├── README.md    # Documentation, pinout, Test T8, controls, and live link
└── .nojekyll    # Serve static files directly on GitHub Pages
```

## Attribution

Created by **Shlok Maurya** for prototype demonstration and viva preparation.
