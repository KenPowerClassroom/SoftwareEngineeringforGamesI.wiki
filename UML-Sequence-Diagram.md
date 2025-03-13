# Sequence Diagram

UML (Unified Modeling Language) **sequence diagrams** are a type of interaction diagram that shows how processes operate with one another and in what order. They are a key tool in software development and system modeling, providing a graphical representation of objects interacting over time. 

They are particularly useful in object-oriented software design to show how objects or components exchange messages in a specific sequence of events.

Key Purposes of Sequence Diagrams:

* Illustrate interactions between users, systems, and objects.
* Show the sequence of method calls and responses over time.
* Clarify system behavior for developers and stakeholders.
* Facilitate communication between designers, developers, and analysts.
* Help in debugging and optimizing workflows by identifying unnecessary steps.
* Support Test-Driven Development (TDD) by defining expected interactions before implementation.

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
![image](https://github.com/KenPowerClassroom/SoftwareEngineeringforGamesI/assets/105429/130b7f99-8930-4b62-90c3-c34b2bc629a8)

