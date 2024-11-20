#  Integrating Google Test and Individual Unit Testing in Your Game Project

## Objective: Individually integrate a Google Test project into your existing game solution and develop unit tests to ensure the robustness of key game functionalities.

# Instructions:

## Google Test Integration:

This step should be already done: Add a Google Test project to your existing game solution.

## Choose subject under test

Choose a non-trivial class or function from Part 1 of your game project that plays a critical role in the game's functionality. This could be a class related to game mechanics, physics, or any key aspect of your game. **Do not choose a function that _directly_ displays graphics/sound or accepts user input from keyboard/mouse**

## Writing Unit Tests:

Develop at least 4 different unit tests for your selected class or function. Focus on tests that validate crucial and complex behaviors of your game.
Ensure that each test is well-documented (clear test names), clearly specifying the aspect of the function or class being tested.

## Suggested Unit Tests:

Your choice of tests will depend on your game's specifics. Consider these suggestions:

* Collision Detection Test: Confirm accurate detection of collisions between game entities under different conditions.

* Entity Visibility Test: Test that an entity correctly becomes invisible or is removed from the game under specific conditions (e.g., 'death' or destruction).

* Physics Behavior Test: Assess whether a ball or similar object correctly bounces upon hitting other objects, considering angles and physics properties.

* Projectile Test: Verify that a bullet or any other projectile _becomes_ visible and behaves as expected when fired.

## Submission Requirements:

On Blackboard Submit Github **links** to these files
* <subject_under_test>_test.cpp - the file containing your 4 google unit tests (link will look like this https://github.com/KenPowerClassroom/sfml2024-kenpower/blob/master/Tests/test.cpp)

e.g. test file called player_test.cpp, or grid_test.cpp, or my_function_test.cpp
* <subject_under_test>.hpp the file containing the function or class being tested

## Grading

Relevance and complexity of the selected class or function for unit testing.
Correctness and thoroughness of the unit tests.
Clarity in the test naming.


