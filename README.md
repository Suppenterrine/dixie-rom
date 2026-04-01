# Neural Speed Reader v3.7

A browser-based Rapid Serial Visual Presentation (RSVP) reader with a retro CRT interface and audio-driven feedback system.
Designed to minimize eye movement and increase reading speed by presenting words sequentially at a fixed focal point.

I found out about RSVPs and had the idea to make one, in a cyberpunk look. It's more a vibe than a productivity tool. I took the name 'Dixie' from the novel Neuromancer.

---

## Overview

This project implements an RSVP-based reading system with ORP (Optimal Recognition Point) alignment.

Words are displayed one at a time, centered on a fixed pivot character, allowing the brain to process text faster without saccadic eye movement.

The interface simulates a terminal-style CRT display with scanlines, glow effects, and system feedback.

---

## Features

* RSVP reading system (word-by-word display)
* ORP (Optimal Recognition Point) alignment per word
* Adjustable reading speed (100–1000 WPM)
* Real-time progress tracking
* CRT-style visual effects (scanlines, flicker, glow)
* Audio feedback system (buttons, ambient loops, effects)
* Text sanitization with animated hex-matrix sequence
* Pause, reset, and restart controls

---

## Demo Usage

Open the file directly in a browser:

```bash id="run01"
open index.html
```

Or:

```bash id="run02"
python -m http.server
```

Then navigate to:

```id="run03"
http://localhost:8000
```

---

## Controls

* **EXECUTE** → start reading
* **PAUSE** → pause playback
* **RESET** → reset stream
* **SANITIZE** → clean input text with visual animation

---

## How It Works

### RSVP (Rapid Serial Visual Presentation)

Instead of scanning lines of text, words are shown sequentially at a fixed position.

This removes:

* eye movement latency
* re-fixation cost

Result: higher reading speed with reduced fatigue.

---

### ORP (Optimal Recognition Point)

Each word has a pivot character:

* short words → near the beginning
* longer words → closer to the center

This pivot is aligned to the screen center, improving recognition speed.

---

### Timing

Display speed is controlled via WPM:

```text id="formula01"
ms_per_word = 60000 / WPM
```

---

## Audio System (to add immersion and fun)

Centralized audio manager handles:

* background ambience loop
* button interactions
* slider feedback
* sanitization sequence sounds

Audio is preloaded and partially looped for continuity.

---

## File Structure

```id="struct01"
.
├── index.html
├── sounds/
│   ├── machine-2.mp3
│   ├── button-5-1.mp3
│   ├── button-5-2.mp3
│   ├── slider-snap.mp3
│   ├── hex-animation-loop.mp3
│   └── sanitized-blink.mp3
└── README.md
```

---

## Text Sanitization

The sanitize function:

* removes markdown characters
* strips unsupported symbols
* normalizes whitespace

Visualized through a two-phase animation:

1. random hex matrix (noise phase)
2. convergence to `00` (clear phase)

Final output is a cleaned text stream.

---

## Technical Notes

* Pure HTML, CSS, JavaScript (no frameworks)
* Uses `setInterval` for timing loop
* Audio handled via HTML5 Audio API
* Layout uses absolute positioning for precise ORP alignment
* CRT effect built with layered CSS animations

---

## Limitations

* Timing accuracy depends on browser event loop
* High WPM may skip perceptual comprehension
* Audio autoplay may be blocked until user interaction
* No mobile optimization

---

## License

MIT

---

## Intent

This is not a productivity tool.
It is an interface experiment focused on perception, rhythm, and controlled information flow.
Most of all: A project made from fun.
