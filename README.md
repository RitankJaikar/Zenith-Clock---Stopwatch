# Zenith | Focus-Centric Clock & Stopwatch

**Live Link:** https://ritankjaikar.github.io/Zenith-Clock---Stopwatch/Zenith%20Clock%20&%20Stopwatch.html

Zenith is a premium, dark-themed utility web application designed to eliminate digital noise and foster deep focus. Built with a minimalist aesthetic, it serves as a persistent time-tracking companion for students, professionals, and anyone dedicated to high-performance deep work.

## ✨ Key Features

- **High-Contrast Digital Clock:** 12-hour format with AM/PM indicators and a neon-blue glow effect for maximum legibility.
- **Precision Stopwatch:** A clean, zero-distraction stopwatch with millisecond precision.
- **Floating PiP Mode (Always-on-Top):** Utilizes the modern **Document Picture-in-Picture API** to allow the clock to float above all other applications, acting as a dedicated desktop "mini-app."
- **Adaptive Formatting:** Displays dates in the `Wednesday, 15 April, 2026` format.
- **Responsive Aesthetics:** Fully optimized for compact window sizes, maintaining a "Real Digital Clock" vibe even in small floating windows.
- **Noise-Cancellation Design:** Obsidian black palette with minimal UI elements to prevent cognitive overload.

## 🛠️ Technical Logic Summary

### 1. Window-Aware Architecture

Standard web scripts are designed to interact with a single `document`. Since the floating window (PiP) creates a secondary document, Zenith uses a custom `getEl()` helper. This ensures the JavaScript logic—which remains running in the parent tab—can correctly target and update UI elements even after they have been moved to the floating window.

### 2. Event Re-Binding

The `documentPictureInPicture` API strips event listeners (like clicks) when DOM nodes are moved between windows. Zenith implements a `bindEvents()` routine that re-links all interactive elements every time the window context changes, ensuring buttons like **START**, **STOP**, and **RESET** remain responsive.

### 3. State Synchronization

All time-tracking logic (intervals and elapsed time variables) is centralized in a global state. This prevents the clock from "freezing" or "drifting" when the UI transitions between the main browser view and the pop-out window.

### 4. Tailored CSS

The app uses **Tailwind CSS** combined with custom CSS variables to handle transitions. Specific `@media` queries and the `.is-pip` helper class dynamically adjust padding, font-scaling, and element visibility (like hiding the footer quote in small windows) to ensure the UI remains centered and aesthetically pleasing at any scale.

## 🚀 How to Run Locally

1. Clone the repository.
2. Open `index.html` in any modern browser (Chrome or Edge recommended for PiP features).
3. Click "Pop-out Window" to experience the always-on-top mode.

*Built to help you respect time so it respects you back.*