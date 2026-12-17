# AR STRIKE — AR Camera Gun Game

Private project. All rights reserved — see LICENSE.

A mobile-only browser FPS prototype: your phone's rear camera is the live
full-screen view, an American-style automatic rifle sits bottom-center,
crosshair in the middle, and FIRE buttons on both left and right sides
(hold for automatic fire). Enemy soldiers run toward you in real time —
shoot them before they reach you.

## How to play
- Open `index.html` over HTTPS on a phone (camera needs HTTPS + permission).
  Desktop browsers only see a "open on your phone" screen.
- Tap START and allow the camera — the game only runs with live camera.
  Camera video stays on the device; nothing is recorded or uploaded.
- The game detects your screen and always shows upright in landscape,
  whichever side you hold the phone, even if auto-rotation is off.
  A FLIP button fixes the view if it ever looks upside down.
- Walk to close the distance faster; turn the phone to look around.
  Aim by moving the phone (gyroscope) or dragging on screen.
- Hold either FIRE button for automatic fire. RELOAD when the magazine
  is empty. SOUND toggles audio.
- Play standing still in a safe place. Targets are fictional soldiers.

## Tech
Single-file HTML/CSS/JS. getUserMedia camera background, canvas enemies,
SVG rifle, Web Audio synthesized gun/reload sounds. No backend, no
accounts, no tracking.
