# WILD HUNT 8-BIT — Retro Zapper & Pinch-to-Shoot Arcade

A retro `256x240` 8-bit light-gun arcade tribute inspired by classic NES duck-hunting games, featuring real-time **MediaPipe Hand Landmarker** webcam tracking, **Zero-Jerk Knuckle Aiming**, **Pinch-to-Shoot** (default), **Finger-Gun** mode, a procedural Web Audio 2A03 chiptune synthesizer, and classic mouse/touch controls.

---

## Features

- **Webcam Pinch-to-Shoot & Finger-Gun Zapper (`@mediapipe/tasks-vision`)**
  - **Pinch Mode (Default)**: Steer with your hand while pinching your **Thumb Tip (`4`)** and **Index Tip (`8`)** together to fire.
  - **Zero-Jerk Knuckle Aiming**: Crosshair position is anchored to the stable **Index Base Knuckle (`5`)** rather than the moving fingertip so pinching does not pull your aim off target.
  - **Pinch Recoil Lock**: Temporarily locks crosshair position for ~105 ms during rapid pinch closing so hand movement at the moment of impact does not spoil your shot.
  - **Finger-Gun Mode (Optional)**: Toggle to `FINGER GUN` in the Zapper Cam HUD to aim along your extended index finger and fire by dropping your thumb hammer.
  - **Live Zapper Cam HUD**: Displays a mirrored webcam feed, skeletal overlay, active aim zone box, pinch/hammer meter with threshold markers, and an interactive visual **How to Aim** coach.
- **Native `256x240` 8-Bit Arcade Engine**
  - Pixel-compiled wildfowl across 3 color/speed tiers, animated hunting hound intro/catch/laugh sequences, tall-grass depth layering, 3 shells per wave, 10 ducks per round, passing quotas, and a `10,000` pt bonus for a `10/10` round.
  - Supports **Game A (1 Duck)** and **Game B (2 Ducks)**, top-score persistence via `localStorage`, optional NES light-sensor hitbox flash frames (`NES` / `SOFT` / `OFF`), and toggleable CRT scanlines.
- **Procedural 2A03-Style Web Audio Synth**
  - Generates zapper shots, wing flaps, quacks, sniffs, barks, falling whistles, fanfares, and round jingles directly in the browser with no external audio assets required.
- **Instant Mouse, Touch & Keyboard Support**
  - Play anytime with a mouse, touchscreen, or keyboard (`ArrowUp` / `ArrowDown`, `Enter`, `Space`)—even without a webcam.

---

## How to Play with Your Webcam

1. Open `8_bit_duck_hunt_arcade.html` in a modern browser over `https://` or `http://localhost` (required by browsers for webcam permissions).
2. Click **`CAM ZAPPER: OFF`** in the control bar below the screen (or click **`? HOW TO AIM`** to open the visual guide first).
3. Grant webcam access when prompted and wait for the hand tracker model to finish loading.
4. **Aim & Shoot (Pinch Mode)**:
   - **Steer**: Move your hand inside the green **Active Aim Zone** box; the cyan knuckle ring and in-game reticle track your aim.
   - **Pinch (`BANG!`)**: Bring your thumb and index fingertips together past the red threshold line to fire a shell.
   - **Open (`READY`)**: Separate your thumb and index fingertips past the green threshold line to re-arm the next shot (up to 3 shells per wave).

### Calibration Sliders (in Zapper Cam HUD)
- **Pinch / Thumb Hammer Sens**: Adjusts how close your fingers need to get (or how far your thumb drops) to trigger a shot.
- **Aim Stabilization**: Balances steady filtering against fast flicks across the screen.
- **Active Aim Zone Padding**: Adjusts the inner camera region mapped to the full `256x240` arcade screen so reaching screen corners stays comfortable.

---

## Running Locally

Because the app is a single self-contained HTML file that loads `@mediapipe/tasks-vision` via ES module imports, serve it from a local web server rather than `file://` so webcam permissions work reliably:

```bash
# Using Python 3
python3 -m http.server 8080

# Or using Node.js (npx)
npx serve .
```

Then visit `http://localhost:8080/8_bit_duck_hunt_arcade.html`.

---

## Project Structure

- `8_bit_duck_hunt_arcade.html` — Complete single-file game containing the UI layout, CSS styling, pixel sprite matrices and renderer, Web Audio synthesizer, game state machine, and MediaPipe webcam hand-tracking controller.

---

## Browser & Hardware Notes

- **Webcam & HTTPS**: Most browsers block `getUserMedia` on insecure non-localhost origins; use `localhost` or HTTPS.
- **Lighting & Framing**: Keep your hand well-lit against a clean background and inside the **Active Aim Zone** so landmarks `0`, `4`, `5`, and `8` remain clearly visible.
- **External Dependencies**: Loads Tailwind CSS, Google Fonts (`Press Start 2P` and `Inter`), and `@mediapipe/tasks-vision` from public CDNs at runtime.