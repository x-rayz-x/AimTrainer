# Aim Trainer

A small aim-training game built with Python and Pygame. Click the targets before they shrink away, and try to get as many hits as possible without using all three lives.

## Requirements

- Python
- Pygame CE (installed as the `pygame-ce` package)

## Setup

From this directory, install the dependency:

```bash
python -m pip install -r requirements.txt
```

## Run

```bash
python app.py
```

## How to play

- Click targets with the mouse to hit them.
- Targets appear during play, grow, and then shrink away.
- A target that disappears counts as a miss. The game ends after three misses.
- The top bar shows elapsed time, hit speed, hits, and remaining lives.
- The end screen shows a summary. Press any key or close the window to exit.
