# Refactoring

Refactoring is a disciplined technique for restructuring an existing body of code, altering its internal structure without changing its external behaviour.

Refactoring done well can transform
an unintelligible mess into clean code and simple design.

## Clean Code

**Definition:** Clean code is code whose intent is obvious to a reader other than its author. Its names say what things are and do, each function does one thing, there is no duplication, and it is backed by tests. As a result, it can be changed safely and cheaply.

> "Clean code is simple and direct. Clean code reads like well-written prose."
> — Grady Booch, quoted in Robert C. Martin, *Clean Code* (2008)

Clean code is code that is easy to read,
understand and maintain. Clean code makes
software development predictable
and increases the quality
of a resulting product

*  Clean code is obvious for other programmers.
*  Clean code doesn’t contain duplication.
*  Clean code contains a minimal number of classes and other moving parts. Minimal means no *unnecessary* classes, not as few as possible. A new class that gives a concept its own home and removes duplication (see Replace Primitive with Object) makes the code simpler overall.
*  Clean code passes all tests.
*  Clean code is easier and cheaper to maintain!

## Dirty Code

Dirty code is the result of inexperience
multiplied by tight deadlines,
mismanagement, and nasty
shortcuts taken during the
development process.

### Technical debt
Everyone does their best to write excellent code from scratch. There probably isn’t a programmer out there who intentionally writes unclean code to the detriment of the project. But at what point does clean code become unclean?

The metaphor of “technical debt” with regard to unclean code was originally suggested by Ward Cunningham.

If you get a loan from a bank, this allows you to make purchases faster. You pay extra for expediting the process - you don’t just pay off the principal, but also the additional interest on the loan. Needless to say, you can even rack up so much interest that the amount of interest exceeds your total income, making full repayment impossible.

The same thing can happen with code. You can temporarily speed up without writing tests for new features or cleaning up the code, but this will gradually slow your progress every day until you eventually pay off the debt by writing tests or cleaning the code.

### Going bankrupt

If the debt is never paid off, the interest keeps growing. Eventually every new feature takes longer than the last, every fix breaks something else, and nobody dares touch the code. The project has gone technically bankrupt: the codebase can no longer be repaired, and the only way out is to throw it away and rewrite it from scratch. A rewrite is expensive and risky, and it is exactly what regular refactoring is meant to avoid. Paying off small amounts of debt often keeps you solvent.

### Real-world examples
 
**Rewrites from scratch (and why they are risky)**

* **Netscape (1998–2000).** Netscape threw away the Navigator 4 code and started again. It took nearly three years to ship Netscape 6, and Internet Explorer took the market in the meantime. Joel Spolsky's essay *"Things You Should Never Do, Part I"* (2000) uses this as the classic warning.
* **Windows Longhorn (2004).** The code had become so tangled that Microsoft scrapped years of work and restarted from the Windows Server 2003 code. The result shipped late as Windows Vista.
* **Digg v4 (2010).** A big-bang rewrite launched buggy and with features missing. Users moved to Reddit and never came back.

**Bankruptcy: what happens when the debt is never paid**

* **Knight Capital (2012).** A deployment accidentally reactivated old, unused code. In about 45 minutes it made roughly $440m of bad trades, and the firm had to be rescued and taken over.
* **Southwest Airlines (2022).** An outdated crew-scheduling system couldn't cope with winter storm disruption, and the airline cancelled more than 16,000 flights.

**Paying the debt off gradually**
* **Firefox Quantum (2017).** Mozilla replaced parts of the browser engine with new Rust components one at a time instead of starting over. Compare this with Netscape, from the same browser family.


# Types of refactoring

We will look at these 7 refactoring strategies (although there are [[many more](https://refactoring.com/catalog/)](https://refactoring.com/catalog/))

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
double circumference = 2 * pi * radius  // 2 does not have a meaning,  it's just part of the eqn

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

The more lines found in a method, the harder it is to figure out what the method does. This is the main reason for this refactoring.

Besides eliminating rough edges in your code, extracting methods is also a step in many other refactoring approaches.

### Benefits

* More readable code! Be sure to give the new method a name that describes the method’s purpose: createOrder(), renderCustomerInfo(), etc.

* Less code duplication. Often the code that’s found in a method can be reused in other places in your program. So you can replace duplicates with calls to your new method.

* Isolates independent parts of code, meaning that errors are less likely (such as if the wrong variable is modified).

```
void Game::update()
// This function takes the keyboard input and updates the game world // what is wrong with this comment???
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
void Game::updatePlayer(){
	// Player functions
	myPlayer.playerBoundary();
	myPlayer.getDirection(); // gets direction of the player
}

void Game::updateFollower(Follower& follower){
		follower.followPlayer(myPlayer);
		follower.collision(myPlayer);
		follower.loseLives(bullet);
}

void update()
{
        updatePlayer();

	// Follower enemy functions
	for (int i = 0; i < MAX_FOLLOWERENEMIES; i++)
             updateFollower(followerEnemy[i]);

}
```

## Extract Explaining Variable

Problem: You have an expression that’s hard to understand.

Solution: Place the result of the expression or its parts in separate variables that are self-explanatory.

The main reason for extracting variables is to make a complex expression more understandable, by dividing it into its intermediate parts. These could be:

* Condition of the if() operator

* A long arithmetic expression without intermediate results

* Long multipart lines

```
		if (bullet.getBody().getGlobalBounds().intersects(followerEnemy[i].getBody().getGlobalBounds()))
		{
			score += 10; // 10 points every time the follower enemy is hit
			bullet.firedFalse();
			bullet.setPosition(-1, -1); // places bullet out of the screen
		}
```

After Refactoring:

```
                auto bulletBounds = bullet.getBody().getGlobalBounds();
                auto followerBounds = followerEnemy[i].getBody().getGlobalBounds();
		
                if (bulletBounds.intersects(followerBounds))
		{
			score += 10; // 10 points every time the follower enemy is hit [magic number ???]
			bullet.firedFalse(); //is this a good name???
			bullet.setPosition(-1,-1); // places bullet out of the screen
		}
```
## Replace Primitive with Object

Problem: A class (or group of classes) contains a data field represented by a primitive (int, string, double etc). The field has its own behavior and associated data.

Solution: Create a new class, place the old field and its behavior in the class, and store the object of the class in the original class.

With replacement of a data value with an object, we have a primitive field (number, string, etc.) that’s no longer so simple due to growth of the program and now has associated data and behaviors. On the one hand, there’s nothing scary about these fields in and of themselves. However, this fields-and-behaviors family can be present in several classes simultaneously, creating duplicate code.

Therefore, for all this we create a new class and move both the field and the related data and behaviors to it.

```
class LoginAccount{
    ...
    string username;
    string password;
    
    bool isPasswordValid() {...};
    string printHiddenPassword(){ // good name??
       string hiddenPassword="";
       for(int i =0; i< password.size();i++)
           hiddenPassword+="*";
       return hiddenPassword;
    }

};
```

After moving password behavior to its own class:

```
class LoginAccount{
    ...
    string username;
    Password password;
};
 
class Password{
    string password;
    //...   
    bool isPasswordValid() {...};
    string printHiddenPassword(){
       string hiddenPassword="";
       for(int i =0; i< password.size();i++)
           hiddenPassword+="*";
       return hiddenPassword;
    }

};

```

Arrays (and other primitive data structures) are also candidates for this refactoring. A `Team` might be represented as a primitive array of `Players`. But a `Team` would also have its own data and behaviors (Team's color, addPlayer, ...). 


## Remove Control Flag

Problem: You have a boolean variable that acts as a control flag.

Solution: Instead of the variable, use break, continue and return.

```
bool isEnemyInChamber(){
    bool found = false;
    for(int i = 0; i < numEnemies; i++)
        if(! found) // only want to play music once
            if(chamber.intersects(enemy[i])){
                playScaryMusic();
                health--;
                found = true; 
            }
     return found;
}
```

```
bool isEnemyInChamber(){
    for(int i = 0; i < numEnemies; i++)
            if(chamber.intersects(enemy[i])){
                playScaryMusic();
                health--;
                return true; // quit for loop
            }
    return false;
}
```

## Separate Query from Modifier
Problem: Do you have a method that returns a value but also changes something?

Solution: Split the method into two separate methods. As you would expect, one of them should return the value and the other performs the change.

This refactoring technique implements Command and Query Responsibility Segregation. This principle tells us to separate code responsible for getting data from code that changes something.

Code for getting data is named a query. Code for changing things in the visible state of an object is named a modifier. When a query and modifier are combined, you don’t have a way to get data without making changes to its condition. In other words, you ask a question and can change the answer even as it’s being received. This problem becomes even more severe when the person calling the query may not know about the method’s “side effects”, which often leads to runtime errors.

```
bool enemyInChamber(){
    for(int i = 0; i < numEnemies; i++)
            if(chamber.intersects(enemy[i])){
               playScaryMusic();
               health--;
               return true; // quit for loop
            }
    return false;
}

if(enemyInChamber() == true)
    UserAlert("Chamber breached");

```

The method `enemyInChamber()` is both a query and a modifier, need to separate into two methods:
 
```
const bool isEnemyInChamber(){ //Query Method, const helps enforce
    for(int i = 0; i < numEnemies; i++)
            if(chamber.intersects(enemy[i])){
               return true; // quit for loop
            }
    return false;
}

void enemyMovesIntoChamber(){ //Modifier Method
    playScaryMusic();
    health--;
}

...
if(isEnemyInChamber()){
    enemyMovesIntoChamber();
    UserAlert("Chamber breached");
}


```