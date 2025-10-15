# Lab Exercise: "The Groggy Goblin's Inventory"

## Time: 2 Hours

## Learning Objectives:


- Practice Test-Driven Development (TDD) on a game-related feature.

- Identify and refactor code smells.

- Explore different ways to represent and manage game data.

- Experience the benefits of pair programming in a C++ context.

## Scenario:

The Groggy Goblin is a notoriously disorganized merchant in the fantasy realm of Eldoria. He sells various trinkets, potions, and weapons to adventurers. However, his inventory management system (currently non-existent) is a disaster!

Your task is to implement a basic inventory system for the Groggy Goblin. This will be a class or collection of classes. Interaction with inventory will be through methods e.g. `inventory.addItem("Invisibility Potion");`. No cin/cout is needed.

### Core Requirements (Minimum Viable Product):


1. Add Item: A goblin can add an item to their inventory. An item has a name (string) and a weight in grammes.

2. Remove Item: A goblin can remove an item from their inventory by its name.

3. Get Total Weight: Calculate the total weight of all items currently in the inventory.

4. Get Item Count: Get the number of unique items (i.e., multiple "Invisibility Potion" instances still count as one "Invisibility Potion" for this count) and the total number of items (i.e., all instances).

5. Check if Item Exists: Determine if a specific item (by name) is in the inventory.

### Additional Requirements

- Inventory Capacity: An inventory has a maximum weight capacity. Adding an item should fail if it exceeds this capacity.

- Item Stacks: Allow items to be "stacked" when listing (e.g., `you have 3 "Small Potions"` if they have 3 copies of same item). When adding/removing, handle quantities. The weight would then be per-item and multiplied by the quantity.

- List All Items: Provide a way to get a list of all item names currently in the inventory.

- When showing weight, show grammes and ounces e.g. 'Total weight is 667 grammes(23.5oz)'

## Instructions:


1. Pair Up: Work in pairs. One person is the "Driver" (writes code), the other is the "Navigator" (reviews, strategizes, suggests tests). Switch roles frequently (e.g.,  after each test passes).

    - Add your Names as comments to the top of test.cpp
    - whoever is committing, should add their initials to commit message

2. TDD First:_For every feature, write a failing test first, then write the minimum amount of code to make the test pass, then refactor. Think about edge cases for your tests (e.g., removing an item that isn't there, adding an item with zero weight, an empty inventory).


3. Refactor Continuously: As you implement features, pay attention to your code.
	- Are there long methods?

	- Are classes doing too much?

	- Is there duplicated code?

	- Are variable names clear?

	- Can you introduce helper methods or classes to improve design?

	- Look for opportunities to improve readability and maintainability.
        
        - any primitive obsession (do any primitives have behaviour/rules? )


4. Identify Code Smells: Discuss as a pair any code smells you encounter or create. How can you refactor to address them?

5. Use C++ Features: Feel free to use appropriate C++ features (e.g., std::vector, std::map, struct, class, etc.).

