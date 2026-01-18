# Allen & Heath Xone:K2 Custom Mapping for Mixxx

This is a custom mapping for the Allen & Heath Xone:K2 controller, designed for a 2-Deck workflow with dedicated Transport, EQ, and Loop controls.

## Features

-   **2 Deck Control**: 
    -   Deck 1: Column 2
    -   Deck 2: Column 3
-   **Static Transport Controls**:
    -   **Play/Stop**: Bottom Button 1 (Static)
    -   **Cue**: Bottom Button 2 (Static)
-   **EQ Controls**:
    -   **Knobs**: High (Top), Mid (Mid), Low (Bot) mapped to CC 0x05-0x0E.
    -   **Kill Switches**: Top Row Buttons (Static). LED turns RED when kill is active.
-   **Volume Control**:
    -   Faders mapped to CC 0x11 (Deck 1) and 0x12 (Deck 2).
-   **Global Loop Control**:
    -   **Outer Encoders (Col 1 & 4)**: Turn to Double/Halve Loop. Press to Toggle Loop On/Off (Red LED).
-   **Layered Functions**:
    -   Bottom Buttons 3 & 4 change function based on the selected layer (Intro/Outro, Hotcues, Loops).
    -   Transport, EQ Kills, and Knobs are **excluded** from layers and remain static.

## Installation

1.  Copy the following files to your Mixxx controllers directory:
    -   Linux: `~/.mixxx/controllers/`
    -   Windows: `%LOCALAPPDATA%\Mixxx\controllers\`
    -   macOS: `~/Library/Application Support/Mixxx/controllers/`

    **Files:**
    -   `XoneK2_mapping.midi.xml`
    -   `Allen-and-Heath-Xone-K2-scripts.js`
    -   `lodash.mixxx.js`
    -   `midi-components-0.0.js`

2.  Open Mixxx > Preferences > Controllers.
3.  Select "Allen & Heath Xone:K2" (or re-scan if needed).
4.  Load the "XoneK2_Custom" mapping.

## MIDI Channel Configuration

This mapping is optimized for **Channel 15 (MIDI Channel 16 / 0xE)**, which corresponds to the "Decks in Middle" layout on the K2 setup. Ensure your K2 is set to this channel (Power on while holding Bottom Right Encoder -> Select 'O').
