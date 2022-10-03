# Refactoring

Refactoring is a systematic process of improving code
without creating new functionality that can transform
a mess into clean code and simple design.

## Dirty Code

Dirty code is result of inexperience
multiplied by tight deadlines,
mismanagement, and nasty
shortcuts taken during the
development process.

### Technical debt
Everyone does their best to write excellent code from scratch. There probably isn’t a programmer out there who intentionally writes unclean code to the detriment of the project. But at what point does clean code become unclean?

The metaphor of “technical debt” in regards to unclean code was originally suggested by Ward Cunningham.

If you get a loan from a bank, this allows you to make purchases faster. You pay extra for expediting the process - you don’t just pay off the principal, but also the additional interest on the loan. Needless to say, you can even rack up so much interest that the amount of interest exceeds your total income, making full repayment impossible.

The same thing can happen with code. You can temporarily speed up without writing tests for new features or cleaning up the code, but this will gradually slow your progress every day until you eventually pay off the debt by writing tests or cleaning the code.

## Clean Code

Clean code is code that is easy to read,
understand and maintain. Clean code makes
software development predictable
and increases the quality
of a resulting product

*  Clean code is obvious for other programmers.
*  Clean code doesn’t contain duplication.
*  Clean code contains a minimal number of classes and other moving parts.
*  Clean code passes all tests.
*  Clean code is easier and cheaper to maintain!

# Types of refactoring

We will look at these 7 refactoring strategies (although there are [many more](https://refactoring.com/catalog/))

1. Replace Magic Literal
1. Rename
1. Extract Method
1. Extract Explaining Variable
1. Replace Primitive with Object
1. Remove Control Flag
1. Separate Query from Modifier


## Replace Magic Literal
Problem: Your code uses a number that has a certain meaning to it.

Solution: Replace this number with a constant that has a human-readable name explaining the meaning of the number.

```
double potentialEnergy(mass, height) {
  return mass * 9.81 * height;
}
```
```
// after refactoring
const double STANDARD_GRAVITY = 9.81;
double potentialEnergy(mass, height) {
  return mass * STANDARD_GRAVITY * height;
}
```

### Benefits

* The symbolic constant can serve as live documentation of the meaning of its value.

* It’s much easier to change the value of a constant than to search for this number throughout the entire codebase, without the risk of accidentally changing the same number used elsewhere for a different purpose.

### Beware

Not all numbers are magical:

```
double area = 2 * pi * radius  // 2 does not have a meaning,  it's just part of the eqn

for(i = 0; i < size; i++){...}  // the purpose of zero is obvious here 
```


## Rename

Problem: The name of a method doesn’t explain what the method does.

Solution: Rename the method.

```
double calculate(a, b) {
  return a + b;
}
```
```
//after refactoring
double add(a, b) {
  return a + b;
}
```
### Benefits

* The code is more readable.

## Extract Method

Problem: You have a long method with code fragments that can be grouped together.

Solution: Move this code to a separate new method (or function) and replace the old code with a call to the method.

The more lines found in a method, the harder it’s to figure out what the method does. This is the main reason for this refactoring.

Besides eliminating rough edges in your code, extracting methods is also a step in many other refactoring approaches.

### Benefits

* More readable code! Be sure to give the new method a name that describes the method’s purpose: createOrder(), renderCustomerInfo(), etc.

* Less code duplication. Often the code that’s found in a method can be reused in other places in your program. So you can replace duplicates with calls to your new method.

* Isolates independent parts of code, meaning that errors are less likely (such as if the wrong variable is modified).

```
void Game::update()
// This function takes the keyboard input and updates the game world
{
	// update any game variables here ...

	// Player functions
	myPlayer.playerBoundary();
	myPlayer.getDirection(); // gets direction of the player

	// Follower enemy functions
	for (int i = 0; i < MAX_FOLLOWERENEMIES; i++)
	{
		followerEnemy[i].followPlayer(myPlayer);
		followerEnemy[i].collision(myPlayer);
		followerEnemy[i].loseLives(bullet);
	}

}
```

```
void updatePlayer(){
	// Player functions
	myPlayer.playerBoundary();
	myPlayer.getDirection(); // gets direction of the player
}

void updateFollower(Follower& follower){
		follower.followPlayer(myPlayer);
		follower.collision(myPlayer);
		follower.loseLives(bullet);
}

void update()
// This function takes the keyboard input and updates the game world
{
        updatePlayer();

	// Follower enemy functions
	for (int i = 0; i < MAX_FOLLOWERENEMIES; i++)
             updateFollower(followerEnemy[i]);

}
```

## Extract Explaining Variable
## Replace Primitive with Object
## Remove Control Flag
## Separate Query from Modifier
