# Debate whether `emailReceipt()` belongs inside the `Order` class or in a separate `NotificationService`.

The goal is **not to find one correct answer**, but to learn to think about **responsibility and design trade-offs**.

---

Is this class cohesive?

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

# Discussion Points

## 1. Responsibility of the Class

> What is the **main responsibility** of the `Order` class?

Possible answers:

* Represent an order
* Store order information
* Process an order

Discussion:

* If the responsibility is **“manage orders”**, emailing might belong.
* If the responsibility is **“store order data”**, emailing probably does not.

---

## 2. Data Ownership

Ask:

> Does the `Order` class have the data needed to send the email?

In the example:

```cpp
customerEmail
orderId
total
```

Discussion:

* The class already **contains the necessary information**.
* That makes including the email method **convenient**.

But ask:

> What happens if we later send **SMS, push notifications, or PDFs**?

Now the class may become **too large**.

---

## 3. Single Responsibility Principle


Question:

> Does the class have **more than one reason to change**?

Example changes:

* Order calculation changes
* Email format changes
* Notification system changes

Discussion:
If email changes often, that suggests **email logic should be separate**.

---

## 4. Reusability

Ask:

> Could other parts of the system need to send emails?

Examples:

* Password reset
* Shipping notification
* Promotions

Discussion:
If yes, a **NotificationService** may be better because it can be reused.

---

## 5. Coupling

Ask:

> What happens if the email system changes?

Example:

* Move from SMTP to an external API.

If email code is inside `Order`, **many order-related files may change**.

Separating notification logic reduces **coupling**.

---

## 6. Simplicity vs Over-Engineering

Ask:

> Are we solving a real problem or adding unnecessary complexity?

For **small programs**:

* Keeping `emailReceipt()` in `Order` may be perfectly fine.

For **large systems**:

* Separate services are usually better.

BUT **context matters**.

---

# Two Possible Designs

### Design A – Email inside Order

```cpp
class Order {
public:
    void emailReceipt();
};
```

Pros:

* Simple
* Direct access to order data

Cons:

* Mixed responsibilities

---

### Design B – Notification Service

```cpp
class NotificationService {
public:
    void sendOrderReceipt(const Order& order);
};
```

Pros:

* Clear separation
* Reusable
* Easier to modify

Cons:

* Slightly more complex

---

# Good Question to End the Discussion

Ask:

> If we add **SMS receipts and push notifications**, what happens to the `Order` class?

Answer:

* The class starts **growing too much**
* Cohesion **decreases**

---

# Takeaways

A cohesive class should answer:

> **“What is this class responsible for?”**

If the answer needs **“and”**, cohesion might be weakening.

Example:

> The `Order` class **stores orders AND sends emails**

That often signals a design issue.


