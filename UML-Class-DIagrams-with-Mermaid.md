# Mermaid Class Diagrams

## What is Mermaid?

Mermaid is a text-based diagramming tool that allows you to create diagrams using simple markdown-like syntax. It's particularly useful for:
- Documentation in GitHub repositories
- Technical specifications
- Quick prototyping of system designs
- Collaborative design discussions

**Key Benefit:** Your diagrams live alongside your code and are version-controlled!

---

## Getting Started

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

_ Note: You can declare multiple classes, one per line._

### Adding Attributes (Properties)


Classes have data they store. Add attributes inside curly braces {}:

````markdown
```mermaid
classDiagram
    class Student {
        String name
        int studentID
        String email
        double gpa
    }
```
````


```mermaid
classDiagram
    class Student {
        String name
        int studentID
        String email
        double gpa
    }
```


#### Key Points:

* - List the data type first, then the attribute name
* - Common types: String, int, double, bool, Date

### Adding Methods (Functions)

Methods are actions a class can perform. Add them after attributes. Methods use parentheses () to distinguish them from attributes:

````markdown
```mermaid
classDiagram
    class Student {
        String name
        int studentID
        String email
        double gpa
        enroll()
        dropCourse()
        calculateGPA()
    }
```
````

```mermaid
classDiagram
    class Student {
        String name
        int studentID
        String email
        double gpa
        enroll()
        dropCourse()
        calculateGPA()
    }
```

## Part 2: Visibility Modifiers


In object-oriented programming, we control access to class members using visibility modifiers:| Symbol | Meaning | Description |
|--------|---------|-------------|
| `+` | Public | Accessible from anywhere |
| `-` | Private | Only accessible within the class |
| `#` | Protected | Accessible in class and subclasses |


````markdown
```mermaid
classDiagram
    class BankAccount {
        +String accountNumber
        +String accountHolder
        -double balance
        #String accountType
        +deposit(amount)
        +withdraw(amount)
        +getBalance()
        -calculateInterest()
        #validateTransaction()
    }
```
````


```mermaid
classDiagram
    class BankAccount {
        +String accountNumber
        +String accountHolder
        -double balance
        #String accountType
        +deposit(amount)
        +withdraw(amount)
        +getBalance()
        -calculateInterest()
        #validateTransaction()
    }
```
