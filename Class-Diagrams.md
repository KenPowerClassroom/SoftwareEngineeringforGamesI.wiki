# Class Diagram Case study 1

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
Vehicle <|.. Lorry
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


```mermaid
classDiagram
    Animal <|-- Duck
    Animal <|-- Fish
    Animal <|-- Zebra
    Animal : +int age
    Animal : +String gender
    Animal: +isMammal()
    Animal: +mate()
    class Duck{
      +String beakColor
      +swim()
      +quack()
    }
    class Fish{
      -int sizeInFeet
      -canEat()
    }
    class Zebra{
      +bool is_wild
      +run()
    }
```