# synthalay

A small web synth inspired by pocket analog ribbon synths: a sawtooth oscillator played from a touch ribbon, a resonant filter, an LFO and a "space delay" with tape-style wobble and runaway feedback. It also has an aux input that runs your mic or any audio file through the filter and delay.

It's one self-contained `index.html`, built on the Web Audio API with no build step and no dependencies.

## Run it

- **Locally:** open `index.html` in Chrome, Safari or Firefox.
- **Online (recommended for iPhone and the mic):** enable GitHub Pages in *Settings → Pages → Deploy from branch → `main` / root*, then open `https://aniketshah9.github.io/ani-delay-syntha/`. On iPhone, tap *Share → Add to Home Screen*.

Press **Power** first. Browsers only allow audio to start after a tap.

## Controls

| Section | Controls |
|---|---|
| OSC | **Pitch** (base note, 55 Hz–1.7 kHz), **Range** (how many octaves the ribbon spans, 1–4) |
| LFO | **Rate** (0.05–25 Hz), **Int.** (depth), **Wave** (triangle/square), **Target** (pitch or filter cutoff) |
| FILTER | **Cutoff**, **Peak** (resonance) |
| SPACE DELAY | **Time** (20 ms–1.5 s; turning it while echoes ring bends their pitch like tape), **Feedback** (above ~90% it runs away into self-oscillation), **Mix** |
| OUT | **Volume**, **Hold** (latches the note for drones) |
| AUX IN | **Aux lvl**, **Mic**, **Load sound** + **Play** (loops an audio file through the filter and delay) |

Knobs: drag up/down or left/right, scroll with a mouse wheel, use the arrow keys, or double-tap to reset. Hold Shift while dragging for fine control.

Presets: *Space echo*, *Drone*, *Laser*, *Wobble*, *Self-osc*. Settings are remembered in the browser.

## Signal flow

```
ribbon → saw osc → gate ─┐
aux (mic / file) ────────┴→ low-pass filter (Q = Peak) → soft drive ─┬→ dry ──────────────┐
                                  ↑ LFO (pitch or cutoff)            └→ delay ⇄ feedback ─┴→ master → limiter → out
                                                                         (low-pass 3.2 kHz, high-pass 90 Hz,
                                                                          tanh saturation, slow tape wobble)
```

## Notes

- The microphone only works when the page is opened from its own web address (GitHub Pages, or `localhost`). Embedded previews usually block it, so use **Load sound** there.
- On iPhone, turn off the silent switch if you hear nothing.
- Use headphones with the mic to avoid acoustic feedback.

Not affiliated with Korg. "Monotron" is a trademark of Korg Inc.
