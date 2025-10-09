## Duplicate Code

This occurs when similar code exists in more than one location. It's problematic because any changes to the logic will need to be made in multiple places, increasing the risk of errors if one of the instances is missed. Refactoring strategies often involve creating a single method or class that can be used in place of the duplicated code.


```
// Code smell: Duplicate code in multiple functions
void processPlayerInput(Player& player) {
    // ... some code to process input
    if (player.health < 0) {
        player.health = 0; // Player is dead, don't allow negative health
        // ... more duplicated logic
    }
    // ... some more code
}

void updateEnemy(Enemy& enemy) {
    // ... some code to update enemy
    if (enemy.health < 0) {
        enemy.health = 0; // Enemy is dead, don't allow negative health
        // ... more duplicated logic
    }
    // ... some more code
}
```

deduplicate version [here](https://gist.github.com/kenpower/4e7e47cf56451a8beac661e9454d9ba1)

## Long Method
A method that is too long is hard to understand and maintain. It often contains many lines of code with different levels of abstraction and sometimes with embedded comments to explain the logic. Breaking the method into smaller methods, each doing a single part of the task, can make the code cleaner and more reusable.

```
// Code smell: Long method that does too many things
void updateGameWorld(World& gameWorld) {
    // Process player input
    // Update all game entities
    // Perform collision detection
    // Update game state
    // Render game world
    // ... and much more
    // This method should be refactored into smaller, focused methods.
}
```

## Large Class
A class with too many fields and methods is difficult to comprehend and may be taking on too many responsibilities. This goes against the Single Responsibility Principle, which states that a class should only have one reason to change. Such classes should be broken down into smaller, more focused classes.

```
// Code smell: Large class
class GameEngine {
public:
    void initialize();
    void shutdown();
    void processInput();
    void updatePhysics();
    void updateGraphics();
    void playSound();
    void networkUpdate();
    // ... many more methods

    // A lot of member variables for graphics, physics, sound, etc.
};

// Refactoring might involve breaking this into smaller classes like GraphicsEngine, PhysicsEngine, etc.
```

## Long Parameter List

When methods have too many parameters, it can be hard to understand what each parameter is for, and the method calls become error-prone. Introducing parameter objects or using method chaining can help reduce the parameter count.

```
// Code smell: Long parameter list
void createCharacter(std::string name, std::string type, int health, int mana, int strength, int agility, int intelligence, int charisma) {
    // Creates a new character with a lot of parameters, which is hard to manage and prone to errors.
    // Refactoring might include using a CharacterCreationOptions struct or class.
}
```

[refactored version](https://gist.github.com/kenpower/aa4aa3d2f0bdc0fcf36cbff5f9af48ac)

## Feature Envy
This smell arises when a method accesses the data of another object more than its own data. It might be a sign that the method belongs in a different class. Moving the method to the class where it fits best can often resolve this issue.

### Signs of Feature Envy

* Calls to another object’s getters/setters.
* A single class constantly another class’s data.
* The method probably belongs inside that other class.

```
// Code smell: Feature envy
// Player.h
class Player {
public:
    int getX() const { return x; }
    int getY() const { return y; }
    // ... other members and methods
    void setPos(int _x, int _y){x=_x; y=_y}
private:
    int x, y;
};

// EnemyAI.h
class EnemyAI {
public:
    void attractPlayer(Player& player) {
        int playerX = player.getX(); // Envy of Player's position data
        int playerY = player.getY();
        // Logic to move towards the player
        player.setPos(
            (positionX - playerX) * 0.1,
            (positionY - playerY) * 0.1,
        );
            
    }
    // ... other members and methods
private:
    int positionX, positionY;
};

```

[refactor feature envy](https://gist.github.com/kenpower/d57a711f7a0a4b39e57b1a4724723c1a)

## Inappropriate Intimacy

When classes are too closely tied to the internal workings of other classes, it creates a high degree of coupling, which makes the system harder to maintain and evolve. Reducing the coupling through proper encapsulation and delegation can alleviate this smell.

```
// Code smell: Inappropriate intimacy
class Player {
    friend class CheatSystem; // Grants inappropriate access to private details
public:
    void update();
    // ... other members and methods
private:
    int health;
    // ... other private members
};

class CheatSystem {
public:
    void godMode(Player& player) {
        player.health = INT_MAX; // Directly modifies Player's private health
    }
};
```

[refactored version](https://gist.github.com/kenpower/77e254dc4e7e517429485d8c50e6ba48)

### Difference between Feature Envy and Inappropriate Intimacy

- Feature Envy = a method is in the wrong home.
- Inappropriate Intimacy = two homes have no fences at all.


## Primitive Obsession

Using primitives instead of small objects for simple tasks can lead to code that is less clear and more difficult to maintain. For example, using a string to represent a phone number instead of a PhoneNumber class. Introducing value objects can often make the code more robust and readable.

```
// Code smell: Primitive obsession
int health;


void takePotion(int potionStrength) {
    health += potionStrength;
    if (health > 100) // check if health is valid value
    {
        health = 100;
    }
}

void fall(){
    health -= 5; // is there a bug (or two) here
}


void takeDamage(int damage) {
    health -= damage;
    if (health < 0) // check if health is valid value
    {
        health = 0;
    }

    if(health <25) //too much damage makes her slower
        player.speed = SLOW; //where is the bug here?
}

```
[Encapsulate primitive](https://gist.github.com/kenpower/c62d54bce83f611b31d88b20d2818575)

## Data Clumps

Similar to Duplicate Code, Data Clumps occur when the same few data items are frequently used together but not structured into their own class. Grouping these items into a class or structure can make the code cleaner and more organized.

```
// Code smell: Data clumps
class GameObject {
public:
    GameObject(int posX, int posY, int width, int height, int velocityX, int velocityY)
        : posX(posX), posY(posY), width(width), height(height), velocityX(velocityX), velocityY(velocityY) {}

    // ... other members and methods

private:
    int posX, posY; // Position could be a Point or Vector class
    int width, height; // Size could be its own class
    int velocityX, velocityY; // Velocity could be a Vector class
};



// Refactoring would involve creating classes like Position, Size, and Velocity.
```

## Shotgun Surgery

This smell is evident when a single change affects many classes in small ways. It can make it difficult to predict the impact of changes and increases the risk of bugs. Consolidating the changes into fewer classes, or reorganizing the responsibilities of classes, can help mitigate this problem.

![image](https://github.com/KenPowerClassroom/SoftwareEngineeringforGamesI/assets/105429/281723e5-92f0-46c2-ac97-f07cf22b3574)


These code smells often indicate areas of the code that could benefit from refactoring. The goal of addressing these smells is to improve the codebase so that it's easier to understand, maintain, and extend.

```
// Player.h
class Player {
public:
    // ...
    void savePlayerData(std::ofstream& out) {
        out << playerName << std::endl;
        out << playerLevel << std::endl;
        // Save other player-specific details
    }

private:
    std::string playerName;
    int playerLevel;
    // Other player-specific details
};

// Enemy.h
class Enemy {
public:
    // ...
    void saveEnemyData(std::ofstream& out) {
        out << enemyType << std::endl;
        out << healthPoints << std::endl;
        // Save other enemy-specific details
    }

private:
    std::string enemyType;
    int healthPoints;
    // Other enemy-specific details
};

// Item.h
class Item {
public:
    // ...
    void saveItemData(std::ofstream& out) {
        out << itemName << std::endl;
        out << quantity << std::endl;
        // Save other item-specific details
    }

private:
    std::string itemName;
    int quantity;
    // Other item-specific details
};

// Now, if we decide to add a timestamp for the save data, we have to modify the save method for every class.

```

Refactor [here](https://gist.github.com/kenpower/e3853c0b8d4b2d2b7b04d45bcd709bc8)