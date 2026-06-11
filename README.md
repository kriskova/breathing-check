# Légzésfigyelő (BreathCheck)

A tiny single-page web app for measuring a dog's sleeping respiratory rate (SRR) —
the metric vets use for at-home heart health monitoring. UI is in Hungarian.

## How it works

1. **Mérés indítása** — start a measurement while the dog is asleep or fully at rest.
2. Tap the big button on each inhale. A live breaths/min estimate appears after 3 taps.
3. **Befejezés** — see the result compared against the normal canine sleeping rate:
   - 🟢 under 30/min — normal
   - 🟡 30–40/min — elevated, keep an eye on the dog
   - 🔴 over 40/min — high, consider contacting a vet

The rate is computed from the **median** interval between taps, so a missed breath,
a sigh, or an accidental double-tap doesn't distort the result. **Visszavonás** undoes
the last tap.

## Tech

Vanilla HTML/CSS/JS in a single `index.html` — no framework, no build step, no backend.
Includes a web app manifest so it can be added to a phone home screen as a full-screen app.
Uses the Wake Lock API to keep the screen on during measurement.

## Hosting

Served as static files from GitHub Pages. Every push to `main` is a deploy.

> ⚠️ This is a monitoring aid, not a diagnostic tool. It does not replace veterinary care.
