At a high-level, the algorithm performs two different collision checks when placing words within the puzzle.

* `Primary` checks ensure that every word is led and trailed by a blank space. For horizontally-placed words, this means a blank space will always be to the left and right of the word whereas for vertically-placed words, a blank space will appear above and below.
* `Secondary` checks ensure that middle letters are surrounded by blank spaces. For horizontally-placed words, this means that middle letters will have a blank space above and below them whereas for vertically-placed words, spaces will appear to the left and right.

The photo below illustrates these two different collision check types.

![Illustration showing primary and secondary collision points with sample words.](https://github.com/kernja/crossword-puzzle/blob/main/img/collision-illustration-01.png?raw=true)

The significant difference between the two checks is that `Secondary` collisions can be ignored when creating an intersection. *Intersections* are a core crossword puzzle characteristic and exist when a letter is shared between one horizontally-placed word and one vertically-placed word.

The photo below illustrates intersections below.

![Illustration showing primary and secondary collision points with two intersecting words.](https://github.com/kernja/crossword-puzzle/blob/main/img/collision-illustration-02.png?raw=true)