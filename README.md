# AR STRIKE — AR Camera Gun Game

Private project. All rights reserved — see LICENSE.

A mobile browser FPS prototype: your phone's rear camera is the live
full-screen view, an American-style automatic rifle sits bottom-center,
crosshair in the middle, and FIRE buttons on both left and right sides
(hold for automatic fire). Enemy soldiers peek out from cover — hit them
before they hit you.

## How to play
- Open `index.html` over HTTPS on a phone (camera needs HTTPS + permission).
- Tap START and allow the camera. If camera is denied, a training-room
  fallback background is used. Camera video stays on the device; nothing
  is recorded or uploaded.
- The game always shows in landscape, even if auto-rotation is off.
- Aim by moving the phone (gyroscope) or dragging on screen.
- Hold either FIRE button for automatic fire. RELOAD when the magazine
  is empty. SOUND toggles audio.
- Play standing still in a safe place. Targets are fictional soldiers.

## Tech
Single-file HTML/CSS/JS. getUserMedia camera background, canvas enemies,
SVG rifle, Web Audio synthesized gun/reload sounds. No backend, no
accounts, no tracking.
