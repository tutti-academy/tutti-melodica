# Tutti Melodica

<img src="teacher/hold.webp" alt="Lía, with her melodica" width="190" align="left">

This is the home of **Lía**, who teaches the melodica in [Tutti Academy](https://tutti-academy.github.io/), a free app to learn an instrument with a teacher, reading the score while the accompaniment plays.

She is made for school: a small keyboard that one blows, of thirty-two keys or of thirty-seven, and songs that everybody knows. Whoever learns it with her has also begun the piano.

<br clear="left">

## Play it

1. Open [Tutti Academy](https://tutti-academy.github.io/) on a phone, a tablet or a computer. There is nothing to install and no account.
2. Tell Maestro Tutti, at the door, that you play the melodica. Lía will be waiting for you.

## What is in it

- **Thirty units in three years**, from five keys under the hand to accompanying others on a stage, with songs from Spain, Latin America and the rest of the world, carols, old dances, and the tunes that everybody plays at secondary school. For a melodica of 32 keys; with a smaller one, nearly everything in the first two years.
- **With the teacher**: twenty pieces that *Beyer*, *Diabelli*, *Reinecke* and *Bartók* wrote for whoever begins, with the five notes of one hand, while the teacher plays the rest. They are in this library, and the others come with the app.
- **A hundred and seventy-six lessons, where one does things**: touch a key, find it with the lights out, clap, choose between two fingerings, find the wrong bar, write a tune of one’s own, play. Each unit has its classes, its practice, something for home, and exercises for every day; each year ends with an exam that is played.
- **About the melodica itself**: the tube and the short mouthpiece, the map of the black keys and every C, the round hand and the numbers of its fingers, the air that goes on while the fingers change, the tongue for the notes that repeat, the thumb that passes through the tunnel, and the water after playing. The hand is drawn on the keys, and moves.
- **What the signs of a score mean** is not explained here: that is the course of reading and theory of the academy, which goes side by side with this one, year by year. Each unit says which topics it rests on.
- **The mistakes that everybody makes** have their own page: a breath for each key, flat fingers, a finger that hammers instead of the tongue, a thumb that comes late.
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
   line.mp3          the same notes, prepared to phrase with them
   model.glb         the melodica in three dimensions
pieces/              the music that is only here: score, accompaniment and page of each piece
library.py           checks it all and turns it into what the app reads
```

To build it you only need Python 3.10 or later: `python library.py build`, and `python library.py try` to try it in the app before publishing it. When a change reaches the branch `main`, GitHub publishes it by itself.

## Help us

We do not teach the melodica, and it shows in places. **[What is missing](TODO.md)** says where somebody who does can do the most good: nobody has to know how to program.

[Make a teacher](https://github.com/tutti-academy/tutti-academy.github.io/blob/master/docs/make-a-teacher.md) explains every file.

## Licence

- **Our arrangements, recordings, drawings, texts and `library.py`** are under the [GPL-3.0](LICENSE). The music is in the public domain unless its page says otherwise.
- **The melodica in three dimensions** (`teacher/model.glb`) is [Melodica](https://sketchfab.com/3d-models/melodica-839211426c084e69a659d6b7e9a5ce85), by watermelon256, [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). We gave it other materials, hinges to its keys, and the 32 keys of the ones used at school instead of 37.
- **The sound of the guide** (`teacher/voice.mp3`, `teacher/line.mp3`) is that of a real one: [Hohner Melodica](https://freesound.org/people/fese/packs/1425/), by fese, [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). We made its notes even in pitch and strength, and ready to be held.
