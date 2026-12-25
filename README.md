# rsvp-e-reader-pi13

An e-reader that shows EPUB books one word at a time ([RSVP](https://en.wikipedia.org/wiki/Rapid_serial_visual_presentation)), made for a Raspberry Pi with a 240×240 screen and 12 physical buttons.

You keep your eyes on the middle of the screen and the words come to you. Longer words and ends of sentences stay longer, and each book remembers where you stopped.

![Button layout: action, keyboard key and GPIO pin of each button](layout.png)

## Features

- **Reads `.epub` files directly** from the `books/` folder, with no conversion.
- **Adaptive timing**: the delay depends on word length and punctuation, and can be adjusted from 50% to 150%.
- **Navigation**: pause, jump 10 words, change chapter.
- **Progress saved** for each book.
- **Progress bars** for the chapter, book, battery and delay, which one button hides or shows.
- **Eight themes**: dark, light, matrix, pastel, sepia, red, blue and amber.
- **Three languages**: English, French and Spanish.
- **Runs on Windows too**, with the keyboard replacing the buttons, for development.

## Getting started

You need Python 3.9 or newer with tkinter.

### Raspberry Pi

1. Install the dependencies:

   ```bash
   sudo apt install python3-tk python3-gpiozero python3-smbus
   ```

   `python3-smbus` is only used to read the battery. Inside a virtual environment, use `pip install gpiozero smbus2` instead (gpiozero also needs a pin library there, such as `lgpio`).

2. To see the battery level, enable I2C: `sudo raspi-config` → Interface Options → I2C.

3. Get the project and start it from the Pi's desktop session:

   ```bash
   git clone https://github.com/cedric-dem/rsvp-e-reader-pi13.git
   cd rsvp-e-reader-pi13
   python3 run_ui.py
   ```

To start the reader at boot, launch `python3 /path/to/run_ui.py` from the desktop autostart of the Pi.

### Windows

```bash
pip install keyboard
python run_ui.py
```

> **Two things to know on Windows**
> - Keys are captured globally: they control the reader even when another window has the focus.
> - **Shutdown Pi** really shuts down the PC, immediately.

### Reading a book

1. Put your `.epub` files in `books/`. Keep only EPUB files there: every visible file is listed, and opening anything else fails.
2. Open **Books list**, move with *right top* / *right down*, and validate with *right right*.
3. Press *top right* to leave the book. **This is what saves your progress**: closing the program any other way while reading loses the progress of that session.

## Controls

The keys are the Windows equivalents of the buttons.

| Button             | GPIO | Key | While reading                 | In menus             |
|--------------------|------|-----|-------------------------------|----------------------|
| Left square (top)  | 23   | E   | Hide / show the progress bars | —                    |
| Top left           | 19   | A   | Toggle fullscreen             | Toggle fullscreen    |
| Left top           | 5    | Z   | *Reserved: voice reading*     | —                    |
| Left left          | 16   | Q   | Previous chapter              | —                    |
| Left right         | 13   | D   | Next chapter                  | —                    |
| Left down          | 6    | S   | Pause / resume                | —                    |
| Right square (top) | 14   | U   | *Reserved: % / absolute*      | —                    |
| Top right          | 26   | O   | Save and go back to the books | Back to main menu    |
| Right top          | 15   | I   | Faster (−10% delay)           | Move selection up    |
| Right left         | 12   | J   | Go back 10 words              | —                    |
| Right right        | 21   | L   | Skip 10 words                 | Validate selection   |
| Right down         | 20   | K   | Slower (+10% delay)           | Move selection down  |

- Jumps stay inside the current chapter. A jump that would leave it does nothing.
- In **Options**, validating an entry switches to its next value (theme or language).
- **Wiring**: each button connects its GPIO pin (BCM numbering) to ground. The internal pull-ups are enabled, so no resistor is needed.
- GPIO 14 and 15 are also the Pi's serial port: disable the serial port in `raspi-config` if these two buttons don't respond.

## Reader screen

```
┌───────────────────────────────────────────┐
│ This page progression : 120 / 2 040 words │  words in the chapter
│ Book progression : 3 / 27 pages           │  chapters in the book
│ Book total words : 9 500 / 81 000         │  words in the book
│                                           │
│                  current                  │
│                                           │
│ Battery : 42 %                            │
│ Delay : 100%                              │  empty = 50%, full = 150%
└───────────────────────────────────────────┘
```

Each line is a progress bar with its text written over it. A "page" is a chapter file of the EPUB (one entry of its spine), not a printed page.

At the end of a chapter, reading continues with the next one. If a chapter contains no text, the screen shows "empty page" and reading waits there: press *next chapter* to continue.

## Reading speed

The display time of a word, in seconds, is:

```
OFFSET_DELAY_MS + punctuation × (word length / WORD_SIZE_REFERENCE) × GENERAL_DELAY × delay%
```

`punctuation` is 2 for a word ending with `.`, 1.5 for one ending with `,` and 1 otherwise. With the default settings, a 5-letter word without punctuation gives:

| Delay | Time per word | Approximate speed |
|-------|---------------|-------------------|
| 50%   | 0.225 s       | 267 words/min     |
| 100%  | 0.300 s       | 200 words/min     |
| 150%  | 0.375 s       | 160 words/min     |

The delay goes back to 100% each time the program starts. To read faster than the buttons allow, lower `OFFSET_DELAY_MS`, `GENERAL_DELAY` or `MIN_DELAY_PERCENTAGE`.

## Configuration

Settings are in the `CONFIGURATION` dictionary at the top of [`run_ui.py`](run_ui.py).

| Key                     | Default                | Purpose                                                     |
|-------------------------|------------------------|-------------------------------------------------------------|
| **Display**             |                        |                                                             |
| `FULLSCREEN_ON_STARTUP` | `False`                | Start in fullscreen                                         |
| `RESOLUTION`            | `"240x240"`            | Window size                                                 |
| `BOOKS_VISIBLE_AT_ONCE` | `4`                    | Books shown at once in the list                             |
| `WORD_FONT_SIZE`        | `42`                   | Font size of the current word                               |
| `INFO_FONT_SIZE`        | `20`                   | Font size of the progress bar texts                         |
| **Reading**             |                        |                                                             |
| `GENERAL_DELAY`         | `0.15`                 | Seconds for a word of the reference length at 100%          |
| `OFFSET_DELAY_MS`       | `0.15`                 | Constant added to every word, in **seconds** despite its name |
| `WORD_SIZE_REFERENCE`   | `5`                    | Reference word length                                       |
| `DOT_DELAY`             | `2.0`                  | Multiplier for words ending with `.`                        |
| `COMMA_DELAY`           | `1.5`                  | Multiplier for words ending with `,`                        |
| `STEP_PERCENTAGE`       | `10`                   | Delay change per button press                               |
| `MIN_DELAY_PERCENTAGE`  | `50`                   | Lowest delay (fastest reading)                              |
| `MAX_DELAY_PERCENTAGE`  | `150`                  | Highest delay (slowest reading)                             |
| `JUMP_WORDS_QTY`        | `10`                   | Words skipped by the jump buttons                           |
| **Files**               |                        | *Next to the script by default*                             |
| `BOOKS_FOLDER`          | `books/`               | Where the EPUB files are                                    |
| `BOOK_PROGRESSION_FILE` | `book_progression.pkl` | Saved progress of every book                                |
| `SETTINGS_FILE`         | `settings.pkl`         | Saved theme and language                                    |
| **Battery and debug**   |                        |                                                             |
| `BATTERY_REFRESH_MS`    | `30000`                | Time between battery reads, in milliseconds                 |
| `MOCK_BATTERY_LEVEL`    | `42`                   | Level shown when no real level is available                 |
| `LOGGING`               | `False`                | Print what the program does, including failed battery reads |

### Adding a theme or a language

- **Theme**: add an entry to `THEMES` with its three colors (`BASE_COLOR`, `SURFACE_COLOR`, `ACCENT_COLOR`). To translate its name, add a `theme_<name>` key to `TRANSLATIONS`.
- **Language**: copy the `en` block of `TRANSLATIONS` under a new code and translate its values. Missing keys fall back to English.

Both then appear in the options menu automatically.

## Battery

The battery level comes from a UPS hat with a CW2015 fuel gauge, read over I2C (bus 1, address `0x62`). The hat is optional: without it, the reader works and shows a placeholder level.

| Battery bar shows                              | Meaning                                                             |
|------------------------------------------------|---------------------------------------------------------------------|
| `Battery : 87 %`                               | Real level. It stays on screen if a later read fails.               |
| `Battery : 42 % (on Windows)`                  | Placeholder: there is no battery hat on Windows                     |
| `Battery : 42 % (error 121)`                   | Nothing answered on the I2C bus: check that the hat is connected    |
| `Battery : 42 % (error 2)`                     | The I2C bus was not found: check that I2C is enabled                |
| `Battery : 42 % (error ModuleNotFoundError)`   | Neither `smbus` nor `smbus2` is installed                           |

To check the hat from a terminal on the Pi:

```bash
python3 run_ui.py --battery
```

This prints the voltage, the charge and whether the power adapter is plugged in (GPIO 4) every 2 seconds, until Ctrl+C. It also needs `RPi.GPIO` (`sudo apt install python3-rpi.gpio`).

## Troubleshooting

- **Buttons or keys do nothing**: set `LOGGING` to `True` and start the reader from a terminal. Every press that reaches the program is printed.
- **"Shutdown Pi" does nothing**: it runs `sudo shutdown -h now`, so the user needs sudo rights without a password.
- **Start over in every book**: delete `book_progression.pkl`. Delete `settings.pkl` to reset the theme and language.

## Project structure

```
rsvp-e-reader-pi13/
├── run_ui.py               # the whole application
├── books/                  # your .epub files
├── layout.png              # button layout
├── layout.pdn              # source of layout.png (Paint.NET)
├── book_progression.pkl    # saved progress (created automatically)
└── settings.pkl            # saved settings (created automatically)
```

## Roadmap

- Voice reading through a speaker (*left top* button)
- Switch the progress texts between percentage and absolute values (*right square* button)
- Save progress when the program is closed while reading, not only when leaving the book
