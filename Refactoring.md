# Refactoring
 
Refactoring is a disciplined technique for restructuring an existing body of code, altering its internal structure without changing its external behaviour.
 
Refactoring done well can transform an unintelligible mess into clean code and simple design.
 
## Clean Code
 
**Definition:** Clean code is code whose intent is obvious to a reader other than its author. Its names say what things are and do, each function does one thing, there is no duplication, and it is backed by tests. As a result, it can be changed safely and cheaply.
 
> "Clean code is simple and direct. Clean code reads like well-written prose."
> — Grady Booch, quoted in Robert C. Martin, *Clean Code* (2008)
 
*  Clean code contains a minimal number of classes and other moving parts. Minimal means no *unnecessary* classes, not as few as possible. A new class that gives a concept its own home and removes duplication (see Replace Primitive with Object) makes the code simpler overall.
*  Clean code is easier and cheaper to maintain!
## Dirty Code
 
Dirty code is the result of inexperience multiplied by tight deadlines, mismanagement, and nasty shortcuts taken during the development process.
 
### Technical debt
Everyone does their best to write excellent code from scratch. There probably isn’t a programmer out there who intentionally writes unclean code to the detriment of the project. But at what point does clean code become unclean? Usually gradually: deadlines force shortcuts, requirements change so the original design no longer fits, tests are skipped, the people who understood the design leave, and newcomers make changes without fully understanding it.
 
The metaphor of “technical debt” with regard to unclean code was originally suggested by Ward Cunningham.
 
If you get a loan from a bank, this allows you to make purchases faster. You pay extra for expediting the process - you don’t just pay off the principal, but also the additional interest on the loan. Needless to say, you can even rack up so much interest that the amount of interest exceeds your total income, making full repayment impossible.
 
The same thing can happen with code. You can temporarily speed up without writing tests for new features or cleaning up the code, but this will gradually slow your progress every day until you eventually pay off the debt by writing tests or cleaning the code.
 
#### Not all debt is bad: the technical debt quadrant
Cunningham's original point was that debt can be a sensible business decision, as long as it is taken on knowingly and paid back quickly. Martin Fowler classifies technical debt along two axes: was it **reckless** or **prudent**, and was it **deliberate** or **inadvertent**?
 
|                 | **Reckless**                          | **Prudent**                                         |
|-----------------|---------------------------------------|-----------------------------------------------------|
| **Deliberate**  | "We don't have time for design."      | "We must ship now and deal with the consequences." |
| **Inadvertent** | "What's layering?"                    | "Now we know how we should have done it."           |
 
Only the prudent, deliberate kind is a good trade, and only if you pay it back. Prudent, inadvertent debt is unavoidable: you only learn the best design by building the system, so refactoring is how you pay it back.
 
#### Going bankrupt
If the debt is never paid off, the interest keeps growing. Eventually every new feature takes longer than the last, every fix breaks something else, and nobody dares touch the code. The project has gone **technically bankrupt**: the codebase seems beyond repair, and throwing it away to rewrite it from scratch becomes the tempting way out. But a rewrite is expensive and risky, as the examples below show, and it is exactly what regular refactoring is meant to avoid. Paying off small amounts of debt often keeps you solvent.
 
#### Real-world examples
 
**Rewrites from scratch (and why they are risky)**
* **Netscape (1998–2000).** Netscape threw away the Navigator 4 code and started again. It took nearly three years to ship Netscape 6, and Internet Explorer took the market in the meantime. Joel Spolsky's essay *"Things You Should Never Do, Part I"* (2000) uses this as the classic warning.
* **Windows Longhorn (2004).** The code had become so tangled that Microsoft scrapped years of work and restarted from the Windows Server 2003 code. The result shipped late as Windows Vista.
* **Digg v4 (2010).** A big-bang rewrite launched buggy and with features missing. Users moved to Reddit and never came back.
**Bankruptcy: what happens when the debt is never paid**
* **Knight Capital (2012).** A deployment accidentally reactivated old, unused code. In about 45 minutes it made roughly $440m of bad trades, and the firm had to be rescued and taken over.
* **Southwest Airlines (2022).** An outdated crew-scheduling system couldn't cope with winter storm disruption, and the airline cancelled more than 16,000 flights.
**Paying the debt off gradually**
* **Firefox Quantum (2017).** Mozilla replaced parts of the browser engine with new Rust components one at a time instead of starting over. Compare this with Netscape, from the same browser family.
# Refactoring in practice
 
## How to refactor safely
Refactoring must not change behaviour, so you need a way to check that it hasn't.
 
1. **Get tests in place first.** If the code has no tests, write some that pin down its current behaviour before you change anything.
2. **Take small steps.** Make one refactoring at a time: one rename, one extracted method.
3. **Run the tests after every step.** If a test fails, you know exactly which small change broke it. Undo it and try again.
4. **Commit often.** Each green step is a safe point you can return to.
5. **Don't mix refactoring with new features.** Either change the structure or change the behaviour, never both in the same step.
## When to refactor
* **The rule of three.** The first time, just do it. The second time you write something similar, wince but duplicate it. The third time, refactor.
* **Before adding a feature.** Make the change easy, then make the easy change.
* **When fixing a bug.** Code that is hard to understand is where bugs hide. Clean it up and the bug is often obvious.
* **During code review.** A reviewer reading the code for the first time is the best judge of whether it is clear.
## When not to refactor
* **When there are no tests**, and you can't add them. You have no way of knowing whether you've broken something.
* **When the code is about to be thrown away** or replaced.
* **When a deadline is today.** Make a note of the debt and come back to it.
## Let the IDE do it
Modern IDEs automate the most common refactorings, and they update every reference for you, which is much safer than find-and-replace. In Visual Studio, right-click the code and choose **Quick Actions and Refactorings** (Ctrl + .) to Rename or Extract Function. Once these are one click, refactoring stops feeling like extra work.
 
# Types of refactoring
 
We will look at these 7 refactoring strategies (although there are [many more](https://refactoring.com/catalog/))
 
1. Replace Magic Literal
1. Rename
1. Extract Method
1. Extract Explaining Variable
1. Replace Primitive with Object
1. Remove Control Flag
1. Separate Query from Modifier
## Code smells: when to reach for each refactoring
A **code smell** is a surface sign that something may be wrong with the design. Each smell points to a refactoring that fixes it.
 
| Smell | What it looks like | Refactoring |
|-------|--------------------|-------------|
| Magic number | A literal value whose meaning isn't obvious (`9.81`, `10`) | Replace Magic Literal |
| Mysterious name | A name that doesn't say what something is or does (`calculate`, `firedFalse`) | Rename |
| Long method | A method you have to scroll through, often with comments marking its sections | Extract Method |
| Comment explaining what code does | `// gets direction of the player` | Rename or Extract Method |
| Complex expression | A long condition or chain of calls that's hard to read | Extract Explaining Variable |
| Primitive obsession | A `string`, `int` or array that has its own behaviour, often duplicated across classes | Replace Primitive with Object |
| Control flag | A `bool` whose only job is to steer a loop | Remove Control Flag |
| Query with side effects | A `get` or `is` method that also changes state | Separate Query from Modifier |
 
 
## Replace Magic Literal
Problem: Your code uses a number that has a certain meaning to it.
 
Solution: Replace this number with a constant that has a human-readable name explaining the meaning of the number.
 
```
double potentialEnergy(double mass, double height) {
  return mass * 9.81 * height;
}
```
```
// after refactoring
const double STANDARD_GRAVITY = 9.81;
double potentialEnergy(double mass, double height) {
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
double calculate(double a, double b) {
  return a + b;
}
```
```
//after refactoring
double add(double a, double b) {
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
	// Player functions   // is this comment still needed???
	myPlayer.playerBoundary();
	myPlayer.getDirection(); // gets direction of the player
}
 
void Game::updateFollower(Follower& follower){
		follower.followPlayer(myPlayer);
		follower.collision(myPlayer);
		follower.loseLives(bullet);
}
 
void Game::update()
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
 
**SFML 3 note:** this code uses SFML 2. In SFML 3, `intersects()` was replaced by `findIntersection()`, which returns a `std::optional` holding the overlap (empty if there is none). The condition becomes `if (bulletBounds.findIntersection(followerBounds))`.
 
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
 
public:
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
class Password{
    string password;
    //...
 
public:
    bool isPasswordValid() {...};
    string printHiddenPassword(){
       string hiddenPassword="";
       for(int i =0; i< password.size();i++)
           hiddenPassword+="*";
       return hiddenPassword;
    }
 
};
 
class LoginAccount{
    ...
    string username;
    Password password;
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
 
This refactoring technique implements **Command–Query Separation (CQS)**, a principle introduced by Bertrand Meyer. This principle tells us to separate code responsible for getting data from code that changes something. (You may also meet CQRS, Command Query Responsibility Segregation. That is an architectural pattern built on the same idea, applied to whole systems rather than single methods.)
 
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
bool isEnemyInChamber() const { //Query Method, const means the compiler stops it changing the object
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
 
# Summary
 
* Refactoring changes the structure of code without changing its behaviour.
* Dirty code builds up technical debt. Pay it back regularly in small amounts, or risk bankruptcy and a costly rewrite.
* Refactor safely: tests first, small steps, run the tests after each step, commit often.
* Learn to recognise code smells. Each one points to a refactoring that fixes it.
* Let your IDE do the mechanical work.
# Exercise
 
The method below is called once per frame and checks whether the player has picked up a coin. Identify every code smell, name the refactoring that fixes each one, and then write the refactored version. Your version must behave exactly the same way.
 
```
int Game::check(){
    bool done = false;
    int r = 0;
    for (int i = 0; i < 5; i++) {
        if (!done) {
            if (coin[i].getBody().getGlobalBounds().intersects(myPlayer.getBody().getGlobalBounds())) {
                score += 50;
                coin[i].setPosition(-1, -1); // hide coin
                r = i;
                done = true;
            }
        }
    }
    return r;
}
```
 
*Hint: there are at least six smells. Bonus question: what does this method return if no coin was collected, and why is that a problem?*
 
# References
 
* Fowler, M. (2018) *Refactoring: Improving the Design of Existing Code*, 2nd edn. Addison-Wesley. Catalogue online at <https://refactoring.com/catalog/>
* Martin, R. C. (2008) *Clean Code: A Handbook of Agile Software Craftsmanship*. Prentice Hall.
* Refactoring.Guru, *Refactoring*. <https://refactoring.guru/refactoring> (source of the Dirty Code, Technical debt and Clean Code material, and of the Problem/Solution descriptions)
* Cunningham, W. (1992) "The WyCash Portfolio Management System", OOPSLA '92 Experience Report.
* Fowler, M. (2009) "Technical Debt Quadrant". <https://martinfowler.com/bliki/TechnicalDebtQuadrant.html>
* Spolsky, J. (2000) "Things You Should Never Do, Part I". <https://www.joelonsoftware.com/2000/04/06/things-you-should-never-do-part-i/>