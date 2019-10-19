The idea is to transform the scenario of the game from fighting on top of the skyscrapers to the roof of the dome of Milan.

## Scenery
The original game had a routine that was generating 10 buildings at random heights. The first attempt was to fix the heights to reproduce the skyline of the dome:

![](https://github.com/rmanicardi/ouas2019/raw/master/docs/blog/IMG-5735.jpg)

But I wasn't happy about the result to I ended up in drawing a fixed scenario:

![](https://github.com/rmanicardi/ouas2019/raw/master/docs/blog/IMG-5762.jpg)

## Sound
Then it was time for the music. I wanted to minimise the effort and reuse as much as possible the logic used to play the notes but I had to work on it a bit too.
As first step I remapped the basic twelve notes in an array then evolved the basic logic to declare the music track. The original approach was to use a string in which each character's PETSCII index represented the index of the note frequency defined in the note's array. Octave and note's duration was defined before playing each note sequence.
I've evolved this logic by defining a triple of characters with duration, note index and octave to get more flexibility.


I then had to get the right notes to play for [a famous popular song of Milan](http://www.canzon.milan.it/spartiti/Madonina%20spartito.gif) and map them with the right sequence of characters. It was a good reason to switch on my Casio keyboard from early 90s

![](https://github.com/rmanicardi/ouas2019/raw/master/docs/blog/IMG-5818.jpg)

## Characters
Finally I wanted to review the sprite of the sun and transform it in the iconic golden statue of Mary who sits on top of the building. To do that I decided to create a custom sprite designer [using Excel](https://github.com/rmanicardi/ouas2019/raw/master/docs/madonna1.xlsx).

## Next Steps
I would like to continue working on gameplay, testing and refinement on the battleground but I'm happy of the result gained so far!


