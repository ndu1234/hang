# plan.md — hangman project roadmap

## current state

- [x] Core hangman game loop (guess, reveal, win/lose)
- [x] SVG stick figure with 6 progressive body parts
- [x] On-screen keyboard with correct/wrong state coloring
- [x] Physical keyboard input support
- [x] 25 vocabulary words with hint descriptions
- [x] Win / Loss / Streak stat tracker
- [x] Shake animation on wrong guess
- [x] Pop animation on correct letter reveal
- [x] Clean single-file build (no dependencies)

---

## next steps

### gameplay
- [ ] Difficulty levels — easy (8 guesses), normal (6), hard (4)
- [ ] Word categories — general, tech, construction/BIM, science
- [ ] Category picker on new game screen
- [ ] Timer per round with time-based scoring

### ui / ux
- [ ] Intro/splash screen before first game
- [ ] Win celebration animation (confetti or subtle pulse)
- [ ] Mobile touch optimization (larger key tap targets)
- [ ] Dark mode toggle

### data / persistence
- [ ] Save win/loss/streak to localStorage so stats persist on refresh
- [ ] Track which words have already been played to avoid repeats
- [ ] High score leaderboard (local)

### expansion
- [ ] AI-powered word generator using Claude API (random category, any topic)
- [ ] Multiplayer mode — one player types a word, another guesses
- [ ] GitHub Pages deployment so game is live at a public URL

---

## ideas / backlog

- Sound effects (subtle click on correct, low tone on wrong)
- Hint reveal system — spend a "lifeline" to show one letter
- Export game stats as an image to share

---

## deployment

Once ready to go live:

```bash
# Enable GitHub Pages from repo settings
# Source: main branch / root
# URL will be: https://ndu1234.github.io/hangman
```
