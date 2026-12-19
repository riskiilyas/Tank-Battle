# Tank Battle

A top-down tank battle game built with Flutter and the [Flame](https://flame-engine.org) game engine. Drive your tank across a satellite-style map, take cover behind rocks, trees and buildings, and destroy every enemy tank before they destroy you. Runs on Android, iOS, web and desktop from one codebase.

![Gameplay](https://github.com/user-attachments/assets/4b304420-3a30-4066-b120-5a697df97af2)

## Features

- Top-down tank movement with rotation, forward/backward drive and shooting
- Enemy tanks that spawn around the map and fight back
- Terrain objects (rocks, trees, buildings) with collision detection
- Sprite-sheet explosions, score and health HUD, FPS counter
- On-screen joystick and fire button on mobile, keyboard controls on desktop and web
- Level selection with per-level enemy count and difficulty
- Achievements (for example *First Blood*, *Survivor*, *Speed Demon*) and stats saved locally
- Menu, settings, leaderboard and friends screens (the leaderboard shows sample data for now, see Roadmap)

## Controls

| Action | Keyboard | Mobile |
| --- | --- | --- |
| Drive forward / backward | `W` / `S` or `↑` / `↓` | Joystick |
| Rotate left / right | `A` / `D` or `←` / `→` | Joystick |
| Fire | `Space` | Fire button |
| Restart after win or game over | `R` | Not yet (go back to the menu) |
| Back to menu | `Esc` | Menu button (top right) |

## Tech stack

- Flutter (Dart SDK ^3.6)
- Flame ^1.26 (game loop, components, collision detection, keyboard and tap input)
- shared_preferences for settings, stats and achievements
- google_fonts and the bundled Orbitron font for the UI

## Getting started

Requirements: [Flutter](https://docs.flutter.dev/get-started/install) 3.27 or newer.

```bash
git clone https://github.com/riskiilyas/Tank-Battle.git
cd Tank-Battle
flutter pub get

# run on a connected phone or emulator
flutter run

# or in the browser
flutter run -d chrome

# or as a desktop app
flutter run -d macos   # or windows / linux
```

The sign-in, sign-up and OTP screens use a local demo service (`lib/services/auth_service.dart`). No backend or API key is needed, and any email and password will work.

## Project structure

```
lib/
├── main.dart                 # app entry point
├── game/
│   ├── tank_battle_game.dart # FlameGame: world, spawning, input, HUD, win/lose
│   └── components/           # player and enemy tanks, projectiles, terrain, explosions, mobile controls
├── screens/                  # menu, level selection, game, settings, leaderboard, auth screens
├── services/                 # auth (demo), stats, achievements, settings
├── settings/                 # game balance settings
└── widgets/                  # buttons, text fields, animated backgrounds
assets/
├── images/                   # tank sprites, terrain, map, explosion sheet
└── fonts/                    # Orbitron
```

## Roadmap

- [ ] More levels with hand-made maps
- [ ] Online multiplayer
- [ ] Real leaderboard and accounts (the current auth is a local demo)

## License

No license has been chosen yet. Ask the author before reusing the code or assets.
