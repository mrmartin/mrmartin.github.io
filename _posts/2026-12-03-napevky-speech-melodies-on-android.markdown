---
layout: post
title:  "Nápěvky on Android: write down what a sentence sounds like"
date:   2026-12-03 13:00:00 +0000
categories: software music
---
{% include analytics.html %}

[Leoš Janáček](https://en.wikipedia.org/wiki/Leo%C5%A1_Jan%C3%A1%C4%8Dek) carried a notebook for forty years and wrote down what people sounded like: the tune and rhythm of a sentence on a stave, with the words underneath. He called them *nápěvky mluvy*, speech melodies, and he did the same for birds, dogs and a squeaking gate.

[nápěvky](https://github.com/mrmartin/automontage) is my tool that does this for a recording. Until now it was a command-line program. I now have it as an Android app, so the notebook is in my pocket, as his was.

![The app showing "Ask not what your country can do for you" as notes in the bass clef, with each syllable under its note]({{ "/images/napevky-android-kennedy.png" | relative_url }}){: width="360"}

*Kennedy's "Ask not what your country can do for you", notated on the phone*

## What the app does

- Record a few seconds, or import a sound file.
- The app finds the pitch and rhythm and engraves them as notation: clef, tempo, dynamics, slides between notes.
- The spoken words go under the notes, split into syllables, in Czech or English.
- Play back the recording, or the notation played by a synthesiser, to hear how close they are.
- Every page is kept in a notebook on the phone.

## How it was built

I instructed Claude to build it, working on a spare phone attached to my server while I tried each build on my own phone.

The engine was ported from Python to Kotlin with no libraries, stage by stage. Each stage is tested against data dumped from the Python version, and the final notation file must be identical byte for byte. The notation is engraved on the phone by [Verovio](https://www.verovio.org/), with no network connection.

Real recordings are worse than test files. A phone recording starts and ends with the tap on the button, and there is always a fridge or a street behind the voice. I gave Claude a long voice memo of mine to measure against, and the engine now ignores steady background noise and drops taps and thumps that are clear of the voice.

The words are the one part that leaves the phone: the recording goes to a speech recogniser I run myself, and the text comes back. With words switched off, nothing leaves the phone.

## What is not right yet

- A tap that overlaps the first or last syllable can still change that note.
- The recogniser gives the time of each sentence, not each word, so a syllable sometimes sits under a neighbouring note. They can be corrected by hand.

The app is for my own use for now and is not published. The command-line tool and its examples are [on GitHub](https://github.com/mrmartin/automontage).
