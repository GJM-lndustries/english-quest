# English Quest

English Quest is a game-style web app to practice English grammar and vocabulary. The interface is in Spanish. It is made for Spanish speakers who study English around level A2 to B1.

Live demo: https://gjm-lndustries.github.io/english-quest/

![English Quest main menu](docs/screenshot.png)

## Features

- Grammar lessons: multiple-choice questions about verb tenses and conditionals.
- Vocabulary lessons: multiple-choice questions about common words.
- Each lesson has 10 questions, picked in random order from a bank of 20 questions (10 grammar and 10 vocabulary).
- Instant feedback after each answer. If the answer is wrong, the app shows the correct option. Each question has a short explanation in Spanish.
- XP points: each correct answer gives 10 XP, plus a small bonus for correct answers in a row.
- A results screen at the end of each lesson, with the score and the XP earned.
- A day streak counter. It goes up when you open the app on the next day, and it goes back to 1 if you skip a day.
- Levels: you start at A2, reach B1 at 500 XP and B2 at 1000 XP.
- Daily challenge: finish 5 perfect lessons in one day to get 100 bonus XP (once per day).
- Three achievements: finish your first lesson, study 3 days in a row, and get 10 correct answers in a row in one lesson.
- Speaking and Final exam are coming soon.
- Progress is saved in the browser (localStorage), so it stays after you close the page.

## Run locally

No installation is needed.

1. Clone the repository:
   ```bash
   git clone https://github.com/GJM-lndustries/english-quest.git
   ```
2. Open `index.html` in your browser.

## Built with

- HTML
- CSS
- JavaScript
- Google Fonts (Orbitron and Rajdhani)

## License

This project is under the MIT License. See [LICENSE](LICENSE).
