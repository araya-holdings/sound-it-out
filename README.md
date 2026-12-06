# Sound It Out

A learn-to-read web app for early, struggling and dyslexic readers. It is a single static page (`index.html`) with no build step.

## What it does

- **Reading check**: letter sounds, word reading and a timed page read aloud. It sets a starting level and a help plan.
- **Sounds**: 34 letter and letter-team tiles with pictures and example words.
- **Blend words**: tap each sound, then blend the tiles into a word (4 levels).
- **Syllables**: clap through longer words part by part.
- **Read**: sentences read aloud with word highlighting, plus an optional reading ruler.
- **Listen and pick**: hear a word and choose the one that matches.
- **My progress**: stars, a daily streak and words learned per level.
- **Reading settings**: font (Andika, Lexend, Atkinson Hyperlegible), text size, letter and line spacing, page tint, speech speed and voice.

## Run it

Open `index.html` in a browser, or serve the folder with any static server:

```sh
python3 -m http.server 8000
```

Read-aloud uses the browser's Web Speech API. Progress is saved in the browser's localStorage.
