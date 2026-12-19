# Ashta Chamma

Ashta Chamma (also known as Chowka Bhara) is a traditional Indian board game, built with Flutter for Android, iOS and the web.

## Play online

**https://srctgt.github.io/Ashta_Chamma/**

Open the link in any modern desktop or mobile browser. No install or sign-in is needed. The site is rebuilt and redeployed to GitHub Pages on every push to `main` (see `.github/workflows/deploy-web.yml`).

Source code: https://github.com/srctgt/Ashta_Chamma

## Features

- 5x5 board with the traditional layout, drawn with `CustomPainter` in a traditional Indian art style
- Two game modes: human vs human (pass-and-play on one device) and human vs AI (heuristic AI)
- Shell and dice rolls with flip/spin animations and sound effects
- Bonus turns, with a scale-pop animation
- Mercy rule: after 5 consecutive failed entry rolls, the next roll is guaranteed to be a 4 or 8
- Responsive layout. Screens 700px wide or more show the board on the left and the dice/info panel on the right. Narrower screens show info on top, board in the middle and dice at the bottom.
- 154 unit and widget tests

## Run locally

Requires the Flutter SDK (Dart `^3.12.0`).

```bash
flutter pub get
flutter run -d chrome        # web
flutter run                  # connected Android/iOS device or emulator
flutter test                 # run the test suite
```

Build the web app the way the deployment does:

```bash
flutter build web --release --base-href "/Ashta_Chamma/"
```

## Project structure

```
lib/
  models/   Board, Pawn, Player
  logic/    Dice, BoardPath, MoveValidator, GameState, GameController
  ai/       AiPlayer, MoveScorer
  ui/       Theme, GameProvider, screens, widgets
web/        Flutter Web entry point
test/       Unit and widget tests
```

## Roadmap

1. 4-player mode
2. Larger boards (7x7, 9x9)
3. Animated pawn movement
4. Online multiplayer
5. Leaderboards and game history

See [CURRENT_STATUS.md](CURRENT_STATUS.md) for detailed progress and technical decisions.
