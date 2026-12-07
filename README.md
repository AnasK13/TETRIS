[README.md](https://github.com/user-attachments/files/35995029/README.md)
<div align="center">

<img src="assets/banner.png" alt="Tetris banner" width="100%">

<br>

![Python](https://img.shields.io/badge/Python-3.13-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Pygame](https://img.shields.io/badge/Pygame-2.x-00B140?style=for-the-badge&logo=python&logoColor=white)
![Platform](https://img.shields.io/badge/Platform-Windows-0078D6?style=for-the-badge&logo=windows&logoColor=white)
![Status](https://img.shields.io/badge/Status-Complete-success?style=for-the-badge)

**A classic Tetris game built from scratch in Python with Pygame.**
Falling pieces, line clears, levels, a next-piece preview, and a game over screen with instant restart.

[Play](#-play-it) · [Features](#-features) · [Controls](#-controls) · [Run from source](#-run-from-source) · [Build the exe](#-build-your-own-exe)

</div>

---

## 🎮 Play It

**Windows:** download [`dist/Tetris.exe`](dist/Tetris.exe) and double-click it. No Python needed.

> 💡 Windows Defender or SmartScreen may warn about an unknown app. That is a common false positive for PyInstaller-built games. Choose **More info → Run anyway**.

<!--
📸 ADD A SCREENSHOT OR GIF HERE
Take a screenshot of the game, save it as assets/gameplay.png (or a .gif), then uncomment:

<div align="center">
  <img src="assets/gameplay.png" alt="Gameplay" width="600">
</div>
-->

---

## ✨ Features

- 🧱 **All 7 tetrominoes** (I, O, T, S, Z, J, L), each with its own color and a beveled, glossy block design
- 🔄 **Rotation with collision checks**, so pieces can't rotate through walls or other blocks
- ⬇️ **Soft drop**: hold ↓ to speed a piece up
- 👀 **Next-piece preview** showing the next 3 pieces
- 🧹 **Line clearing**, with multiple rows cleared at once for bigger scores
- 📈 **Levels**: the game gets faster as you clear lines
- 💀 **Game over screen** with your final score and instant restart
- 🔊 **Landing sound effect** when pieces lock into place
- 📦 **Packaged as a single `.exe`** with PyInstaller

---

## 🕹️ Controls

| Key | Action |
|:---:|--------|
| <kbd>←</kbd> | Move left |
| <kbd>→</kbd> | Move right |
| <kbd>↑</kbd> | Rotate |
| <kbd>↓</kbd> | Soft drop (hold) |
| <kbd>Space</kbd> / <kbd>Enter</kbd> | Restart after game over |

---

## 🏆 Scoring

Points for clearing lines are multiplied by your current level.

| Lines cleared at once | Base points |
|:---------------------:|:-----------:|
| 1 | 40 |
| 2 | 100 |
| 3 | 300 |
| 4 (Tetris!) | 1200 |

Each time you level up, the drop speed gets **25% faster**.

---

## 🚀 Run from Source

**Requirements:** Python 3.10+ and [Pygame](https://www.pygame.org/).

```bash
# 1. Clone the repo
git clone https://github.com/AnasK13/TETRIS.git
cd TETRIS

# 2. (Optional) create a virtual environment
python -m venv .venv
.venv\Scripts\activate        # Windows
# source .venv/bin/activate   # macOS / Linux

# 3. Install the dependency
pip install pygame

# 4. Run the game from the code folder
cd code
python main.py
```

> ⚠️ Run the game from inside the `code/` folder. The game loads its images, font and sound using relative paths (`../graphics`, `../sound`).

---

## 📦 Build Your Own EXE

The repo includes a ready-to-use PyInstaller spec file.

```bash
pip install pyinstaller
pyinstaller Tetris.spec
```

Your executable will appear in `dist/Tetris.exe`.

---

## 📁 Project Structure

```
TETRIS/
├── code/
│   ├── main.py        # Entry point and main loop
│   ├── game.py        # Core game logic: pieces, collisions, line clears, game over
│   ├── score.py       # Score / level / lines panel
│   ├── preview.py     # Next-piece preview panel
│   ├── timer.py       # Small reusable timer class
│   └── settings.py    # Constants: grid size, colors, speeds, tetromino shapes
├── graphics/          # Piece images (I, O, T, S, Z, J, L) and the game font
├── sound/             # Sound effects
├── dist/
│   └── Tetris.exe     # Built Windows executable
├── Tetris.spec        # PyInstaller build config
└── README.md
```

---

## 🧠 How It Works

- **Grid:** a 10 × 20 board where each cell is 40 px. The board state is stored in a 2D list (`field_data`), and each cell holds a block or `0`.
- **Tetrominoes:** each shape is defined in `settings.py` as four `(x, y)` offsets from a pivot block. Rotation turns every block 90° around that pivot.
- **Collision:** before any move or rotation, each block is checked against the walls, the floor, and the locked blocks in `field_data`.
- **Timers:** a small `Timer` class controls falling speed, left/right repeat rate and rotation cooldown, so the game doesn't depend on frame rate.
- **Line clears:** full rows are removed, the blocks above drop down, and the grid is rebuilt from the remaining sprites.
- **Game over:** if a piece locks above the top of the board, the game freezes under a dark overlay until you press <kbd>Space</kbd> or <kbd>Enter</kbd>.

---

## 🔧 Customize It

Most gameplay tuning lives in [`code/settings.py`](code/settings.py):

```python
COLUMNS = 10               # board width
ROWS = 20                  # board height
UPDATE_START_SPEED = 200   # ms between drops at level 1 (lower = faster)
MOVE_WAIT_TIME = 200       # ms between left/right moves when holding a key
ROTATE_WAIT_TIME = 200     # ms between rotations when holding the key
```

You can also change the piece colors in the same file, or swap out the images in `graphics/` (keep each piece's pixel size the same).

---

## 🗺️ Ideas for the Future

- [ ] High score saving
- [ ] Hard drop (instant drop) key
- [ ] Pause menu
- [ ] Hold piece
- [ ] Ghost piece (landing preview)
- [ ] Background music and more sound effects

---

## 🙌 Acknowledgements

Built with [Pygame](https://www.pygame.org/). Font: Russo One.

---

<div align="center">

If you like this project, give it a ⭐ on GitHub!

</div>
