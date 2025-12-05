
# Countdown Widget (Windows, PyQt5)

A tiny always-on-top countdown widget for Windows, built with PyQt5.

It shows the number of days until a target date, stays on top of other windows,
and can be toggled/closed with global hotkeys. And can be made to run automatically when your computer boots up.

## Features

- 🕒 Countdown in **days** until a configurable target date
- 📌 Always-on-top, frameless, draggable widget
- 🌫 Semi-transparent rounded background
- ⌨️ Global hotkeys (via `keyboard`) (Can be changed if user prefers another hotkey):
  - `Ctrl + Alt + D` – toggle show/hide 
  - `Ctrl + Alt + C` – closes the app


## Configs

**Change the date and title**
- Modify the target date and title in countdown_widget.py:

    `TARGET_DATE = date(2027, 5, 16)`
    `TITLE_TEXT = "Days until Forever Home"`

## Installation

1. Clone the repository:

   ```bash
   git clone https://github.com/<your-username>/countdown-widget.git
   cd countdown-widget

## Getting Started

**Install Requirements:**
- pip install -r requirements.txt

**To run manually:**
- python countdown_widget.py

**Auto-start on Boot (Windows)**

1. Build a standalone .exe using PyInstaller:
2. Run `python -m PyInstaller --noconsole --onefile --name CountdownWidget countdown_widget.py`
3. This will create:
```bash
  |
  |__.\build
  |
  |__.\dist
  |
  |__CountdownWidget.spec
```

5. Press Win + R and type shell:startup (This will open a file explore window)
6. Right click and select New->Shortcut and browse for the path where your executable was created(It will be in your project folder ex. ..\countdownwidget\dist\CountdownWidget.exe 








### Prerequisites

- Python 3.7 or higher
- PyQt5

### Installation

1. Clone or download this repository
2. Install python  and PyQt5 

