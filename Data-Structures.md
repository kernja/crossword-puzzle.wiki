This repository is written with JavaScript and not TypeScript, so variables aren't defined with a specific type. However, there are some common conventions used within the project that can help developers understand it better.

#JSON Objects and Arrays

## Word Item
This data structure specifies a word that can be potentially placed within the puzzle.

* `term`: Potential word to place within the puzzle.
* `definition`: Clue associated with the word.

Example: 

`{term: "corgi", definition: "Dog breed loved by the Royal Family."}`

All values are stored within an one-dimensional, zero-based indexed array.

## Grid Item
This data structure stores data for placed letters within the puzzle. 

* `letter`: Placed letter, or empty string (`""`) by default
* `horizontalTerm`: Word that the letter belongs to, or empty string (`""`) by default
* `verticalTerm`: Word that the letter belongs to, or empty string (`""`) by default

Example: 

`{letter: "A", horizontalTerm: "Banana", verticalTerm: "" }`

All values are stored within a two-dimensional, zero-based indexed array (e.g., `grid[x][y]`) that matches the dimensions of the puzzle.

## Word Item
This data structure holds data for placed words within the puzzle.

* `x`: Horizontal coordinate of the placed word (zero-based index value)
* `y`: Vertical coordinate of the placed word (zero-based index value)
* `term`: Word placed within the puzzle
* `definition`: Clue associated with the word.
* `orientation`: Numerical value that specifies if the word was placed horizontally (0) or vertically (1)
* `number`: Numerical value that specifies which number the word should be assigned in the puzzle. Assigned once all words have been placed.

Example:

`{x: 4, 3: y, term: "Corgi", definition: "Dog breed loved by the former Queen of England", orientation: 0, number: 0}`

