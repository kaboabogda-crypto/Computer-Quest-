# Computer Quest

A revision game for the Introduction to Computers course, built as a single HTML file that runs offline in any browser, including a phone.

Course project for Introduction to Computers, Faculty of Computers and Information Technology, Innovation University. Group 7.

## What it is

Computer Quest turns the course material into a game. The player signs in with a name, a university ID and a password, then plays through twenty stages and a final boss stage. Each stage comes from one of the lectures: number systems, logic gates and truth tables, hardware, networks and problem solving.

The game keeps a score with bonuses for speed and streaks, gives the player three lifelines, and records every attempt so the lecturer can see the class results.

## Features

- Twenty stages plus a boss stage, each mapped to a lecture
- Sign-in with name, university ID and password, and saved progress
- Score with a per-question timer, speed bonus and streak bonus
- Three lifelines: 50:50, freeze time and a first-step hint
- Practice mode and survival mode, where a wrong answer costs a life
- Interactive stages, such as switching bulbs for a binary number and wiring a network
- Mistake review at the end, with the option to retry only the questions answered wrong
- Achievements, a result screen and a printable certificate
- Lecturer panel, opened with a class code, with every attempt, the class leaderboard and the questions the class gets wrong most
- Results exported as CSV or JSON for marking
- Arabic and English interface

## How to run it

1. Download or clone this repository.
2. Open `index.html` in any modern browser, on a computer or a phone.

There is nothing to install and no internet connection is needed: the styles, the question banks and the game logic are all inside `index.html`.

The same game also exists as a Python desktop version for the lab computers, built with Tkinter. It is a separate build of the same stages and questions.

## Files

| File | What it is |
| --- | --- |
| `index.html` | The complete game: markup, styles, question banks and logic in one file |

## Built with

HTML, CSS and JavaScript, with no external libraries and no external requests.

## Author

MOHAMED abdellatif Mohamed (24030208)
Portfolio: https://kaboabogda-crypto.github.io
