## Day 1 — Part 4: SOLID Principles

**SOLID** is a set of 5 design principles used to make code more **maintainable, extensible, flexible, and loosely coupled**.

```text
S → Single Responsibility Principle
O → Open/Closed Principle
L → Liskov Substitution Principle
I → Interface Segregation Principle
D → Dependency Inversion Principle
```

---

# 1. S — Single Responsibility Principle (SRP)

> **A class should have only one responsibility and one reason to change.**

### ❌ Bad Design

```java
class OrderService {

    void createOrder() {
        // create order
    }

    void makePayment() {
        // payment
    }

    void sendNotification() {
        // notification
    }

    void assignDeliveryPartner() {
        // delivery
    }
}
```

One class is handling:

- Order
- Payment
- Notification
- Delivery

If payment logic changes, `OrderService` changes.

### ✅ Good Design

```text
OrderService
    ↓
PaymentService
    ↓
NotificationService
    ↓
DeliveryService
```

```java
class OrderService {

    void createOrder() {
        // order logic
    }
}

class PaymentService {

    void makePayment() {
        // payment logic
    }
}

class NotificationService {

    void sendNotification() {
        // notification logic
    }
}

class DeliveryService {

    void assignDeliveryPartner() {
        // delivery logic
    }
}
```

Each class has **one responsibility**.

**Swiggy example:**

```text
OrderService       → Order
PaymentService     → Payment
RestaurantService  → Restaurant
DeliveryService    → Delivery
NotificationService → Notifications
```

---

# 2. O — Open/Closed Principle (OCP)

> **Classes should be open for extension but closed for modification.**

Suppose our payment system supports:

```text
UPI
Card
Wallet
```

### ❌ Bad Design

```java
class PaymentService {

    void pay(String type) {

        if (type.equals("UPI")) {
            // UPI payment
        }
        else if (type.equals("CARD")) {
            // Card payment
        }
        else if (type.equals("WALLET")) {
            // Wallet payment
        }
    }
}
```

Tomorrow we add **Net Banking**.

We have to modify `PaymentService`.

### ✅ Good Design

```java
interface Payment {

    void pay(double amount);
}
```

```java
class UPIPayment implements Payment {

    public void pay(double amount) {
        // UPI
    }
}
```

```java
class CardPayment implements Payment {

    public void pay(double amount) {
        // Card
    }
}
```

```java
class WalletPayment implements Payment {

    public void pay(double amount) {
        // Wallet
    }
}
```

Now:

```java
class NetBankingPayment implements Payment {

    public void pay(double amount) {
        // Net Banking
    }
}
```

We **extended** the system without modifying existing payment classes.

```text
Payment
   │
   ├── UPI
   ├── Card
   ├── Wallet
   └── NetBanking ← New
```

That's **Open/Closed Principle**.

---

# 3. L — Liskov Substitution Principle (LSP)

> **A child class should be replaceable wherever its parent is expected without breaking the program.**

### Payment Example

```java
interface Payment {

    void pay(double amount);
}
```

```java
class UPIPayment implements Payment {

    public void pay(double amount) {
        System.out.println("UPI Payment");
    }
}
```

```java
class CardPayment implements Payment {

    public void pay(double amount) {
        System.out.println("Card Payment");
    }
}
```

Now:

```java
Payment payment;

payment = new UPIPayment();
payment.pay(500);

payment = new CardPayment();
payment.pay(500);
```

Both can safely replace the `Payment` reference.

```text
Payment
   ↑
   ├── UPIPayment
   └── CardPayment
```

### ❌ LSP Violation Example

Suppose:

```java
class Payment {

    void pay() {
        // payment
    }

    void refund() {
        // refund
    }
}
```

Then we create:

```java
class CashOnDelivery extends Payment {

    @Override
    void refund() {
        throw new UnsupportedOperationException();
    }
}
```

Now `CashOnDelivery` cannot properly behave like a `Payment`.

This indicates the abstraction/design is wrong.

---

# 4. I — Interface Segregation Principle (ISP)

> **A class should not be forced to implement methods it doesn't need.**

### ❌ Bad Design

```java
interface SwiggyUser {

    void placeOrder();

    void cancelOrder();

    void makePayment();

    void deliverOrder();
}
```

A customer doesn't need:

```text
deliverOrder()
```

A delivery partner doesn't need:

```text
makePayment()
```

### ✅ Good Design

Split into smaller interfaces:

```java
interface Customer {

    void placeOrder();

    void cancelOrder();
}
```

```java
interface PaymentUser {

    void makePayment();
}
```

```java
interface DeliveryPartner {

    void deliverOrder();
}
```

Now each class implements only what it needs.

```text
Customer
 ├── placeOrder()
 └── cancelOrder()

PaymentUser
 └── makePayment()

DeliveryPartner
 └── deliverOrder()
```

This makes interfaces **small and focused**.

---

# 5. D — Dependency Inversion Principle (DIP)

> **High-level classes should not depend directly on low-level classes. Both should depend on abstractions.**

### ❌ Bad Design

```java
class OrderService {

    private UPIPayment payment = new UPIPayment();

    void placeOrder() {
        payment.pay();
    }
}
```

`OrderService` is tightly coupled to `UPIPayment`.

If tomorrow we want Card:

```text
OrderService
      ↓
   UPIPayment
```

We have to modify `OrderService`.

### ✅ Good Design

Create an abstraction:

```java
interface Payment {

    void pay();
}
```

```java
class UPIPayment implements Payment {

    public void pay() {
        System.out.println("UPI Payment");
    }
}
```

```java
class CardPayment implements Payment {

    public void pay() {
        System.out.println("Card Payment");
    }
}
```

Now:

```java
class OrderService {

    private Payment payment;

    OrderService(Payment payment) {
        this.payment = payment;
    }

    void placeOrder() {
        payment.pay();
    }
}
```

Usage:

```java
Payment payment = new UPIPayment();

OrderService orderService = new OrderService(payment);

orderService.placeOrder();
```

Tomorrow:

```java
Payment payment = new CardPayment();
```

`OrderService` doesn't change.

```text
             Payment
            (Interface)
             ↑     ↑
            /       \
         UPI        Card
           \         /
            ↓       ↓
          OrderService
```

This is **loose coupling**.

---

# SOLID — Quick Revision

| Principle | Simple Meaning | Example |
|---|---|---|
| **S** | One class → one responsibility | `OrderService`, `PaymentService` |
| **O** | Extend without modifying existing code | Add `WalletPayment` |
| **L** | Child should safely replace parent | `UPIPayment` → `Payment` |
| **I** | Keep interfaces small | Separate Customer/Delivery interfaces |
| **D** | Depend on abstraction, not concrete class | `OrderService → Payment` |

### Most important for LLD

```text
SOLID
  ↓
Better Class Design
  ↓
Loose Coupling
  ↓
Easy to Change
  ↓
Easy to Extend
  ↓
Maintainable System
```