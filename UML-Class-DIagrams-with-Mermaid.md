# Mermaid Class Diagrams

## What is Mermaid?

Mermaid is a text-based diagramming tool that allows you to create diagrams using simple markdown-like syntax. It's particularly useful for:
- Documentation in GitHub repositories
- Technical specifications
- Quick prototyping of system designs
- Collaborative design discussions

### Benefits

- Create diagrams using simple markdown-like syntax
- No need for drag-and-drop tools or complex software
- (Text) So easy to version control with Git

---

## Getting Started

Below is a subset of mermaid syntax. **The full syntax is available [here](https://mermaid.js.org/syntax/classDiagram.html)**

### Basic Structure

Every Mermaid class diagram starts with a code block:

````markdown
```mermaid
classDiagram
    class ClassName
```
````

Which renders as:

```mermaid
classDiagram
    class ClassName
```


## Part 1: Creating Classes

Simple Class Declaration


The most basic form - just the class name:

````markdown
```mermaid
	classDiagram
	    class Student
	    class Course
	    class Professor
```
````

```mermaid
	classDiagram
	    class Student
	    class Course
	    class Professor
```

_Note: You can declare multiple classes, one per line._

### Adding Attributes (Properties)


Classes have data they store. Add attributes inside curly braces {}:

````markdown
```mermaid
classDiagram
    class Student {
        name :string
        studentID :int
        email :string 
        grade :float
    }
```
````


```mermaid
classDiagram
    class Student {
        name :string
        studentID :int
        email :string 
        grade :float
    }
```


#### Key Points:

* List the attribute first, then the data type
* Common types: String, int, double, bool, Date

### Adding Methods (Functions)

Methods are actions a class can perform. Add them after attributes. Methods use parentheses () to distinguish them from attributes:

````markdown
```mermaid
classDiagram
    class Student {
        name :string
        studentID :int
        email :string 
        grade :float
    
        enroll()
        dropCourse()
        calculateGradeAvg() :float
    }
```
````

```mermaid
classDiagram
    class Student {
        name :string
        studentID :int
        email :string 
        grade :float
        enroll()
        dropCourse()
        calculateGradeAvg() :float
    }
```
__Note: mermaid puts attributes and methods in different sections__

## Part 2: Visibility Modifiers


In object-oriented programming, we control access to class members using visibility modifiers:

| Symbol | Meaning | Description |
|--------|---------|-------------|
| `+` | Public | Accessible from anywhere |
| `-` | Private | Only accessible within the class |
| `#` | Protected | Accessible in class and subclasses |


````markdown
```mermaid
classDiagram
    class BankAccount {
        +accountNumber :string
        +accountHolder :string
        -balance :double
        #accountType: string
        +deposit(amount :double)
        +withdraw(amount :double)
        +getBalance() :double
        -calculateInterest() :double
        #validateTransaction() :bool
    }
```
````


```mermaid
classDiagram
    class BankAccount {
        +accountNumber :string
        +accountHolder :string
        -balance :double
        #accountType: string
        +deposit(amount :double)
        +withdraw(amount :double)
        +getBalance() :double
        -calculateInterest() :double
        #validateTransaction() :bool
    }
```

## Part 3: Relationships Between Classes

#### Inheritance (Is-A Relationship)


Use <|-- to show inheritance. The arrow points to the parent class.

````markdown
```mermaid
classDiagram
    Animal <|-- Dog
    Animal <|-- Cat
    Animal <|-- Bird
    
    class Animal {
        +name :string
        +age :int
        +eat()
        +sleep()
    }
    class Dog {
        +breed :string
        +bark()
    }
    class Cat {
        +isIndoor :bool
        +meow()
    }
    class Bird {
        +canFly :bool
        +chirp()
    }
```
````

```mermaid
classDiagram
    Animal <|-- Dog
    Animal <|-- Cat
    Animal <|-- Bird
    
    class Animal {
        +name :string
        +age :int
        +eat()
        +sleep()
    }
    class Dog {
        +breed :string
        +bark()
    }
    class Cat {
        +isIndoor :bool
        +meow()
    }
    class Bird {
        +canFly :bool
        +chirp()
    }
```

#### Association (Uses/Knows About)


Use --> to show a simple association (one class uses another):



````markdown
```mermaid
classDiagram
    Student --> Course
    Professor --> Course
    
    class Student {
        +name: string
        +enroll()
    }
    class Course {
        +courseCode :string
        +title :string
    }
    class Professor {
        +name :string
        +teach()
    }
```
````

```mermaid
classDiagram
    Student --> Course
    Professor --> Course
    
    class Student {
        +name: string
        +enroll()
    }
    class Course {
        +courseCode :string
        +title :string
    }
    class Professor {
        +name :string
        +teach()
    }
```

Read as: "Student uses/enrolls in Course", "Professor teaches Course"


#### Composition (Strong Ownership - Has-A)


Use *-- for composition. The component cannot exist without the container.



````markdown
```mermaid
classDiagram
    House *-- Room
    Room *-- Door
    Room *-- Window
    
    class House {
        +address :string
        +numberOfFloors :int
    }
    class Room {
        +type :string
        +area : double
    }
    class Door {
        +material :material
        +isLocked :bool
    }
    class Window {
        +width: double
        +height:double 
    }
```
````

```mermaid
classDiagram
    House *-- Room
    Room *-- Door
    Room *-- Window
    
    class House {
        +address :string
        +numberOfFloors :int
    }
    class Room {
        +type :string
        +area : double
    }
    class Door {
        +material :material
        +isLocked :bool
    }
    class Window {
        +width: double
        +height:double 
    }
```

Read as: "House HAS Rooms" (if you destroy the house, rooms are destroyed too)


#### Aggregation (Weak Ownership)


Use o-- for aggregation. The component can exist independently.


	classDiagram
	    University o-- Professor
	    Department o-- Student
	    
	    class University {
	        +name :string
	        +location: string
	    }
	    class Department {
	        +name :string
	        +building :string
	    }
	    class Professor {
	        +name :string
	        +specialty :string
	    }
	    class Student {
	        +name :string
	        +year : int
	    }

Read as: "University has Professors" (professors can exist without the university)


---

#### Dependency (Uses Temporarily)

Use ..> for dependency (dashed line). One class temporarily uses another.

````markdown
```mermaid
	classDiagram
	    OrderProcessor ..> PaymentGateway
	    OrderProcessor ..> EmailService
	    
	    class OrderProcessor {
	        +processOrder()
	        +sendConfirmation()
	    }
	    class PaymentGateway {
	        +processPayment()
	    }
	    class EmailService {
	        +sendEmail()
	    }
```
````

```mermaid
	classDiagram
	    OrderProcessor ..> PaymentGateway
	    OrderProcessor ..> EmailService
	    
	    class OrderProcessor {
	        +processOrder()
	        +sendConfirmation()
	    }
	    class PaymentGateway {
	        +processPayment()
	    }
	    class EmailService {
	        +sendEmail()
	    }
```
Read as: "OrderProcessor depends on PaymentGateway"


---

## Part 4: Multiplicity (Cardinality)


Multiplicity shows how many instances of one class relate to another.

Common Multiplicities

- 1 - Exactly one
- 0..1 - Zero or one
- "*" - Zero or many
- 1..* - One or many
- 0..* - Zero or many (same as *)

Example: School System
````markdown
```mermaid
	classDiagram
	    Student "1..*" --> "1..*" Course : enrolls in
	    Professor "1" --> "1..*" Course : teaches
	    Department "1" --> "*" Course : offers
	    
	    class Student {
	        +name :string
	        +studentID :string
	    }
	    class Course {
	        +Sring courseCode :string
	        +title :string
	    }
	    class Professor {
	        +name :string
	        +office :string
	    }
	    class Department {
	        +name :string
	    }
```
````
```mermaid
	classDiagram
	    Student "1..*" --> "1..*" Course : enrolls in
	    Professor "1" --> "1..*" Course : teaches
	    Department "1" --> "*" Course : offers
	    
	    class Student {
	        +name :string
	        +studentID :string
	    }
	    class Course {
	        +Sring courseCode :string
	        +title :string
	    }
	    class Professor {
	        +name :string
	        +office :string
	    }
	    class Department {
	        +name :string
	    }
```
Read as:

- A Student enrolls in 1 or more Courses
- A Course has 1 or more Students
- A Professor teaches 1 or more Courses
- A Course is taught by exactly 1 Professor
- A Department offers 0 or more Courses


***
**For all other mermaid class diagram features look [here](https://mermaid.js.org/syntax/classDiagram.html)**.
