# Wordle Solver

A simple web-based tool to help you solve Wordle puzzles by filtering possible words based on your guesses and feedback.

## Live Demo

Visit: `https://YOUR_USERNAME.github.io/wordle-solver/`

## Features

- **Enter guesses**: Type any 5-letter word and press Enter
- **Set feedback colors**: Click tiles to cycle through Grey → Green → Yellow
- **Real-time filtering**: See matching words update instantly
- **Quick word selection**: Click any result to use it as your next guess
- **Mobile-friendly**: Works on phones and tablets
- **No installation**: Runs entirely in your browser

## How to Use

1. **Make a guess** in your Wordle game
2. **Enter the same word** in the solver and press Enter
3. **Click each tile** to match the colors shown in Wordle:
   - **Green**: Letter is correct and in the right position
   - **Yellow**: Letter is in the word but wrong position
   - **Grey**: Letter is not in the word
4. **View matching words** in the results section
5. **Repeat** with your next guess until you find the answer

## Color Legend

| Color | Meaning |
|-------|---------|
| Green | Correct letter, correct position |
| Yellow | Correct letter, wrong position |
| Grey | Letter not in word |

## Tips for Better Guessing

Start with words that use common letters:
- **CRANE** - Uses C, R, A, N, E
- **SLATE** - Uses S, L, A, T, E
- **AUDIO** - Uses A, U, D, I, O (good for vowels)
- **STERN** - Uses S, T, E, R, N

## Local Development

Simply open `index.html` in any modern web browser:

```bash
open index.html
```

No build tools or dependencies required.

## Deployment to GitHub Pages

1. Create a new repository on GitHub
2. Push this code:
   ```bash
   git remote add origin https://github.com/YOUR_USERNAME/wordle-solver.git
   git push -u origin main
   ```
3. Go to Settings → Pages → Source: select `main` branch
4. Your site will be live in a few minutes

## Technical Details

- **Pure HTML/CSS/JS** - No frameworks or dependencies
- **~900 common 5-letter words** included
- **Smart filtering** handles duplicate letters correctly
- **Responsive design** works on all screen sizes

## License

MIT License - Feel free to use, modify, and share.
