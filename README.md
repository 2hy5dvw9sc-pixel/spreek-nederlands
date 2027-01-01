# Spreek Nederlands

A Dutch speaking practice app in a single HTML file. Say a phrase, get a Dutch school mark out of 10, and see which words were missed.

## Features

- Two modes with their own links: `#read` (words and phrases to read and hear, no microphone or download) and `#speak` (marked pronunciation)
- A street of canal houses: tap one to choose a level, and its window panes light up as you master phrases
- 120 phrases across five CEFR levels, A1 to C1, each matched to a Dutch exam
- Speech marking, word by word, with sound tips. Listening stops by itself
- Recording, playback and a melody check (pitch, speed, pauses)
- 30 situations to answer in your own words, with example answers
- Word of the day, level checks and a daily streak

## Run it

Serve the folder and open it in Chrome, Edge or Safari:

```
python3 -m http.server 8000
```

Then go to http://localhost:8000. The microphone needs `localhost` or an `https` address. Any static host works, including GitHub Pages.

## Good to know

- Speech recognition is the browser's own service, which may send audio to the browser's maker. Recordings stay in the page.
- Progress is saved in the browser only.
- **On-device listening** (Voice settings; always on for iPhone and iPad, where it loads at start-up): records you, then runs Whisper base (8-bit, via transformers.js) in the browser. About 90 MB from jsDelivr and Hugging Face, cached after the first load. No audio is uploaded.
  - Marks: each word's probability is turned into credit on a log scale (0.005 to 0.4 for base). 16 native FLEURS speakers scored 7.7 to 9.9, median 8.9. "Dutch sound" is P(Dutch) / (P(Dutch) + P(English)) from language detection: on 2-second clips, 15 of 16 natives were at 0.84 or above and 8 of 8 English clips at 0.01 or below. An earlier run had 2 of 10 native 2-second clips far lower, so it only limits the mark and never fails it. No learner recordings were available, so this is not validated against human ratings.
  - Phrases are marked by scoring the recording against the expected words, not by open transcription. On 16 native FLEURS sentences (237 words), base transcribed 46% of words wrong, while scoring accepted 93% of the correct words and rejected all 16 swapped words and all 16 skipped words. Whisper small on 8 sentences: 28% wrong, 97% accepted, 8 of 8 swapped words rejected. That is a small test, and learners' speech may score lower.
  - Whisper tends to translate, so English speech can fit the Dutch phrase. Before marking, the app checks the detected language and compares the fit with the English meaning. On 16 FLEURS sentences recorded in each language: 16 of 16 Dutch accepted, 16 of 16 English rejected, 7 of 7 German rejected. All are native speakers and long sentences; strong accents and very short phrases are untested.
  - "Best" uses Whisper small (about 260 MB). It is slower, and mainly helps Situations, where there is no expected phrase.
- At start-up the page checks the server for a newer version and loads it. **Change the `app-version` meta tag with every release**, or open copies won't update.
- Firefox can record and play back but can't mark speech.
- Written feedback on situations works only when the page runs inside Claude. Elsewhere you compare with the example answer.
- Marks are a practice guide, not an assessment. Phrases and pass marks are not official exam material.

## Editing

Phrases are in `DATA`, situations in `SIT` and words in `WORDS`, all in `index.html`. Progress is saved by position, so don't reorder or insert phrases or situations. The houses are drawn for 24 phrases per level.
