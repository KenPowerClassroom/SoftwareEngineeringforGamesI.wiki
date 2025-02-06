# Class Diagram case study 1

```mermaid
classDiagram

class Vehicle{
 -speed : int
 +turn() angle
}

<<interface>> Vehicle

class Car{
 -fuel

+addFuel()
+accelerate()
brake(force:Newtons)
}

Vehicle <|.. Car

class ElectricCar{
    +range()
}

Car <|-- ElectricCar

class MotorBike

Vehicle <|.. MotorBike
Lorry ..|> Vehicle
```

#### Which statements below is true of the diagram above?

- [ ] Car extends Vehicle.  
- [ ] ElectricCar is a subclass of Car.  
- [ ] Vehicle has private attributes.  
- [ ] Car has a private attribute named fuel.  
- [ ] Lorry implements Vehicle just like Car and MotorBike.  
- [ ] ElectricCar implements Vehicle directly.  
- [ ] The method `turn()` in `Vehicle` takes an `angle` parameter.  
- [ ] Car has an attribute named `speed`. 
- [ ] MotorBike and Lorry inherit from Car.   
- [ ] The `brake(force:Newtons)` method in Car is private.  
- [ ] An object of ElectricCar is also an instance of Car.  
- [ ] Vehicle is an abstract class.  
- [ ] The `range()` method exists in ElectricCar.  
- [ ] Car has a method named `addFuel()`.  
- [ ] Vehicle is an interface, not a concrete class.  
- [ ] All classes in the diagram inherit from Car.  
- [ ] Car implements the Vehicle interface.  
- [ ] The `turn()` method exists in Lorry.  
- [ ] MotorBike does not inherit from Car.  
- [ ] ElectricCar cannot use the `addFuel()` method.  
---


# Class Diagram case study 2

```mermaid
classDiagram

class A
class B
class C
class D

A --|> B
A *-- C
C o-- D
D --> B
C .. B

```

#### Which statement below on the above diagram are true

- [ ] A inherits from B.  
- [ ] A has a composition relationship with C.  
- [ ] C has an aggregation relationship with D.  
- [ ] D has a dependency on B.  
- [ ] C has an association with B.  
- [ ] A has a generalization relationship with C.  
- [ ] D is associated with B via a directed association.  
- [ ] A depends on D.  
- [ ] C is a subclass of B.  
- [ ] C is an abstract class.  
- [ ] A is the parent class of B.  
- [ ] C has a weak relationship with B.  
- [ ] D has a strong ownership relationship with C.  
- [ ] A and C are connected via an aggregation relationship.  
- [ ] B inherits from A.  
- [ ] C is part of A in a composition relationship.  
- [ ] D uses B but does not own it.  
- [ ] The relationship between C and D is dependency.  
- [ ] A implements B as an interface.  
- [ ] The relationship between C and B is composition.  