A puzzle has several characteristics, such as a word list and playfield width/height. A recursive algorithm is used to place words within the puzzle. As expected, puzzles with long word lists and/or have a large playfield will take longer to generate than those that do not.

The algorithm is kicked off by:
* Selecting a random word from the word list, and
* Placing it horizontally in the middle of the puzzle.

The following steps repeat until no more words can be placed or the word list is empty:
* Iterate through each letter in the placed word (each letter is a "potential intersection point")
* Filter the word list to just those that contain the letter ("potential candidates")
* For each matching letter in a potential candidate:
  * Orient each potential candidate on the board at the potential intersection point
    * If the placed word was horizontal, the potential candidate will be vertical
    * If the placed word was vertical, the potential candidate will be horizontal
  * If no collision exists...
    * Place the potential candidate onto the board
    * Remove the word from the word list
    * Iterate through each letter in the word...
  * If a collision exists...
    * Attempt placement at the next matching letter in the potential candidate
    * If no more matches exist, move onto the next potential candidate

The animated illustration below demonstrates how words are placed by the algorithm.

![Illustration of words being placed in a crossword puzzle by using the algorithm specified above](https://raw.githubusercontent.com/kernja/crossword-puzzle/refs/heads/main/img/generation-process.webp)