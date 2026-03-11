# Cohesion exercises

Question to ask your self:

> **Do most methods use most of the class data?**

---

# Exercise 1

```cpp
class BankAccount {
private:
    double balance;
    std::string accountHolder;

public:
    void deposit(double amount) {
        balance += amount;
    }

    void withdraw(double amount) {
        balance -= amount;
    }

    void printAccount() {
        std::cout << accountHolder << " : " << balance << std::endl;
    }
};
```

### Analysis (create a member/attribute matrix)

Identify which fields each method uses.

| Method       | Uses balance | Uses accountHolder |
| ------------ | ------------ | ------------------ |
| deposit      | ✔            |                    |
| withdraw     | ✔            |                    |
| printAccount | ✔            | ✔                  |

### Conclusion

✅ **Good cohesion**

All methods relate to **bank account data**.

---

# Exercise 2 

```cpp
class UtilityManager {
private:
    std::string studentName;
    int studentGrade;

    double temperature;
    std::string city;

public:
    void printStudent() {
        std::cout << studentName << " " << studentGrade << std::endl;
    }

    double convertToFahrenheit() {
        return temperature * 1.8 + 32;
    }

    void printWeather() {
        std::cout << city << " " << temperature << std::endl;
    }
};
```

### Analysis

| Method              | studentName | studentGrade | temperature | city |
| ------------------- | ----------- | ------------ | ----------- | ---- |
| printStudent        | ✔           | ✔            |             |      |
| convertToFahrenheit |             |              | ✔           |      |
| printWeather        |             |              | ✔           | ✔    |

### Conclusion

❌ **Bad cohesion**

The class mixes **student data and weather data**.

Better design:

```cpp
class Student
class Weather
class TemperatureConverter
```

---

# Exercise 3 

```cpp
class Order {
private:
    int orderId;
    double total;
    std::string customerEmail;

public:
    void calculateTotal(double price, int quantity) {
        total = price * quantity;
    }

    void printOrder() {
        std::cout << orderId << " : " << total << std::endl;
    }

    void emailReceipt() {
        std::cout << "Email sent to " << customerEmail << std::endl;
    }
};
```

### Student Task

| Method         | orderId | total | customerEmail |
| -------------- | ------- | ----- | ------------- |
| calculateTotal |         | ✔     |               |
| printOrder     | ✔       | ✔     |               |
| emailReceipt   |         |       | ✔             |

### Discussion

Some may argue:

* **Good cohesion** → emailing is part of order processing
* **Lower cohesion** → emailing should be handled by a **NotificationService**

[Deep dive into this example](https://github.com/KenPowerClassroom/SoftwareEngineeringforGamesI/wiki/Cohesion-ambiguous-example-deep-dive)

---

# Classroom Exercise

### Cohesion Rule

A well-designed class usually has:

* **Methods that work on the same data**
* **One clear responsibility**


> If a method only uses one field that no other method uses, should it belong in this class?

---

