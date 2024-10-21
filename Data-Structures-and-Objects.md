This repository is written with JavaScript and not TypeScript, so variables aren't defined with a specific type. However, there are some common conventions used within the project that can help developers understand it better.

#JSON Objects and Arrays

## Potential Word Item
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

`{x: 4, y: 3, term: "Corgi", definition: "Dog breed loved by the former Queen of England", orientation: 0, number: 0}`

All values are stored within a one-dimensional, zero-based indexed array.

## GameObject

This data structure contains puzzle characteristics and is responsible for generating puzzles.

Properties include:
* `allAvailableWords`: Single-dimension, zero-based index array that contains all potential words (`Potential Word Item[]`)
* `wordPool`: Single-dimension, zero-based index array that contains potential words hat match puzzle criteria (e.g., don't exceed puzzle width) and have not been placed in the map (`Potential Word Item[]`)
* `placedWords`: Single-dimension, zero-based index array that contains placed words (`Word Item[]`)
* `grid`: Multi-dimension, zero-based index arrays that contains letter data (`Letter Item[][]`)
* `playfieldSize`: Integer value that defines the size of the puzzle

Functions include:
* `isLocationOutOfBounds(x, y)`: Determines if an X/Y coordinate exceeds the boundaries of the puzzle
* `isLocationOccupied(x, y, ignoreBounds = false)`: Determines if *any* letter exists at the X/Y coordinate
* `isLocationFilled(x, y)`: Determines if a letter at an X/Y coordinate is associated with both a horizontal word and vertical word
* `isLocationOverlapping(x, y, letter = "")`: Determines if the passed-in letter matches the letter set at an X/Y coordinate
* `isLocationValid(x, y, letter, orientation, boundsCheckOnly = false)`: Performs numerous checks to ensure that a new letter can be placed at an X/Y coordinate
* `setLetterAtLocation(x, y, word, letter, orientation)`: Assigns a letter its values at the given X/Y coordinate 
* `setWordAtLocation(x, y, word, orientation)`: Assigns a word and its values at the given X/Y coordinate 
* `testWordsAtLocation(x, y, letter, orientation)`: Tests all words in the word list that contain a specific letter at the given X/Y coordinate
* `validatePuzzle()`: Checks that all placed words are preceded and followed with an empty space