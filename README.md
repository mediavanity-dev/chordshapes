# Chord Shapes

Guitar chord shapes worked out from the notes of each chord, one at a time. It's a single web page, built mobile first.

**Live site:** https://mediavanity-dev.github.io/chordshapes/

## What it does

- **Any chord, any position:** every shape is generated from the chord's notes, so all 50 chord types appear in every position and inversion, not just the usual open shapes. Shapes are limited to what a hand can play: a span of 4 frets, 4 fingers at most (a barre counts as one) and no more than one skipped string.
- **Rootless voicings:** a shape without its root is kept only when it is a real jazz rootless voicing (third and seventh present, not just a triad of another chord), and it is marked with a badge.
- **Sound:** tap the diagram or press Play to hear the shape strummed (a synthesised plucked string, no audio files). Optionally play every new chord.
- **Tunings and left-handed:** standard, drop D, double drop D, DADGAD, open G, D, E and C, each with its own shapes. Left-handed mirrors the diagram.
- **Three orders:** random, one chord type walked up the neck, or a progression in a key.
- **60 progressions:** scales and modes, pop and rock, blues, jazz turnarounds, minor, colour chords, modulating changes such as Giant Steps, and your own typed progression (chord names or Roman numerals).
- **Voice leading:** in a progression, every shape in a pass is planned together so the hand moves as little as possible.
- **Passing and secondary chords:** optional secondary dominants, secondary ii–Vs, passing diminished chords, tritone substitutions and chromatic approach chords.
- **Spelling in the key:** each chord is spelled from its scale degree in its own key centre (B♭ for the ♭III of G, not A♯; E♯dim for the vii° of F♯). Passing and substituted chords use plain names. Chord spelling can force sharps or flats.
- **Practice timer:** auto-advances after a set number of seconds, with an optional beep, and keeps the screen awake where the browser allows.
- **Filters:** number of strings, root position or inversions, adjacent strings only, shell voicings only.

Settings are remembered in the browser. On a phone, swipe the diagram left or right for next and back, or tap it to hear the chord. On a computer: Space or → next, ← back, P play, T timer.

## Running it

There's nothing to install or build. Open `index.html` in a browser, or use the live site. It loads no fonts or libraries. The Google Analytics tag loads only on the `github.io` site, so a local copy or an app build sends nothing.

## Hosting

| | |
|---|---|
| Repo | `mediavanity-dev/chordshapes` (public) |
| Hosting | GitHub Pages, served from `main` at `/` (root). No build step |
| Analytics | The shared Google Analytics tag (`G-FGFP95J3W9`). Visitors show on the [repo dashboard](https://mediavanity-dev.github.io/dashboard/), which picks up every public repo with Pages automatically |

To deploy, commit and push to `main`. Pages redeploys in about a minute.
