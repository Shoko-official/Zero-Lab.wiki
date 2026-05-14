# Game Adapters

## Supported Games
The platform includes built-in adapters for several environments to facilitate debugging and showcase performance.

### Toy Domains
- Tic-Tac-Toe: A 3x3 board game used for rapid iteration and smoke tests.
- Connect Four: A 6x7 board game used for initial AlphaZero and MuZero learning validation.

### Showcase Domains
- [Chess Adapter](https://github.com/Shoko-official/Zero-Lab/blob/main/src/zero_lab/games/chess.py): A complex action space environment using `python-chess`.

## Adding a New Game
To add a new environment, implement the `BaseGame` interface in [src/zero_lab/games/base.py](https://github.com/Shoko-official/Zero-Lab/blob/main/src/zero_lab/games/base.py).

### Requirements
- **Step function**: Handle move application and state updates.
- **Legal move generation**: Return a boolean mask of all valid actions.
- **Terminal detection**: Identify wins, losses, or draws.
- **Serialization**: Provide compact representation for replay storage.
- **Perspective handling**: Ensure observations are from the current player's perspective.
