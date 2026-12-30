# Arithmetic Bomb Disposal Expert (算術拆彈專家)

A 2-player cooperative web game based on the classic "24-game" math puzzle, utilizing pure front-end technologies and PeerJS for serverless P2P communication. 

## Features
- **P2P Multiplayer**: Built with PeerJS. Serverless room matchmaking system. Host authoritative architecture ensures state and timers are perfectly synced.
- **Dynamic Solvable Puzzles**: A built-in reverse puzzle generator guarantees every generated target number is solvable via the provided cards and basic arithmetic (+, -, *, /).
- **Asymmetric Information**: Players can only see their own hands. They must communicate to move cards to the shared workbench and solve the puzzle together.
- **3 Difficulty Levels**:
  - **Lv.1**: 4 cards (1~9), Targets 1~50.
  - **Lv.2**: 4 cards (2~13 including J,Q,K), Targets 10~99. Requires at least one multiplication or division step in the generated solution.
  - **Lv.3**: 5 cards (1~13), Targets 15~150. Adds blind cards ? mechanics.
- **Penalty Systems**: Invalid moves (like non-integer division) or pressing Reset trigger screen shakes, haptic vibrations, time deductions, and turn an unplayed card into a blind ? card.
- **Zero External Assets**: Fully built using pure CSS. Playing cards are beautifully rendered with pure CSS layout, text, and suit symbols (♠ ♥ ♦ ♣) simulating a Balatro-like 3D card style.
- **Mobile-First RWD**: Optimized for mobile portrait orientation. Prevented zooming, selecting, and optimized touch areas.

## Deployment
Can be deployed directly to GitHub Pages. It's just a single index.html file!

## Version
v1.0.0