# Day 1 学习资料：面向对象编程 (OOP)

## 1. 核心词汇与概念

| 英文术语 | 中文参考 | 英文解释与例句 |
|---------|----------|---------------|
| **Class** | 类 | A blueprint or template for creating objects. It defines the properties (fields) and behaviors (methods) that the objects created from it will have.<br>**例句:** "A `Car` class might define fields like `color` and `speed`, and methods like `accelerate()` and `brake()`." |
| **Object / Instance** | 对象 / 实例 | A single entity created from a class. It is a concrete realization of the class blueprint.<br>**例句:** "`myCar` is an **object** (or **instance**) of the `Car` class. We use the `new` keyword to create an object." |
| **Abstraction** | 抽象 | The concept of hiding the complex implementation details and showing only the essential features to the user.<br>**例句:** "When you use the `brake()` method of a car, you don't need to know how the brake system works internally. That's **abstraction**." |
| **Encapsulation** | 封装 | The technique of bundling the data (fields) and the code that acts on the data (methods) together as a single unit. It also restricts direct access to some of an object's components.<br>**例句:** "We make fields `private` and provide `public` getter and setter methods to control access. This is **encapsulation**." |
| **Inheritance** | 继承 | A mechanism where a new class (child class) can acquire the properties and behaviors of an existing class (parent class). It promotes code reusability.<br>**例句:** "An `ElectricCar` class can **inherit** from the `Car` class. So, `ElectricCar` automatically has fields like `color` and methods like `accelerate()`." |
| **Polymorphism** | 多态 | The ability of an object to take on many forms. The most common use is when a parent class reference is used to refer to a child class object.<br>**例句:** "We have a method `fuelUp(Vehicle v)`. We can pass a `Car` object or a `Truck` object to it, and it will call the correct `fuelUp` implementation for each. That's **polymorphism**." |
| **Interface** | 接口 | A reference type in Java that defines a contract that implementing classes must follow. It can contain method signatures, default methods, and static methods.<br>**例句:** "The `Chargeable` **interface** might declare a method `chargeBattery()`. Any class, like `ElectricCar` or `Phone`, can **implement** this interface." |
| **Abstract Class** | 抽象类 | A class that cannot be instantiated. It is meant to be extended by other classes. It can contain both abstract methods (without a body) and concrete methods (with a body).<br>**例句:** "An `Animal` **abstract class** might have an abstract method `makeSound()`, forcing all subclasses like `Dog` and `Cat` to provide their own implementation." |

## 2. 关键动词与表达

| 英文表达 | 中文参考 | 使用场景 |
|---------|----------|----------|
| **To instantiate a class** | 实例化一个类 | "We use the `new` keyword to **instantiate a class** and create an object." |
| **To invoke / call a method** | 调用一个方法 | "The program **invokes the `calculate()` method** when the button is clicked." |
| **To extend a class** | 继承一个类 | "The `ElectricCar` class **extends** the `Car` class." |
| **To implement an interface** | 实现一个接口 | "Our `ElectricCar` class **implements** the `Chargeable` interface." |
| **To override a method** | 重写一个方法 | "The child class can **override the `displayInfo()` method** to provide its own specific behavior." |
| **To overload methods** | 重载方法 | "We can **overload methods** by having multiple methods with the same name but different parameters in the same class." |
| **Access Modifier** | 访问修饰符 | "`private`, `protected`, `public`, and default are **access modifiers** in Java." |

## 3. 代码示例与解释

```java
// 1. Abstraction and Encapsulation
public class BankAccount {
    private double balance; // Encapsulated field (private)

    // Public getter for controlled access
    public double getBalance() {
        return balance;
    }

    // Public method to interact with the encapsulated field
    public void deposit(double amount) {
        if (amount > 0) {
            balance += amount; // Implementation details are hidden (abstraction)
        }
    }
}

// 2. Inheritance and Method Overriding
public class Vehicle {
    public void start() {
        System.out.println("Vehicle is starting...");
    }
}

// Car inherits from Vehicle
public class Car extends Vehicle {
    // Override the start method for specific behavior
    @Override
    public void start() {
        System.out.println("Car is starting with a key...");
    }
}

// 3. Polymorphism in action
public class Main {
    public static void main(String[] args) {
        // Polymorphism: Vehicle reference, Car object
        Vehicle myVehicle = new Car();
        myVehicle.start(); // Outputs: "Car is starting with a key..."
    }
}