# Sound It Out

A learn-to-read web app for early, struggling and dyslexic readers. It is a single static page (`index.html`) with no build step.

## What it does

The app has a light theme with a left-hand menu grouped into Start, Reading: words, Reading: understanding, Vocabulary, Grammar and My progress. On phones the menu becomes a scrolling strip at the top.

- **Placement check**: the only menu item until it is finished. After that the menu shows only the activities that fit the results (for example, no letter sounds or one-syllable words for a strong reader, and word lists start near the placement level). Four adaptive parts that each get harder as the student succeeds and stop when it gets too hard.
  - *Reading: words*: words read aloud, 5 per level across 10 levels (one-syllable words up to academic words like "simultaneously"). Pass 4 of 5 to move up. A helper marks each word, and on the website speech recognition can mark words it hears.
  - *Reading: understanding*: graded passages from Year 1 to Years 9 to 10, 3 questions each. The start passage comes from the word result, and it moves up or down.
  - *Vocabulary*: choose the meaning of a word from 4 choices (or "I don't know") across 6 bands, giving an estimated vocabulary size. Missed words go to My words.
  - *Grammar*: 5 levels of grammar questions (Years 1 to 2 up to Years 9 to 10).
- **My lesson plan**: shows each area as an approximate school year, compares it with the student's school year, and builds a 5-day week of 10-minute blocks. Areas furthest behind get the most time, with links to the right activities and levels.
- **Word lists**: 10 levels of words to read aloud, with syllable splits and read-aloud.
- **Word meanings**: vocabulary practice by band.
- **Grammar practice**: grammar questions by level with an explanation after each answer.
- **Sounds**: 34 letter and letter-team tiles with pictures and example words.
- **Blend words**: tap each sound or syllable, then blend the tiles into a word. Levels 1 to 4 are one-syllable words (short a, short vowels, sh/ch/th/ck, vowel teams). Levels 5 to 8 are two-syllable words, two-syllable words with letter teams, three-syllable words and four-syllable words. Finishing a level offers the next one.
- **Syllables**: clap through longer words part by part.
- **Read**: sentences read aloud with word highlighting, plus an optional reading ruler.
- **Read a story**: 15 short non-fiction stories for teens (football legends, gaming and tech, food from around the world, world cultures) that mix one- to four-syllable words. The reader reads aloud (with optional recording and speech-recognition auto-marking), the hard words are marked, and the app groups them by pattern (long words, vowel teams, bossy r, blends, sight words and more) into a 5-day lesson plan with practice words and a practice screen.
- **Understand**: Year 4 to 6 reading comprehension practice in 10 skills (main idea from key details, main idea of a passage, inferences, author's purpose, cause and effect and text structure, similes and metaphors, context clues, fact or opinion, prefixes and suffixes, characters). One question at a time with an explanation after each answer, a score out of 100 per skill, a session timer, and tap-to-hear for every word. All questions are original.
- **Listen and pick**: hear a word and choose the one that matches.
- **My progress**: stars, a daily streak and words learned per level.
- **Reading settings**: font (Andika, Lexend, Atkinson Hyperlegible), text size, letter and line spacing, page tint, speech speed and voice.

## Read-aloud instructions

For Student 1 (and any Learn to read student) the app reads each page's instructions aloud when the page changes. "Read this page to me" in the menu repeats them, and a setting turns it on or off for any student. The app picks the most natural voice the device offers (for example the "Natural" voices in Microsoft Edge, or Google and enhanced voices in Chrome and Safari), and a specific voice can be chosen in settings.

## Report for the teacher

"Report for my teacher" (under Me) shows placement results with dates, days practised and minutes per area over the last 7 days, practice accuracy (word lists, word meanings, grammar, comprehension skills), recent readings (accuracy, speed, quiz) and words to work on. The student can email it (the teacher's email is typed once and saved on the device), share or copy it, or print and save it as a PDF. Time is counted only while the page is open and in use.

## Log in

Each student logs in with a 4-digit PIN, chosen the first time they log in. "Log out" in the menu returns to the student picker. A forgotten PIN can be reset under Settings and students. PINs are stored on the device only, so they keep students on their own profile but are not real security.

## Students and tracks

Settings and students has a Students section. Each student has their own progress, settings and school year on the device, and one of two tracks. The placement check sets the track automatically (Advanced when understanding or vocabulary is at about Year 7 or above):

- **Learn to read**: sounds, blending, syllables, Levels 1 to 8, teen-interest stories and Year 4 to 6 comprehension.
- **Advanced reading (Years 7 to 10)**: 15 non-fiction articles for teenagers (sport science, gaming and technology, science, culture and history, debates) with Listen first (the app reads the article aloud with highlighting), automatic marking on by default (words light up as speech recognition hears them), a reading report (accuracy level, speed band for Years 7 to 10), a 4-question pop quiz on content and vocabulary after every article, tap-any-word meanings (built-in glossary of the hard words in each article, with an online dictionary for other words on the website), a My words library with flashcards, lesson plans, word analysis for roots, prefixes, suffixes and very long words, and 10 advanced skills (central idea, evidence, bias, persuasive techniques, tone, Greek and Latin roots, academic vocabulary, connectives, arguments and fallacies, theme and point of view).

## Run it

Open `index.html` in a browser, or serve the folder with any static server:

```sh
python3 -m http.server 8000
```

Read-aloud uses the browser's Web Speech API. Progress is saved in the browser's localStorage.
