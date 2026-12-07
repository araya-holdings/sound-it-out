# Sound It Out

A learn-to-read web app for early, struggling and dyslexic readers. It is a single static page (`index.html`) with no build step.

## What it does

- **Reading check**: letter sounds, word reading and a timed page read aloud. It sets a starting level and a help plan.
- **Sounds**: 34 letter and letter-team tiles with pictures and example words.
- **Blend words**: tap each sound or syllable, then blend the tiles into a word. Levels 1 to 4 are one-syllable words (short a, short vowels, sh/ch/th/ck, vowel teams). Levels 5 to 8 are two-syllable words, two-syllable words with letter teams, three-syllable words and four-syllable words. Finishing a level offers the next one.
- **Syllables**: clap through longer words part by part.
- **Read**: sentences read aloud with word highlighting, plus an optional reading ruler.
- **Read a story**: 15 short non-fiction stories for teens (football legends, gaming and tech, food from around the world, world cultures) that mix one- to four-syllable words. The reader reads aloud (with optional recording and speech-recognition auto-marking), the hard words are marked, and the app groups them by pattern (long words, vowel teams, bossy r, blends, sight words and more) into a 5-day lesson plan with practice words and a practice screen.
- **Understand**: Year 4 to 6 reading comprehension practice in 10 skills (main idea from key details, main idea of a passage, inferences, author's purpose, cause and effect and text structure, similes and metaphors, context clues, fact or opinion, prefixes and suffixes, characters). One question at a time with an explanation after each answer, a score out of 100 per skill, a session timer, and tap-to-hear for every word. All questions are original.
- **Listen and pick**: hear a word and choose the one that matches.
- **My progress**: stars, a daily streak and words learned per level.
- **Reading settings**: font (Andika, Lexend, Atkinson Hyperlegible), text size, letter and line spacing, page tint, speech speed and voice.

## Students and tracks

Reading settings has a Students section. Each student has their own progress and settings on the device, and one of two tracks:

- **Learn to read**: sounds, blending, syllables, Levels 1 to 8, teen-interest stories and Year 4 to 6 comprehension.
- **Advanced reading (Years 7 to 10)**: 15 non-fiction articles for teenagers (sport science, gaming and technology, science, culture and history, debates) with Listen first (the app reads the article aloud with highlighting), automatic marking on by default (words light up as speech recognition hears them), a reading report (accuracy level, speed band for Years 7 to 10), a 4-question pop quiz on content and vocabulary after every article, tap-any-word meanings (built-in glossary of the hard words in each article, with an online dictionary for other words on the website), a My words library with flashcards, lesson plans, word analysis for roots, prefixes, suffixes and very long words, and 10 advanced skills (central idea, evidence, bias, persuasive techniques, tone, Greek and Latin roots, academic vocabulary, connectives, arguments and fallacies, theme and point of view).

## Run it

Open `index.html` in a browser, or serve the folder with any static server:

```sh
python3 -m http.server 8000
```

Read-aloud uses the browser's Web Speech API. Progress is saved in the browser's localStorage.
