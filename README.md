# Arcshot

A gentle-looking, turn-based artillery duel. Play locally with 2–6 commanders in hot-seat mode or against CPU opponents.

## Features

- Human and CPU players, with Easy, Normal, and Hard CPU difficulties
- Destructible terrain, wind, and selectable wall behavior
- Multiple rounds, an inter-round armory, and upgradeable equipment
- A range of weapons, shields, repair kits, parachutes, and fuel
- Responsive controls for desktop and mobile browsers
- Five changing visual environments

## Play

Arcshot is a single-file browser game with no build step or external dependencies. Download or clone this repository, then open `index.html` in a recent browser. The game uses browser Canvas and Web Audio APIs; it stores the last setup in local storage when available.

To start, choose the player count, rounds, starting cash, wind, and wall style. Set each commander to Human or CPU, then start the battle.

## Controls

- Aim: drag on the battlefield, use the angle buttons, or press **Left/Right Arrow**
- Fire: hold **Space** or the Fire button to charge, then release; **Esc** cancels charging
- Change weapon: use the weapon selector, **Tab**, **Q**, or **E**
- Drive: **A** / **D** (uses fuel)
- Shield: **S**
- Repair: **R**
- Toggle sound: **M**

Landscape orientation gives mobile players a larger battlefield. The in-game **How to play** panel has the full instructions.

## Hosting

The game can be served as a static website. No server-side code or package installation is required. A hosted demo URL is not configured in this repository yet.

## Project status

This repository currently contains the game source in `index.html`. The HTML references `manifest.webmanifest` and icon files under `icons/`, but those assets are not present in the repository; the game itself can still be opened without them.

## License

Arcshot is released under the [MIT License](LICENSE).
