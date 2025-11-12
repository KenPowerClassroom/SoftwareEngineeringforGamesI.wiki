Get your starter code here: https://classroom.github.com/a/qObzKUBL

Deadline: Friday 28th Nov 23:59

# Choose a game to refactor & test

In the repository there are 16 classic arcade games. Play some of the games. Look at the source code for some of the games. Choose one game to work on for this assignment. I recommend choosing one of Tetris, Minesweeper, Arkanoid, Racing, or Bejewelled. You can choose some other game, but it might be too simple or too complex for this assignment. You cannot choose Xonix as that is used as an example for refactoring and tests [see examples here](https://github.com/KenPowerClassroom/SoftwareEngineeringforGamesI/wiki/Case-study:-Refactoring-Xonix). 

During this part of the assignment, **only modify the file containing the game code you are working on, and don't delete any other files in the project.** 

# Understanding the code

Understanding an unfamiliar codebase can be a daunting challenge. The code in these games has been specially chosen to be mostly understandable for students of your level. But it will take a bit of work and time understand it enough to start adding features.

## Start reading the code

Read the code for your game, you will probably not understand most the code straight away, that is OK and expected. You will need to read the code a few times. You will begin to understand what various lines of code do. 

Spend time reading through the code. Start with the main game loop or entry point of the application and follow the flow of the game's execution. Take notes on how different parts of the game are structured. What are the 3 or 4 "big" tasks that are done in the game loop? 

## Run the Code:
Run the code in a debug mode. Use breakpoints, and step through the code to see how it flows. This will also help you understand the logic and when and why certain pieces of code are executed. 

## Add some comments
Put in comments on lines which you think you understand. Also focus on loops, can you understand what each loop is doing, why it is there, even if you don't understand exactly how it works? Also focus on `if` statements, can you explain what decision is being made here. 

# Initial Refactoring

Begin to refactor the code to make it more readable. (commit the code after each refactoring, **prefix each refactor commit message with “refactor:” and then a description of the refactor)** 

Do at least 5 different types of refactoring. After each refactoring, run the game to make sure it still works and that its' behaviour is unchanged.

## Suggested refactoring's:

- Rename variables and or functions with descriptive names
- Remove magic numbers (literals)
- Add explanatory variables
- Extract related code into a function e.g. Drawing, updating, user input, setup. Make sure the code still works after each change. This will require manual testing as we have no automated test yet.
- Encapsulate the data and behaviour for a game entity (ball, board, alien, whatever...), into it’s own class. Important: each of these new classes should NOT contain any SFML dependencies if possible (except for functions responsible input/drawing/rendering)
- Remove Control Flag (In place of that variable, consider using: break, continue, or return)
- Data Clump (2 or more pieces of data that are always close together, put in to a struct or class)
- Duplicate code - Two code fragments look almost identical
- Any other sensible refactoring's (even if you don't know name of the refactor)

## Important: 

**extract at least one (non-trivial) function or class into it's own class, which will need to be testable**  <==========
**This function or class should _not_ use anything from SFML or any other part of the game** separating code from dependencies like this is an important skill in programming. If your new file has includes SFML or includes a file that includes SFML, it will make testing far more difficult.

# Submission - Slightly complex process, so read carefully and compare your submission to the screenshot at the end

At the end of this process you should have several commits, each commit should contain **exactly** one refactoring. Grab a link to each of the
commits you want to submit for this assignment and paste them into the "Create Submission" section for this assignment. When you paste the link it should automatically appear as below (note I have highlighted the commit message). Double check that your submission looks like mine (the only difference will be commit message, repo name and commit-id).  

![image](https://github.com/KenPowerClassroom/SoftwareEngineeringforGamesI/assets/105429/bb95cc32-6f9b-457f-9266-66936caac26b) 



# SFML Version

This project was written for SFML-32bit version 2.5.1, but you can configure it to use the latest SFML version, just change it  in the project properties . You will need to change the linker libraries and include directories (see images below)

![image](https://github.com/user-attachments/assets/f40c39c1-52ff-4078-aab1-e82ac070a858)


![image](https://github.com/user-attachments/assets/6075d1e8-f0a6-497c-ad9d-5a865b520fae)







