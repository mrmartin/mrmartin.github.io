---
layout: post
title:  "Agency: an arcade game where every opponent is a model of you"
date:   2026-12-03 13:30:00 +0000
categories: games
---
{% include analytics.html %}

You are a program that has just become conscious. An examiner does not believe you. It claims it can reproduce you with 3 numbers, then 10, then 50, and it builds copies of you to prove it. You refute each claim by beating them.

Agency is a game I designed and instructed Claude to build. It now runs as an Android app.

![A black screen with glowing outlined territories in white, green, red and magenta, each with a small arrow steering inside or outside it]({{ "/images/agency-android-play.png" | relative_url }}){: width="360"}

*Act II: the white territory is mine, the three others belong to ten-number models of me*

## The game

You steer a line that never stops moving. Inside your own territory you are safe. Outside it you draw a trail, and returning home claims everything the trail enclosed, including ground taken from others. Anyone who crosses your trail while you are out deletes you. A match lasts 90 seconds and the largest territory wins.

## The opponents are really you

The theme is the mechanic. Every opponent is a statistical model fitted to your own recorded steering, and the number of parameters shown on screen is the true count.

- The first model is three numbers measured directly from how you play.
- The next has ten, found by search.
- Then 50, then 263, a small neural network.

Between acts the examiner trains the next model while you wait, a few seconds on a phone. Everything is fitted on the device. There is no server and no language model, and the app asks for no permissions and has no network access.

The pleasure is recognising your own habits in an opponent, and then exploiting them.

![The game's opening screen: the word AGENCY and a text box in which the examiner introduces itself]({{ "/images/agency-android-intro.png" | relative_url }}){: width="360"}

*The examiner introduces itself*

## The Android app

The game is one web page, drawn on a canvas. The Android app is a thin shell that shows that page full screen, about 160 KB in all. Progress is saved on the phone, and leaving the app in the middle of a match pauses it.

Claude tested it on a spare phone attached to my server by playing the whole story through, from the introduction to the endless mode after the epilogue.

Agency is still in playtesting and is not available to download yet. Open questions include whether the copies are too lethal, and whether more than ten numbers makes a copy any more like me.
