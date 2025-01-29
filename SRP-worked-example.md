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

## Player Class Using Composition

```
class Player {
public:
    // Delegate movement
    void move(int x, int y) {
        movementService.move(x, y);
        lastX = x; // Track position for rendering
        lastY = y;
    }

    // Delegate health management
    void takeDamage(int damage) {
        healthService.takeDamage(damage);
    }

    // Delegate inventory management
    void addItem(const std::string& item) {
        inventoryService.addItem(item);
    }

    // Delegate rendering
    void render() {
        renderingService.render(lastX, lastY);
    }

private:
    MovementService movementService;
    HealthService healthService;
    InventoryService inventoryService;
    RenderingService renderingService;

    int lastX = 0; // For rendering purposes
    int lastY = 0;
};
```

## How to Use the Refactored Player Class

```
int main() {
    Player player;

    // Movement
    player.move(5, 10);

    // Health
    player.takeDamage(20);

    // Inventory
    player.addItem("Sword");

    // Rendering
    player.render();

    return 0;
}
```

## Advantages of Composition-Based Design

1. Separation of Concerns: Each responsibility is encapsulated in its own class.
1. Reusability: Movement, health, inventory, and rendering logic can be reused by other entities (e.g., enemies, NPCs).
1. Flexibility: Changes to one service (e.g., inventory logic) won’t affect others, reducing bugs.
1. Testability: Each service can be tested independently, making debugging easier.
