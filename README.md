# Passwordle

Guess a case-sensitive password in as few tries as possible. Each day brings three puzzles, one per difficulty. Everyone playing the same date and level gets the same password and five hints. New puzzles arrive at local midnight.

[Play Passwordle online](https://passwordle-daily.smokyaria1024.chatgpt.site) with an authorized ChatGPT account, or open the standalone `Passwordle.html` in a browser to play offline.

**Use made-up guesses only.** The game saves guesses and unfinished entries in your browser. Never enter a real password.

## How to play

| Difficulty | Password length | Board size | Repeated characters |
| --- | --- | --- | --- |
| Easy | 4–6 | 6 fields | No |
| Middle | 4–8 | 8 fields | Yes |
| Hard | 4–12 | 12 fields | Yes |

1. Choose a difficulty. Type a guess or tap the on-screen keys. Tap **Shift** to switch between lowercase letters and digits, or uppercase letters and symbols.
2. Fill every field. Press **Space** for unused fields at the left end, right end, or both. The password itself must be one continuous run of at least four characters.
3. Press **Enter** to submit. Correct characters carry over to your next guess. You can still select and edit them.
4. Use **Hint** to reveal a clue. You can review earlier clues for free. Guesses are unlimited.

For example, `␣aB7!␣` is a valid six-field Easy guess. Each `␣` represents a press of the spacebar. A dot in an untouched field means the field still needs input.

### Reading the colors

| Color | Meaning |
| --- | --- |
| Green | The character is in the correct field. |
| Yellow | The character belongs in another field. |
| Blue | The opposite case or paired symbol appears somewhere in the password. |
| Gray | No unmatched copy remains for this guess. |
| Orange | The current hint refers to this field. |

Each character in the answer can match once per guess. The game scores green first, then yellow, then blue. If the answer contains one `a` and you guess two, only one can match that `a`.

Letters pair with their opposite case, such as `a` and `A`. Digits and symbols pair by column.

| Digit | `1` | `2` | `3` | `4` | `5` | `6` | `7` | `8` | `9` | `0` |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Symbol | `.` | `,` | `-` | `#` | `+` | `!` | `?` | `&` | `%` | `*` |

**Keyboard colors follow the cursor.** A solid key shows the strongest result for the selected field. A green border means the character is correct elsewhere. A yellow border means it was misplaced in another field. A miss dims both formats unless a previous match rules that out.

For example, if `5` is yellow in field five, selecting field one gives the `5` key a yellow border. Return to field five and the key turns solid yellow.

### Navigation and statistics

Use **←** and **→** on your keyboard to move between fields. Use the arrows beside the date to change puzzles, or select **Archive** to jump to a date. Click the title to return to the main menu.

**Statistics** tracks each difficulty separately. The bars count puzzles solved in 0–10, 11–15, 16–20 guesses, and further five-guess ranges. Averages include solved puzzles only. Streaks count consecutive puzzle dates, including archive puzzles.

Progress lives in browser `localStorage` and does not sync between devices. The hosted game, local server, and offline file can each have separate histories. Clearing site data removes the corresponding progress.

## Run from source

Passwordle uses HTML, CSS, and JavaScript modules. There are no npm dependencies to install. Run the following commands from the directory containing `package.json`.

### Start a local server

With Python 3 installed, serve the `dist` directory over HTTP so the browser can load the JavaScript modules.

```sh
python -m http.server 8000 --bind 127.0.0.1 --directory dist
```

Open [http://127.0.0.1:8000](http://127.0.0.1:8000). Press **Ctrl+C** in the terminal to stop the server. On systems where Python uses the `python3` command, substitute it for `python`.

### Run the tests

Use Node.js 24 or another version with the built-in test runner.

```sh
node --test
```

The tests cover daily puzzle generation, valid spacing, repeated characters, paired formats, keyboard feedback, date changes, hints, and statistics.

### Build the offline file

```sh
node standalone.mjs
```

This writes or overwrites `../Passwordle.html` **one directory above the project root**. It embeds the scripts, styles, and images so you can open the file directly. Rebuild it after changing the source.

## Project files

| Path | Purpose |
| --- | --- |
| `dist/index.html` | Main menu, game board, and dialogs |
| `dist/style.css` | Responsive layout, field colors, and keyboard styles |
| `dist/game.js` | Puzzle generation, scoring, hints, and guess distribution |
| `dist/app.js` | Input, rendering, browser storage, archive, and statistics |
| `dist/lock.svg`, `dist/twilight.png` | Game artwork |
| `game.test.js` | Automated tests for the game rules |
| `standalone.mjs` | Single-file offline export |
| `.openai/hosting.json` | Static hosting configuration |

Edit the files in `dist/` directly. The hosted site serves that directory without a build step. Keep the daily generator compatible with earlier dates so saved guesses still correspond to their original puzzles.
