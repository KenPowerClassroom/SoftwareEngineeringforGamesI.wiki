# Overburdened Player Class

The following Player class takes on too many responsibilities. It handles movement, health management, inventory management, and rendering all within a single class.

## Player Class with Too Many Responsibilities

```
#include <iostream>
#include <string>
#include <vector>

class Player {
public:
    // Movement
    void move(int x, int y) {
        positionX += x;
        positionY += y;
        std::cout << "Player moves to (" << positionX << ", " << positionY << ")" << std::endl;
    }

    // Health Management
    void takeDamage(int damage) {
        health -= damage;
        if (health <= 0) {
            std::cout << "Player is dead!" << std::endl;
        } else {
            std::cout << "Player takes " << damage << " damage. Health: " << health << std::endl;
        }
    }

    // Inventory Management
    void addItem(const std::string& item) {
        inventory.push_back(item);
        std::cout << "Added " << item << " to inventory." << std::endl;
    }

    // Rendering
    void render() {
        std::cout << "Rendering player at (" << positionX << ", " << positionY << ")" << std::endl;
    }

private:
    int positionX = 0;
    int positionY = 0;
    int health = 100;
    std::vector<std::string> inventory;
};
```


## What's Wrong?

The Player class violates the Single Responsibility Principle (SRP):

* It manages movement.
* It handles health.
* It tracks the inventory.
* It takes care of rendering.

Changes to one feature (e.g., rendering logic) could unintentionally affect others, making maintenance harder.

## Refactored Design: Delegating Responsibilities with Composition

We split the responsibilities into dedicated classes and use composition to delegate them.

```
#include <iostream>
#include <string>
#include <vector>

// Movement Service
class MovementService {
public:
    void move(int x, int y) {
        positionX += x;
        positionY += y;
        std::cout << "Player moves to (" << positionX << ", " << positionY << ")" << std::endl;
    }

private:
    int positionX = 0;
    int positionY = 0;
};

// Health Service
class HealthService {
public:
    void takeDamage(int damage) {
        health -= damage;
        if (health <= 0) {
            std::cout << "Player is dead!" << std::endl;
        } else {
            std::cout << "Player takes " << damage << " damage. Health: " << health << std::endl;
        }
    }

private:
    int health = 100;
};

// Inventory Service
class InventoryService {
public:
    void addItem(const std::string& item) {
        inventory.push_back(item);
        std::cout << "Added " << item << " to inventory." << std::endl;
    }

private:
    std::vector<std::string> inventory;
};

// Rendering Service
class RenderingService {
public:
    void render(int x, int y) {
        std::cout << "Rendering player at (" << x << ", " << y << ")" << std::endl;
    }
};
```
