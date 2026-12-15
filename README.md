# Pixel Controller

Pixel Controller is a browser-based, phone-friendly controller prototype for a
multiplayer labyrinth game. It includes an analog joystick, A and B buttons,
avatar highlighting, a map, and an in-app tutorial.

The interface is designed for **landscape orientation**. In portrait
orientation, it displays a prompt to rotate your phone.

## Features

- **Analog movement:** Drag the joystick to produce normalized movement values
  from `-1` to `1` on each axis.
- **Action buttons:** Hold A or B to show their pressed states. In the game
  concept, A opens doors and B places pine cone bombs.
- **Your avatar:** A random avatar is selected when the page loads, and the
  controller’s colors change to match it. Hold the avatar to highlight yourself.
- **Peek state:** Hold the controller background to enter a state intended to
  highlight other players.
- **Map:** Open the map to view your marker and placeholder markers for other
  players. Use the zoom buttons, mouse wheel, or pinch gesture to zoom; drag to
  pan when zoomed in.
- **Tutorial and disconnect dialog:** Open the tutorial with `?` or use `X` to
  display a disconnect confirmation.

## Getting started

Keep `index.html`, `style.css`, and `controller.js` in the same folder, then
open `index.html` in a modern browser. No build step or dependencies are
required.

For the intended mobile layout, open the page on a phone and rotate it to
landscape orientation.

## How to play

The tutorial describes a game objective: collect square paint tiles throughout
the labyrinth and use them to fill the mosaic at its center. The current
controller is a **local prototype**, not a playable connected game.

| Control | Intended action |
| --- | --- |
| Joystick | Move your character |
| A | Open doors |
| B | Place pine cone bombs |
| Hold your avatar | Highlight yourself |
| Hold the background | Highlight other players |
| MAP | Open the zoomable map |
| ? | Open the tutorial |
| X | Open the disconnect confirmation |

## Project files

- `index.html` — Controller layout, map overlay, and dialogs.
- `style.css` — Pixel-inspired styling, responsive layout, and interaction
  states.
- `controller.js` — Pointer controls, avatar theme, map interactions, tutorial,
  and dialogs.
- `Controller.txt` — Short feature notes.
- `link_to_figma.md` — Link to the Figma prototype.
- `QR-Code_Controller.png` — QR code image supplied with the project.

## Current limitations

This prototype has **no networking or game connection yet**. Joystick movement
and button presses are handled locally; `controller.js` contains TODO comments
where they can be sent to a game. Other-player map markers and positions are
placeholders. Holding the background changes the controller’s peek state, but
highlighting other players in a game still needs to be implemented. Confirming
disconnect updates the on-screen status; it does not close a network connection.

## Figma prototype

[View the controller prototype in Figma](https://www.figma.com/design/OBTyB4e1kwqnBKJAUMB0YF/CART470-Controller-Prototype?node-id=1-3&t=5DcvncTtsZjmeXEh-1)

## QR code

![Controller QR code](QR-Code_Controller.png)
