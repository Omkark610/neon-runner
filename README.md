# neon-runner
Neon-Runner VR / AR

A standalone, single-file (`index.html`) 3-lane cyberpunk cardio endless runner built with **Three.js** and **WebXR** for **Meta Quest 3 VR**, **Meta Quest 3 AR Camera Passthrough**, and **Desktop browsers**.

## Key Features

- **VR, AR Passthrough & Desktop Support:** Play in immersive VR (`immersive-vr`), mixed-reality camera passthrough (`immersive-ar` on Meta Quest 3), or standard desktop/mobile browsers.
- **Physical Cardio Tracking:** Calibrated WebXR headset pose tracking detects horizontal head shifts (lane switching with anti-tilt latch), vertical lifts (jumping), and crouches (sliding), plus **Seated / Low-Movement** and **Gesture** accessibility modes.
- **100% Health Bar & Auto Lane Correction:** Start at 100% health; hitting a red hazard deducts 1 HP and automatically shifts you to a clear lane. Collect **Dark Green Hearts** to restore health to 100%.
- **Clear Color Coding & Sprites:**
  - **Red:** Hazards (trains, barriers, laser gates, holo walls, patrol drones, electric traps, overhead girders).
  - **Blue:** Power-ups (Magnet, Blue Shield, Speed Boost, 2X Score, Invincibility), Energy Orbs, and Jump Ramps.
  - **Dark Green:** Health Hearts (100% HP restore).
  - **Gold:** Collectible Coins.
- **Live Runner Speed & Intensity:** Choose **Chill**, **Cardio**, or **Overdrive** intensity, and adjust runner speed (`0.4x`–`2.0x`) anytime in **Settings & VR** or during gameplay.
- **Background Music & SFX:** Includes 6 selectable MP3 background tracks (with automatic next-track playback and Web Audio synth fallback) plus synthesized sound effects with independent volume/mute controls.
- **Cardio Dashboard:** Tracks high score, workout duration, lane changes, jumps, slides, distance, and approximate estimated calories in `localStorage` (no backend required).

## Controls

| Action | Meta Quest 3 (VR / AR) | Desktop Keyboard |
| :--- | :--- | :--- |
| **Switch Lanes** | Shift head Left / Right (or Thumbstick X) | `←` / `A` and `→` / `D` |
| **Jump** | Vertical hop / head lift (or Trigger in Seated Mode) | `Space` / `↑` |
| **Slide / Crouch** | Bend knees / duck (or Grip in Seated Mode) | `↓` / `S` |
| **Adjust Speed** | Thumbstick Y or Settings | `-` / `[` (slower), `+` / `]` (faster) |
| **Pause / Restart** | Menu / HUD | `Esc` / `P` (Pause), `R` (Restart) |

## Deployment & Usage

1. Host `index.html` on any **HTTPS** static web host (HTTPS is required by browsers for WebXR VR and AR camera passthrough).
2. Open the URL in the **Meta Quest Browser** on Meta Quest 3 to launch **Enter VR (Quest 3)** or **Enter AR (Quest 3)**, or open on any desktop/mobile browser for **Desktop Mode**.
3. Use **Settings & VR** to calibrate your neutral head pose, switch background music tracks, tune runner speed, or view the **Collectibles & Power-Ups Legend**.

## Tech Stack

- Single-file **HTML5 / CSS3 / Vanilla JS**
- **Three.js (r128)** & **WebXR Device API**
- **Web Audio API** (SFX & fallback synth) + HTML5 Audio (6 MP3 tracks)
- **Twemoji (CC-BY 4.0)** sprites via jsDelivr CDN
- **Google AdSense** & **Google Analytics (`gtag.js`)** integrated in `<head>`
