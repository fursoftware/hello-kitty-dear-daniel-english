# Hello Kitty & Dear Daniel: Dream Adventure: English translation

A fan-made English translation of **Hello Kitty to Dear Daniel no Dream Adventure**,
a Japan-only Game Boy Color game starring Sanrio's Hello Kitty and Dear Daniel.

| Title screen | Main menu | Story | Costumes |
|:---:|:---:|:---:|:---:|
| ![Title screen](images/01-title.png) | ![The main menu with Play Game selected](images/02-main-menu.png) | ![Kitty beside a giant tree in a story scene](images/03-story.png) | ![The Angel costume, which lets Kitty fly](images/04-costumes.png) |
| **Bean Tree** | **Bermuda** | **Japan** | **Neverland** |
| ![Flying over the giant beanstalk](images/05-bean-tree.png) | ![Underwater ruins in Bermuda](images/06-bermuda.png) | ![A temple at dusk in Japan](images/07-japan.png) | ![Scoring 400 points in the Neverland forest](images/08-neverland.png) |
| **Ice Castle** | **Love Shot minigame** | **Photo album** | **Puroland** |
| ![Defeating an enemy in the Ice Castle](images/09-ice-castle.png) | ![Dodging Fenrir's attack](images/10-love-shot.png) | ![Kitty posing in an American canyon](images/11-photos.png) | ![Walking around Puroland](images/12-puroland.png) |

## What is translated

- **Story:** the opening, the story scenes and the endings.
- **Gameplay:** stage and place names, hints, costumes, the pause menu, stage results and Game Over.
- **Side content:** Puroland, the three minigames and their rules, the albums, game records, music titles and souvenirs.
- **Link cable:** the screens for sending photos and gifts to another player.
- **Graphics:** the title logo, menus, map labels, banners and buttons.

## How to play

You need your own copy of the Japanese game. **No ROM is included here, so please don't ask for one.**

| Original ROM | |
|---|---|
| Size | 1,048,576 bytes |
| CRC32 | `018EED29` |
| SHA-1 | `a726c5847112289720d6587bf63778c839245c49` |

1. Download the patch: [hello-kitty-dear-daniel-english-v1.1.bps](../../raw/main/patch/hello-kitty-dear-daniel-english-v1.1.bps). Older versions are on the [releases page](../../releases).
2. Open a BPS patcher, such as [Rom Patcher JS](https://www.marcrobledo.com/RomPatcher.js/) in your browser or Floating IPS.
3. Choose your original ROM and the patch, then apply it.
4. Play the new ROM in a Game Boy Color emulator, or on real hardware with a flashcart. It has been started on a real Game Boy with an EverDrive-style flashcart, but not played all the way through on one.

If you have Python 3, you can download this whole repository and use the included script instead:

    python3 apply_bps.py "Dream Adventure (Japan).gbc" patch/hello-kitty-dear-daniel-english-v1.1.bps "Dream Adventure (English).gbc"

The patched ROM should be 2,097,152 bytes with CRC32 `D5DB1C9B`. It is bigger than the original to make room for the English text and graphics.

**Entering your name:** the name screen opens on a page of Japanese letters. Press **SELECT** twice to get to A-Z, and **START** to jump to END when you are done.

## Known issues

- The whole game has not been played through in English yet, so some screens may still have problems.
- The Japanese letter pages on the name screen are kept on purpose.
- Sending photos and gifts was tested with two linked copies of this translation in an emulator, but not with real Game Boys or with a Japanese copy.
- Savestates only work with the version they were made in. Normal in-game saves are fine.

Found a bug or some leftover Japanese? Please open an [issue](../../issues) and say where you were in the game. A screenshot helps a lot.

## Changes

- **v1.1:** Redrawn title screen: cleaner logo lettering, readable names, a matching PRESS START, and no stray pixels or cut-off edges. Saves from v1.0 still work.
- **v1.0:** First public release.

## Credits

- **fursoftware:** project
- **Claude (Anthropic):** translation, programming and testing
- **mGBA** and **SameBoy**, used for testing

This is an unofficial, non-commercial fan project. It is not affiliated with or endorsed by Sanrio or the game's publisher.
Hello Kitty, Dear Daniel and the original game belong to their respective owners.
