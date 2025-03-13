# Sequence Diagram

UML (Unified Modeling Language) **sequence diagrams** are a type of interaction diagram that shows how processes operate with one another and in what order. They are a key tool in software development and system modeling, providing a graphical representation of objects interacting over time. 

They are particularly useful in object-oriented software design to show how objects or components exchange messages in a specific sequence of events.

## Key Purposes of Sequence Diagrams:

* Illustrate interactions between users, systems, and objects.
* Show the sequence of method calls and responses over time.
* Clarify system behavior for developers and stakeholders.
* Facilitate communication between designers, developers, and analysts.
* Help in debugging and optimizing workflows by identifying unnecessary steps.
* Support Test-Driven Development (TDD) by defining expected interactions before implementation.


<html>
<body>
<!--StartFragment--><html><head></head><body><h3><strong>Difference Between Sequence Diagram and Class Diagram</strong></h3>
<p>Sequence diagrams and class diagrams are both part of <strong>UML (Unified Modeling Language)</strong>, but they serve different purposes in software design.</p>

Feature | Sequence Diagram | Class Diagram
-- | -- | --
Purpose | Models interactions between objects over time. | Models the static structure of a system.
Focus | Behavioral – Shows the flow of messages and interactions. | Structural – Shows relationships between classes.
Represents | Objects, lifelines, messages, activations, loops, and conditions. | Classes, attributes, methods, and relationships (associations, inheritance, composition, etc.).
Time Dimension | Yes – Interaction is time-sequenced (top to bottom). | No – Shows relationships without a time aspect.
Used In | Use case realization, dynamic behavior modeling, system workflows. | System architecture, domain modeling, database schema design.
Example Usage | Login flow (User → System → Database). | User class with attributes like username and password, and a method authenticate().
Diagram Example | Shows how objects send messages to each other when a login request is made. | Shows User, Database, and Session classes with their properties and methods.


<h3><strong>When to Use Which?</strong></h3>
<ul>
<li><strong>Use a Sequence Diagram</strong> when you need to <strong>understand and document object interactions</strong> over time (e.g., how a login process works).</li>
<li><strong>Use a Class Diagram</strong> when you need to <strong>design the structure of a system</strong>, showing how different components are related (e.g., defining the <code inline="">User</code>, <code inline="">Database</code>, and <code inline="">Session</code> classes).</li>
</ul>

</body>
</html>

## Basics of UML Sequence Diagrams
* Participants: These are the entities (often objects or components) that interact in the sequence. They are represented by boxes at the top and bottom of the diagram (John and Alice are participants).
* Lifelines: Represented by lines between each participant's boxes. They denote the presence of the participant over time.
* Messages: Arrows between lifelines show the communication between participants. The direction of the arrow indicates the direction of the message flow, from sender to receiver (typically these are method or function calls).
* Activation Bars: Rectangular boxes on a lifeline represent the time period an object is performing an action.
* Return Messages: Dashed arrows that typically follow a solid message arrow, indicating the response from the receiver back to the sender.

```mermaid
sequenceDiagram

    Alice->>+John: Hello John, how are you?
    John-->>-Alice: Great!
```

### A **sequence diagram** for a simple **game scenario** where a player attacks an enemy.  

### **Scenario:**  
- The **Player** initiates an attack.  
- The **Game Engine** processes the attack.  
- The **Enemy** receives damage.  
- If the **Enemy's health** reaches 0, it is defeated.  

```mermaid
sequenceDiagram
    participant Player
    participant GameEngine
    participant Enemy

    Player ->> GameEngine: Attack(Enemy)
    GameEngine ->> Enemy: TakeDamage(damage)
    Enemy ->> GameEngine: UpdateHealth()
    
    alt Enemy health > 0
        GameEngine ->> Player: Enemy is still alive
    else Enemy health <= 0
        GameEngine ->> Player: Enemy defeated!
        GameEngine ->> Enemy: Remove from game
    end
```

### **Explanation:**
- The **Player** sends an `Attack(Enemy)` command to the **Game Engine**.  
- The **Game Engine** tells the **Enemy** to take damage.  
- The **Enemy** updates its health and notifies the engine.  
- If the **Enemy's health** is still above 0, it survives.  
- If its health reaches 0 or below, the **Game Engine** removes it from the game.  

Would you like an **extended version** with more interactions like power-ups or special abilities? 🚀

## How to Read a Sequence Diagram

* Start from the Top: The top of the diagram shows the participants involved in the process.
* Follow the Messages: Read from left to right and top to bottom. The vertical positioning of messages indicates the sequence; messages at the top occur before those at the bottom.
* Understand the Interactions: Each arrow represents a message or a call from one participant to another. The type of arrow and its direction indicate the nature of the interaction.
* Look for Loops and Conditions: Some diagrams might have control structures like loops (for repetitive actions) and conditions (if-then-else scenarios), usually annotated next to the relevant message or group of messages.

```mermaid
sequenceDiagram
    participant m as main()
    actor u as user
    participant p as Player
    participant k as Keyboard
    participant c as Coin
    participant w as Window
    
    loop game loop
    
        u->>k: press up key
            m->>+m: processInput()
            activate m
            m->>+k: is arrow key pressed
            k-->>-m: yes
            alt player moves
                m->>p: move(0, +1)
            end
            deactivate m
        activate m
        m->>+m: checkCollisions()
        alt player collides with coin
        m->>p: addScore()
        m--xc: delete()
        end
        deactivate m

        m->>w: draw player
        m->>w: draw coins

    end
    
```

## Creation and destruction

Dynamic creation and destruction can also be shown (script broken until github migrates to 10.5.*):

```mermaid
sequenceDiagram
    participant A
    create participant B
    A->>B: new
    A->>B: doSomething()
    destroy B
    A-xB: delete

```

### **In-Class Exercise: Sequence Diagram for NPC Dialogue Interaction**  

#### **Scenario: Player Talks to a Non-Playable Character (NPC)**  
In an RPG-style game, the **Player** can interact with an **NPC** to receive information or start a quest. The interaction follows these steps:  
1. The **Player** presses a key/button to talk to the **NPC**.  
2. The **Game Engine** detects the interaction and fetches the NPC’s dialogue.  
3. The **Dialogue Manager** determines the correct dialogue based on the game state.  
4. The **UI Manager** displays the dialogue on the screen.  
5. The **Player** can respond (e.g., choose a reply or exit the conversation).  
6. The **Game Engine** updates the game state if necessary (e.g., starting a quest).  

---

### **Task for Students**  

**Instructions:**  
1. **Draw a sequence diagram** to represent this interaction.  
2. Include the following participants:  
   - **Player**  
   - **Game Engine**  
   - **NPC**  
   - **Dialogue Manager**  
   - **UI Manager**  
3. Model the **sequence of messages** exchanged.  
4. Use **alt** fragments for cases where:  
   - The NPC has multiple dialogue options.  
   - The player can start a quest or exit the conversation.  

---

### **Bonus Challenge (For Stronger Students)**  
Modify the diagram to include **different types of NPC interactions**, such as:  
- **Shopkeeper NPC** (allows the player to buy/sell items)  
- **Quest Giver NPC** (starts a quest if conditions are met)  

---

### **Expected Outcome**  
Students should create a sequence diagram that clearly shows:  
✅ The **Player’s** interaction with the **NPC**  
✅ The **Game Engine’s** role in processing the dialogue  
✅ The **Dialogue Manager** selecting the correct text  
✅ The **UI Manager** displaying the conversation  

```mermaid
sequenceDiagram
    participant Player
    participant GameEngine
    participant NPC
    participant DialogueManager
    participant UIManager

    Player ->> GameEngine: Press "Talk" button
    GameEngine ->> NPC: Request dialogue
    NPC ->> DialogueManager: Fetch dialogue based on game state
    DialogueManager ->> GameEngine: Return dialogue text
    GameEngine ->> UIManager: Display dialogue
    UIManager ->> Player: Show dialogue options
    
    alt Player chooses a response
        Player ->> GameEngine: Select dialogue option
        GameEngine ->> DialogueManager: Process response
        DialogueManager ->> GameEngine: Update game state (if needed)
        GameEngine ->> UIManager: Display next dialogue
    else Player exits conversation
        Player ->> UIManager: Close dialogue window
    end

```

