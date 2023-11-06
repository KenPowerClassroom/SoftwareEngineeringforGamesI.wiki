Get your starter code here: https://classroom.github.com/a/IB_oP7Rw

# Choose a game to refactor & test

In the repository there are 16 classic arcade games. Play some of the games. Look at the source code for some of the games. Choose one game to work on for this assignment. I recommend choosing one of Tetris, Minesweeper, Arkanoid, Racing, or Bejewelled. You can choose some other game, but it might be too simple or too complex for this assignment. You cannot choose Xonix as that is used as an example for refactoring and tests.   

# Initial Refactoring

Read the code for you game, you will probably not understand most the code straight away, that is OK and expected. You will need to read the code a few times. You will begin to understand what various lines of code do.

Put in comments on lines which you think you understand. Also focus on loops, can you understand what each loop is doing, why it is there, even if you don't understand exactly how it works?

Begin to refactor the code to make it more readable. (commit the code after each refactoring, **prefix each refactor commit message with “refactor:” and then the description of the refactor)** 

## Suggested refactoring's:

- Rename variables
- Remove magic numbers (literals)
- Add explanatory variables
- Extract related code into functions e.g. Drawing, updating, user input, setup. Make sure the code still works after each change. This will require manual testing as we have no automated test yet.
- Encapsulate the data and behaviour for each game entity (ball, piece, alien, whatever), into it’s own class. Important: each of these new classes should NOT contain any SFML dependencies if possible
- Any other sensible refactoring's (even if you don't know name of the refactor)

**Important: extract at least one (non-trivial) function or class which will be testable**  <==========