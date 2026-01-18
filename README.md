# Xone:K2 Custom Mixxx Mapping (External Mixer Style)

This is a premium, highly customized mapping for the Allen & Heath Xone:K2, optimized for a 2-deck setup in Mixxx. It prioritizes static controls for performance reliability and clean visual feedback.

## Installation

1. Copy all files (`*.js` and `*.xml`) to your Mixxx controllers directory:
   - **Linux:** `~/.mixxx/controllers/`
   - **macOS:** `/Users/<your-username>/Library/Application Support/Mixxx/controllers/`
   - **Windows:** `%LOCALAPPDATA%\Mixxx\controllers\`
2. Open Mixxx Preferences -> Controllers.
3. Select **XONE:K2** and choose the **XoneK2_External** preset.
4. Ensure your Xone:K2 is set to **MIDI Channel 15 (Channel O)** and **Latching Layers are OFF**.

---

## Layout Overview

The mapping uses a "Decks in the Middle" physical layout:
- **Column 1:** Effect Unit 1 & Global Loop Deck 1.
- **Column 2:** Deck 1 (Mixer & Transport).
- **Column 3:** Deck 2 (Mixer & Transport).
- **Column 4:** Effect Unit 2 & Global Loop Deck 2.

---

## Detailed Controls

### 1. Mixer Section (Columns 2 & 3)
- **Knobs (Top 3):** Dedicated High, Mid, and Low EQ.
- **Top Buttons (Red LEDs):** Static **Kill Switches** for High, Mid, and Low EQ.
- **Faders:** Line Volume for Deck 1 (Col 2) and Deck 2 (Col 3).

### 2. Transport & Performance (Columns 2 & 3 Bottom)
The bottom row is prioritized for essential deck controls:
- **Button 1 (Bottom Left):** **PLAY / STOP** (Static, Red LED).
- **Button 2:** **CUE** (Static, Red LED).
- **Button 3:** **HOTCUE 3** (Red LED). *Note: Shift/Layering is disabled for simplicity.*
- **Button 4 (Bottom Right):** **PFL / PRE-LISTEN** (Static, Red LED).

### 3. Effects & Routing (Columns 1 & 4)
- **Top Buttons (1-3):** Enable Effect 1, 2, and 3 within the focused unit.
- **Faders:** Dry/Wet (Super-knob) control for the Effect Unit.
- **Bottom Row (Routing):**
  - **Column 1:** Row 1 (Enable Unit 1 on Deck 1), Row 2 (Enable Unit 2 on Deck 1).
  - **Column 4:** Row 1 (Enable Unit 1 on Deck 2), Row 2 (Enable Unit 2 on Deck 2).

### Bottom Encoders & Switches
- **Left Encoder (0x14)**: Navigate Side Bar (Folders/Playlists).
- **Left Switch (0x0D)**: Load selected track to **Deck 1**.
- **Right Encoder (0x15)**: Navigate Track List.
- **Right Switch (0x0E)**: Load selected track to **Deck 2**.

### 4. Loops & Navigation (Encoders)
- **Outer Encoders (Col 1 & 4):**
  - **Rotate:** Loop Double / Loop Halve.
  - **Click:** **LOOP ON / OFF** (Red LED indicates active loop).
- **Inner Encoders (Col 2 & 3):**
  - **Rotate:** Jog / Fine-tune position.
  - **Click:** **SYNC** Toggle.

---

## Special Features
- **Red Layer Only:** Layer cycling has been removed to prevent accidental mode switches during performance. The controller stays permanently on the "Red" layer.
- **Static Mapping:** Transport (Play/Cue) and Pre-listening (PFL) never move, ensuring you never miss a beat.
- **Robust 0x28 Fix:** The Effect 3 button on Column 1 uses a direct engine mapping in the XML for 100% reliability, while retaining LED feedback via the script.

## Technical Details
- **MIDI Channel:** 15 (0xE)
- **Latching Layers:** Must be disabled on the hardware (standard setup).
- **Dependencies:** Includes `lodash.mixxx.js` and `midi-components-0.0.js`.

---
*Customized by Antigravity AI for a professional DJ workflow.*
