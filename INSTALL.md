# Installing Dioramos, the English translation (v1.0)

The download contains only the changes to the game's files, not the game. You need your own copy of
**Dioramos (Japan)** (SLPS-02797), the Redump version.

## What you need

- The Japanese game as in the Redump version. The file that gets patched must be exactly:

  | File | Size | SHA-1 |
  |---|---|---|
  | `Dioramos (Japan).bin` | 662,389,056 bytes | `9e9f0eb54cf38d2c0e9749f43d1ac1c3ba14eaf0` |

  Your file may have another name. What matters is the size and the checksum. With any other file
  the patch refuses to apply.
- xdelta3, or a front end for it such as Delta Patcher or xdelta UI. Rom Patcher JS in a web browser also applies `.xdelta` files. The download does not include a patching program.
- A PlayStation emulator such as DuckStation, or a console that runs disc images.

## What is in the zip

| File | What it is |
|---|---|
| `Dioramos-EN-v1.0.xdelta` | The patch |
| `Dioramos (English).cue` | Goes next to the patched file |
| `README.txt` | The release notes, with these steps |

## How to apply

### With Delta Patcher

1. Original file = your `Dioramos (Japan).bin`
2. XDelta patch = `Dioramos-EN-v1.0.xdelta`
3. Tick "Backup original file" in the settings, then Apply patch.
4. Rename the patched file to `Dioramos (English).bin`.

### With the command line

```
xdelta3 -d -s "Dioramos (Japan).bin" "Dioramos-EN-v1.0.xdelta" "Dioramos (English).bin"
```

To check the result, the patched file must be:

| File | Size | SHA-1 |
|---|---|---|
| `Dioramos (English).bin` | 662,389,056 bytes | `f75468c575359a6187b56e26a4ddc7a34a6db6e8` |

## After patching

- A save state made on the Japanese game keeps the old pictures in memory, so boot the game fresh after patching. Memory card saves work.
- Saves made with the Japanese game keep their Japanese text in the save list until they are overwritten.

## Problems

- "The patch does not apply" or a checksum error: your file is not the Redump version, or it was already
  patched. Start again from an untouched copy.
- The game shows Japanese text after loading a save state: the state was made with the Japanese game.
  Boot the game fresh.

If something else goes wrong, open an issue on the project page and say which file you patched and what
happened.
