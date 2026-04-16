# Chrono Passport – History Learning Game

## Overview

Chrono Passport is an interactive history game written in Python.

Players act as time travellers and explore historical eras by making choices in short scenes. Each level teaches history through decisions, consequences, and a final challenge question. If the player succeeds, they earn a passport stamp.

## Features

* 4 historical eras:

  * Ancient Egypt
  * French Revolution
  * Roman Republic
  * Tokugawa Shogunate
* 3 interactive scenes per level
* Final challenge question for each level
* Randomized answer order
* Passport stamp progress system
* Console-based gameplay

## How to Run the Code

### Requirements

* Python 3 installed on your computer

### Steps

1. Download or clone this repository.
2. Open a terminal in the project folder.
3. Run the program with:

For Windows:

```bash
python history_game.py
```

For Mac/Linux:

```bash
python3 history_game.py
```

## Project Structure

```text
history-time-traveler-game/
├── history_game.py
└── README.md
```

### File Descriptions

* `history_game.py` — main Python file containing the game logic, levels, scenes, and question system
* `README.md` — project documentation and instructions

## Required Dependencies

This project uses only Python standard library modules:

* `random`

No external packages need to be installed.

## How the Game Works

1. The player chooses a historical destination.
2. The game presents 3 interactive scenes.
3. The player selects answers to history-based prompts.
4. The game gives feedback after each choice.
5. The player answers a final question to earn a stamp.
6. Completed levels are marked in the passport hub.

## Educational Goal

This game is designed to teach history as a lived experience rather than simple memorization. It focuses on:

* political systems
* power structures
* social change
* cause and effect in history

## Future Improvements

* Add more countries and eras
* Add a scoring system
* Save progress to a file
* Build a graphical version with Tkinter or Pygame
