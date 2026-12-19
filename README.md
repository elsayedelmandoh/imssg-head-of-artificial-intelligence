# IMSSG

## Teams

The Code Club ran as five teams. Their entries are in this repository:

- **Aqua Avengers**: "Water Rescue", a Scratch game where you catch the rain and fix the leaks before the school tank runs dry. Files in `competitions/code-club/aqua-avengers/`.
- **Hala Madrid**: "Water saver", a clicker game where you save water for points against the flooder bucket before the road floods. Files in `competitions/code-club/hala-madrid/`.
- **The Unknown Heroes**: three mini-games in one entry, surfing to collect the trash in the ocean, catching the trash before it falls in the water, and fixing the leaks in a neighbourhood house. Files in `competitions/code-club/the-unknown-heroes/`.
- **Akinater**: "By a help of Akinater", the ocean is too dirty for one girl to clean alone, so the genie in the lamp she finds grants the three wishes that clean it. Files in `competitions/code-club/akinater/`.
- **Water Keepers**: "Conserve our water", a research deck on the two threats to water, pollution and water scarcity, and what can be done about each. Files in `competitions/code-club/water-keepers/`.

## About

Classroom material from the AI program I ran as Head of Artificial Intelligence at International Modern School Sayed Galal (IMSSG) in Cairo: the curriculum I taught, the Code Club competition entries, the school's championship rulebooks, and the Python games and class notebook the students worked from.

## Table of contents

- [Teams](#teams)
- [About](#about)
- [The role](#the-role)
- [The program](#the-program)
- [What I built](#what-i-built)
- [What the students made](#what-the-students-made)
- [How the repository is organised](#how-the-repository-is-organised)
- [Running the games](#running-the-games)
- [Opening the material](#opening-the-material)
- [Author](#author)

## The role

Head of Artificial Intelligence from December 2024 to June 2025: planning the AI curriculum and how it joined the school's technology program, teaching it across primary, middle and high school, and running the competition teams.

## The program

- **Students:** about 200 across 8 classes, roughly 25 per class, from Year 5 to Grade 10.
- **Curricula:** American and British, taught with the same material.
- **Teaching:** Python and AI foundations first, then project work. The older classes built their own Python games; the younger ones worked in Scratch.
- **Competitions:** the British Council Code Club, and the school's own Code Challenge Championship across the Scratch, Python and AI tracks.
- **Code Club:** 25 students across 5 teams: Aqua Avengers, Hala Madrid, The Unknown Heroes, Akinater and Water Keepers.

## What I built

**The curriculum.** `curriculum/` holds the deck the Scratch project patterns were taught from ([PDF](<curriculum/Scratch Projects.pdf>) · [PPTX](<curriculum/Scratch Projects.pptx>)), five patterns in all:

| Project | What the students build |
| --- | --- |
| Water saver game | Clicker game: click the leaking tap or the running shower to stop the waste before the timer ends |
| Water hero story | Animation: a character wastes water, a water drop teaches them better, and they earn the hero badge |
| Water usage quiz | Multiple-choice quiz with score and a hero rank at the end |
| Rainwater collector | Simulation: drag buckets and tanks to catch falling rain before it is wasted |
| Water cycle adventure | Interactive water cycle: evaporation, condensation, precipitation, collection |

`competitions/code-club/Project_name_class_name.pptx` is the blank deck teams filled in for their own entry: team name, who does what, the problem they picked, and their solution.

**The Python progression.** `projects/game0`, `projects/game1` and `projects/game2` are the same falling-stars game in three stages, the way it was built up in class:

| Version | What it adds |
| --- | --- |
| `game0` | The base game: a paddle catches falling stars, score and missed count on screen, 60 fps loop, closing the window ends it. Every block is commented as teaching notes |
| `game1` | Bombs to avoid, explosion particles, shield and slow-time power-ups, and a high score kept in `highscore.txt` |
| `game2` | The same game written with classes, full-screen, with the high score loaded and saved |

**The championship.** `competitions/championship/` holds the four 2025 rulebooks for the school's Code Challenge Championship: the general rules, and the AI, Python and KidCoder track rules.

**The class notebook.** `projects/teams_uno_game.ipynb` ran the quiz sessions: the team rosters for each class, from Year 5 to Grade 10, and the Uno card rules that turn a quiz into a game. Each team holds one Skip, one Reverse and one Draw Two card per session, points move between teams depending on how a question goes, and the team with the most points by the end of the week takes the Wild Card.

## What the students made

The British Council leads Code Club in Egypt. The theme that year was "Water Conservation Heroes": projects built in Scratch, in teams of three to five students, three to five minutes long. Each team chose one idea, split the work between leader, storyboard, art and Scratch code, and presented it at the end.

The entries kept here:

| Team | The idea | Deck |
| --- | --- | --- |
| Aqua Avengers | "Water Rescue": catch the rain and fix the leaks before the school tank runs dry, across three levels | [PDF](<competitions/code-club/aqua-avengers/Aqua Avengers.pdf>) · [PPTX](<competitions/code-club/aqua-avengers/Aqua Avengers.pptx>) |
| Akinater | "By a help of Akinater": the ocean is too dirty for one girl to clean alone, so the genie in the lamp she finds grants the three wishes that clean it | [PDF](<competitions/code-club/akinater/Akinater.pdf>) · [PPTX](<competitions/code-club/akinater/Akinater.pptx>) |
| Hala Madrid | "Water saver": save water for points against the flooder bucket before the road floods | [PDF](<competitions/code-club/hala-madrid/Water saver.pdf>) · [PPTX](<competitions/code-club/hala-madrid/Water saver.pptx>) |
| The Unknown Heroes | Three mini-games in one entry: surf and collect the trash in the ocean, catch the trash before it falls in the water, and fix the leaks in a neighbourhood house | [PDF](<competitions/code-club/the-unknown-heroes/The Unknown Heroes.pdf>) · [PPTX](<competitions/code-club/the-unknown-heroes/The Unknown Heroes.pptx>) |
| Water Keepers | "Conserve our water": a research deck on the two threats to water, pollution and water scarcity, and what can be done about each | [PDF](<competitions/code-club/water-keepers/Protect our water.pdf>) |

The team folders that have one also keep the Scratch project file (`.sb3`) the team built its game in.

## How the repository is organised

| Path | What it holds |
| --- | --- |
| `curriculum/` | The deck the Scratch project patterns were taught from, as `.pptx` and as a `.pdf` copy |
| `competitions/code-club/` | The team entries: one folder per team with its deck and, where there is one, its Scratch file, plus the blank entry template |
| `competitions/championship/` | The four 2025 rulebooks for the school's championship |
| `projects/` | The falling-stars game in three stages, and the class notebook |
| `README.md` | This file |

## Running the games

```bash
python -m pip install pygame
python projects/game0/game.py
```

`game1` and `game2` read and write `highscore.txt` in the working directory.

## Opening the material

- `.sb3` files open in Scratch (scratch.mit.edu or the offline editor).
- `.pptx` files are the team and program decks.
- `.pdf` copies of the decks open inline on GitHub.
- `.ipynb` opens in Jupyter or Colab.

## Author

Elsayed Elmandoh, NLP/LLM Engineer
[elsayedelmandoh.github.io](https://elsayedelmandoh.github.io/)
