Get your starter code here: https://classroom.github.com/a/IB_oP7Rw

# Choose a game to refactor & test

In the repository there are 16 classic arcade games. Play some of the games. Look at the source code for some of the games. Choose one game to work on for this assignment. I recommend choosing one of Tetris, Minesweeper, Arkanoid, Racing, or Bejewelled. You can choose some other game, but it might be too simple or too complex for this assignment. You cannot choose Xonix as that is used as an example for refactoring and tests.   

# Understanding the code

Understanding an unfamiliar codebase can be a daunting challenge. The code in these games has been specially chooses to be mostly understandable for students of your level. But it will ae a bit of work and time understand it enough to start adding features.

## Start reading the code

Read the code for you game, you will probably not understand most the code straight away, that is OK and expected. You will need to read the code a few times. You will begin to understand what various lines of code do. 

Spend time reading through the code. Start with the main game loop or entry point of the application and follow the flow of the game's execution. Take notes on how different parts of the game are structured. What are the 3 or 4 "big" tasks that are done in the game loop? 

## Run the Code:
Run the code in a debug mode. Use breakpoints, and step through the code to see how it flows. This will also help you understand the logic and when and why certain pieces of code are executed. 

## Add some comments
Put in comments on lines which you think you understand. Also focus on loops, can you understand what each loop is doing, why it is there, even if you don't understand exactly how it works?

# Initial Refactoring

Begin to refactor the code to make it more readable. (commit the code after each refactoring, **prefix each refactor commit message with “refactor:” and then a description of the refactor)** 

Do at least 5 different types of refactoring

## Suggested refactoring's:

- Rename variables
- Remove magic numbers (literals)
- Add explanatory variables
- Extract related code into functions e.g. Drawing, updating, user input, setup. Make sure the code still works after each change. This will require manual testing as we have no automated test yet.
- Encapsulate the data and behaviour for each game entity (ball, piece, alien, whatever), into it’s own class. Important: each of these new classes should NOT contain any SFML dependencies if possible
- Any other sensible refactoring's (even if you don't know name of the refactor)

**Important: extract at least one (non-trivial) function or class which will be testable**  <==========

# Submission - Slightly complex process, so read carefully and compare your images to the screenshot at the end

At the end of this process you should have several commits, each commit should contain **exactly** one refactoring. 


![image](https://github.com/KenPowerClassroom/SoftwareEngineeringforGamesI/assets/105429/7ae34084-73f1-4f2f-a836-1af7689c8522)

![image](https://github.com/KenPowerClassroom/SoftwareEngineeringforGamesI/assets/105429/d0add1b8-181b-413a-a023-9a8f5cce4389)

![image](https://github.com/KenPowerClassroom/SoftwareEngineeringforGamesI/assets/105429/c1c12d75-cd7c-47cf-932e-602f9c6cd22a)

![image](https://github.com/KenPowerClassroom/SoftwareEngineeringforGamesI/assets/105429/c87da335-15f8-4def-8c8f-6f33ebf0917c)
![image](https://github.com/KenPowerClassroom/SoftwareEngineeringforGamesI/assets/105429/ea164edc-7023-41ee-9cf7-0aae09f35cfd)
![image](https://github.com/KenPowerClassroom/SoftwareEngineeringforGamesI/assets/105429/d1ea46e1-86c3-407b-935a-59afcfe05646)
![image](https://github.com/KenPowerClassroom/SoftwareEngineeringforGamesI/assets/105429/bb95cc32-6f9b-457f-9266-66936caac26b)



