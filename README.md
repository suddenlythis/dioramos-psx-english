# Dioramos (PS1) English translation v1.0

An unofficial fan translation patch for **Dioramos** (Dioramos / ディオラムス).
It contains only the changes to the game's files, not the game. You need your own copy of
**Dioramos (Japan)** (SLPS-02797), the Redump version.

Dioramos is a board-game battler from Ponos, released in Japan in 2000 for the PlayStation. Pick a hero, roll the dice and fight everyone else on small 3D boards for the stones that grant any wish. This release has the full game in English.

In the world of Edun, warriors, thieves, witches and monsters hunt for ten stones called the Dioramos, said to grant any wish. Pick a hero, team up with Tink the fairy, roll the dice and beat everyone else on the board to their stones. The first half of every story is a comedy. The end of it is something else.

**[Download the patch (v1.0)](https://github.com/suddenlythis/dioramos-psx-english/releases/tag/v1.0)**
 · [How to install](INSTALL.md) · [Checksums](SHA1SUMS.txt)

<p align="center">
  <img src="screenshots/01_title.png" alt="The title screen">
</p>

## Progress

Version 1.0: the whole game in English, from all eleven stories to the movies, the menus and the help panels.

| Area | Status | Details |
|---|---|---|
| Story | Done | All 11 stories, about 3,300 text boxes |
| Movies | Done | The opening and all 11 endings |
| Weapons and items | Done | Names, special moves and the help panels |
| Menus and messages | Done | Title, map, arena, shop, options, battle and memory card |
| Voices | Nothing to translate | The game has no spoken lines, only grunts and laughs |
| Tested on | DuckStation, PCSX-Redux | |

## About the game

| | |
|---|---|
| Released | 30 November 2000, Japan only |
| Genre | Strategy |
| Players | 1-4 |
| Publisher | Ponos |
| Developer | Ponos |
| Director | Takafumi Masuda (planning, scenario, characters) |
| Platform | PS1 |
| Product code | SLPS-02797 |

It was never released outside Japan.

In the world of Edun, warriors, thieves, witches and monsters hunt for ten stones called the Dioramos, said to grant any wish. Pick a hero, team up with Tink the fairy, roll the dice and beat everyone else on the board to their stones. The first half of every story is a comedy. The end of it is something else.

## Screenshots

| | |
|---|---|
| ![The opening. The world of Edun](screenshots/02_opening.png) | ![Tink the fairy senses a Dioramos stone nearby](screenshots/03_dialogue.png) |
| ![A fight on the board: Item, Offense, Dice and Defense](screenshots/04_battle.png) | ![Zexy picks a weapon on her turn](screenshots/05_weapons.png) |
| ![Pick a hero: Zexy the witch](screenshots/06_heroes.png) | ![Zexy jumps to conclusions](screenshots/07_zexy.png) |
| ![Rolling the dice](screenshots/08_dice.png) | ![Choosing a defense: Dodge, Guard, Counter or Loot Guard](screenshots/09_defense.png) |

## How to patch

Short version: patch your `Dioramos (Japan).bin` with the `.xdelta` file and open the result
in a PlayStation emulator such as DuckStation, or a console that runs disc images.

Full instructions, with the checksums to verify your files and the result, are in [INSTALL.md](INSTALL.md).

A save state made on the Japanese game keeps the old pictures in memory, so boot the game fresh after patching. Memory card saves work.

## About this translation

- Each character has a voice of their own. Fuma speaks like a period drama, and his "de gozaru" is "verily".
- Oiran speaks the Osaka dialect, which is a light Southern drawl here.
- Names follow the spellings in the game and its manual where it gives them.

## What is in English

- All 11 stories, about 3,300 text boxes.
- The opening movie and all 11 endings.
- Weapon and item names, special moves and the help panels.
- The title, map, arena, shop, options, battle and memory card screens.
- The title of the save file on the memory card.

## What was changed in the game

English takes more room than Japanese, so besides the words the patch changes how the game draws its
text. Nothing about the story, the events or the rules was changed.

- Almost all of the game's text is stored as pictures, including the story. These were redrawn in English, in the same places and colors. The one exception is the title of the save file, which is ordinary text.
- The Japanese was removed from the movies and English lettering put in. Captions in the opening have a soft dark panel behind them. Sound, length and timing are the same.
- The small Japanese name above the logo (ディオラムス) was taken out of the title screen and the opening movie.
- The title screen has a translation credit under the picture.
- Nothing on the disc was moved, and the patched image has the same size as the original.

## Not translated

- Lettering that is scenery, such as the plaques in the dojo of one ending and the decorations in the shop.
- A company logo in the staff roll. The staff roll itself was already in English.

If you find a problem, please open an issue and say where in the game it happened.

## Version history

| Version | Date | Notes |
|---|---|---|
| v1.0 | 2026-12-30 | First release. The whole game in English. |

---

This is an unofficial, non-commercial fan work. Dioramos and everything in it belong to their
owners. The patch contains no game data that can be used without an original copy of the game.
