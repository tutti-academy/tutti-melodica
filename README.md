# Tutti Melodica

<img src="teacher/hold.webp" alt="Lía, with her melodica" width="190" align="left">

This is the home of **Lía**, who teaches the melodica in [Tutti Academy](https://tutti-academy.github.io/), a free app to learn an instrument with a teacher, reading the score while the accompaniment plays.

She is made for school: a small keyboard that one blows, of thirty-two keys or of thirty-seven, and songs that everybody knows. Whoever learns it with her has also begun the piano.

<br clear="left">

## Play it

1. Open [Tutti Academy](https://tutti-academy.github.io/) on a phone, a tablet or a computer. There is nothing to install and no account.
2. Tell Maestro Tutti, at the door, that you play the melodica. Lía will be waiting for you.

## What is in it

- **Eighteen units**, from five keys under the hand to a small concert, with about a hundred and fifty pieces: songs from Spain, Latin America and the rest of the world, carols, old dances, and the tunes by Mozart, Verdi or Beethoven that everybody plays at secondary school.
- **With the teacher**: twenty pieces that *Beyer*, *Diabelli*, *Reinecke* and *Bartók* wrote for whoever begins, with the five notes of one hand, while the teacher plays the rest. They are in this library, and the others come with the app.
- **Lessons about the melodica itself**: how to hold it, the shape of the hand, the numbers of the fingers, the air, how the thumb passes below, and where each key is, with the drawing, the sound, and the microphone to see whether it comes out.
- **Lessons about music**: long and short, the staff, the dot, what to do with a hard bar, playing for somebody.
- **By ear**: she plays and you give it back, or she asks and you answer.
- One piece of advice for each song, with its fingers where they matter.

## How it is made

```
library.txt          who makes the library, its name and its licence
teacher/             Lía
   teacher.json      her instrument, her course, her lessons and what she says
   es.json           the same in Spanish
   ….webp            her drawings
   voice.mp3         a few notes, for the guide of the app
pieces/              the music that is only here: score, accompaniment and page of each piece
library.py           checks it all and turns it into what the app reads
```

To build it you only need Python 3.10 or later: `python library.py build`, and `python library.py try` to try it in the app before publishing it. When a change reaches the branch `main`, GitHub publishes it by itself.

## Help us

We do not teach the melodica, and it shows in places. **[What is missing](TODO.md)** says where somebody who does can do the most good: nobody has to know how to program.

[Make a teacher](https://github.com/tutti-academy/tutti-academy.github.io/blob/master/docs/make-a-teacher.md) explains every file.
