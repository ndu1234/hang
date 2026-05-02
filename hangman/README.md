# hangman_

A clean, minimal browser-based Hangman game built with vanilla HTML, CSS, and JavaScript. No frameworks, no dependencies — just open the file and play.

## demo

Open `hangman.html` directly in any browser. No server or install required.

## features

- 25 curated vocabulary words with hint descriptions
- Classic 6-guess limit with progressive stick figure drawing
- Win / Loss / Streak tracker
- Full keyboard support (click buttons or type on your keyboard)
- Shake animation on wrong guess, pop animation on correct guess
- Clean monospace aesthetic

## how to play

1. A hidden word is randomly selected
2. A hint is shown below the blank tiles
3. Guess letters by clicking the on-screen keyboard or pressing keys
4. You have 6 wrong guesses before the game ends
5. Reveal the full word before the figure is complete to win

## project structure

```
hangman/
├── hangman.html   # entire game in one self-contained file
├── README.md      # project overview
└── plan.md        # roadmap and ideas
```

## running locally

### option 1: open directly (quickest)

1. Open the project folder.
2. Open `hangman.html` in your browser (double-click it, or right click → Open With).

### option 2: run with a local server (recommended)

```bash
git clone https://github.com/ndu1234/hang.git
cd hang
python3 -m http.server 8000
```

Then open:

`http://localhost:8000/hangman/hangman.html`

## built with

- HTML5
- CSS3 (custom properties, keyframe animations)
- Vanilla JavaScript
- [DM Sans + DM Mono](https://fonts.google.com/) via Google Fonts
