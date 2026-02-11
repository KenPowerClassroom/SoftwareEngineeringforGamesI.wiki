# UML Class Diagram Cheatsheet

A comprehensive reference for UML class diagram notation in Mermaid.

## Complete Diagram
```mermaid
classDiagram
    %% Package representation
    namespace Package1 {
        class ClassInPackage
    }
    
    %% Interface
    class UserRepo {
        <<interface>>
        +method() void
    }
    
    %% Abstract Class
    class Component {
        <<abstract>>
        +componentDidMount() void
        +render() void
    }
    
    %% Regular Class
    class User {
        -nameProperty: String
        +isActive() boolean
    }
```
```mermaid
classDiagram

    %% Inheritance Example
    class Animal {
        <<abstract>>
        +makeSound() void
    }
    class Dog {
        +makeSound() void
    }
    Dog --|> Animal : inherits
    
    %% Implementation/Realization Example
    class Serializable {
        <<interface>>
        +serialize() string
    }
    class DataModel {
        +serialize() string
    }
    DataModel ..|> Serializable : implements
```

```mermaid
classDiagram
    %% Association (bidirectional)
    class Teacher
    class Student
    Teacher -- Student : teaches/learns from
    
    %% One-way Association
    class Driver
    class Car
    Driver --> Car : drives
    
    %% Aggregation
    class Professor {
        -classes: List~Class~
    }
    class Class {
        -name: string
    }
    Professor o-- "0..*" Class : teaches
    
    %% Composition
    class UserAccount {
        -username: UserName
    }
    class UserName {
        -value: string
    }
    UserAccount *-- "1" UserName : has
    
    %% Notes
    note for UserAccount "UserName can't exist<br>as separate parts away<br>from UserAccount"
    note for Professor "Professor has many classes.<br>Classes can survive if<br>Professor is disposed"
```

## Quick Reference

### Class Types

| Type | Notation | Example |
|------|----------|---------|
| **Interface** | `<<interface>>` | UserRepo |
| **Abstract Class** | `<<abstract>>` | Component |
| **Regular Class** | No annotation | User |

### Visibility Modifiers

| Symbol | Meaning |
|--------|---------|
| `+` | public |
| `-` | private |
| `#` | protected |

### Relationships

| Relationship | Mermaid Syntax | Visual | Description |
|-------------|----------------|-----------|-------------|
| **Inheritance** | `B --\|> A` | `B ──────▷ A` | B inherits from A. Creates an "is-a" relationship. A is a generalization. |
| **Implementation** | `B ..\|> A` | `B ┄┄┄┄▷ A` | B is a concrete implementation/realization of A (interface). |
| **Association** | `A -- B` | `A ────── B` | A and B call each other. Bidirectional relationship. |
| **One-way Association** | `A --> B` | `A ─────> B` | A can call B's properties/methods, but not vice versa. |
| **Aggregation** | `A o-- B` | `A◇────── B` | A has 1 or more instances of B. B can survive if A is disposed.<br>**Ex:** Professor (1) "has-many" classes (0..\*) to teach.<br>**Ex:** Pond (0..1) "has-many" ducks (0..\*). Ducks can survive if pond is destroyed. |
| **Composition** | `A *-- B` | `A ◆──── B` | A has 1 or more instances of B. B cannot survive if A is disposed.<br>**Ex:** User (1) "has a" UserName (1). UserNames can't exist as separate parts away from a User in our application. |

### Multiplicity Notation

| Notation | Meaning |
|----------|---------|
| `1` | Exactly one |
| `0..1` | Zero or one |
| `0..*` or `*` | Zero or more |
| `1..*` | One or more |
| `n..m` | Between n and m |

## Examples

### Aggregation vs Composition

**Aggregation** (weak "has-a" - parts can exist independently):
```mermaid
classDiagram
    class Pond
    class Duck
    Pond o-- "0..*" Duck : has
```
Ducks can exist without the pond.

**Composition** (strong "has-a" - parts die with the whole):
```mermaid
classDiagram
    class Car
    class Engine
    Car *-- "1" Engine : has
```
Engine cannot exist without the car.

---

*Based on the UML Class Diagram Cheatsheet by khalilstemmler.com*