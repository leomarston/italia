# Italiano

Learn the 1,000 most common words of Italian in 30 days by scrolling cartoons.

**Open it:** https://leomarston.github.io/italia/ (on a phone: Share → Add to Home Screen)

- Days 1–25: 40 new words a day. Every word is a five-second cartoon in which somebody needs it, then the word itself, then two more sentences.
- After every five words comes an episode of one long comedy that uses them. *Trenta giorni*: Uncle Aldo has vanished and left a letter: his flat in Rome goes to Giulia and Marco if they can stand each other for thirty days, with his parrot. The man who rang the bell is called Marco, but he is the wrong one; and the uncle is not far away at all, he is eight steps across the landing, on trial for thirty days himself.
- Days 26–30: no new words, the finale of the story with everything you know.
- A sentence never uses a word you have not met yet, and old words keep coming back: inside new scenes, and as short recalls after 1, 3, 7, 14 and 30 days.
- Everything stays on your phone. No account, no tracking.

## How it is made

`factory/` is the workshop: word list, story plan and the script of all 30 days (`content/`), the drawing engine (`app/`), and the tools that check every day (only words already taught, no repeated lines, staging that works) and record it. A push to `factory/render.json` records the listed days on GitHub Actions: every line is spoken by a synthetic voice, transcribed back by a speech recogniser, and recorded again if it was not understood.

The same workshop makes any language: a word list, a cast and a plan go in, a site comes out. See `factory/SPEC.md`.

## Credits

Scripts and drawings were made with AI (Claude); the drawings are code, no pictures. Voices: [Supertonic 3](https://huggingface.co/Supertone/supertonic-3) (synthetic, OpenRAIL-M). Real sentences used as models: [Tatoeba](https://tatoeba.org) (CC BY 2.0). Word frequency: [FrequencyWords](https://github.com/hermitdave/FrequencyWords) from OpenSubtitles (CC BY-SA 4.0). Dictionary forms: michmech lemmatization lists (ODbL). Fonts: SIL Open Font License.
