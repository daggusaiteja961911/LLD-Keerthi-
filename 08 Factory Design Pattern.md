# Day 3 — Factory Design Patterns

## 1. Factory Design Pattern — Basic Idea

Factory patterns are **Creational Design Patterns**.

They focus on **how objects are created**.

Instead of allowing the client to directly create objects using `new`, object creation is handled by a dedicated class/method.

### Why?

Without a factory:

```text
OrderService
   ↓
new UPIPayment()
new CardPayment()
new WalletPayment()
```

The service becomes tightly coupled to concrete classes.

With a factory:

```text
OrderService
      ↓
 PaymentFactory
      ↓
 ┌────┼──────┐
UPI  Card   Wallet
```

The client only asks for the required object.

### Real-world examples

**Payment service:**

```text
PaymentFactory
 ├── UPI
 ├── Card
 └── Wallet
```

**Swiggy notifications:**

```text
NotificationFactory
 ├── SMS
 ├── Email
 └── Push
```

**Vehicle booking:**

```text
VehicleFactory
 ├── Bike
 ├── Auto
 └── Car
```

**Database connection:**

```text
ConnectionFactory
 ├── MySQL
 ├── PostgreSQL
 └── MongoDB
```

The common idea is:

> **The client should not worry about which concrete object needs to be created.**

---

# 2. Simple Factory Pattern

Simple Factory centralizes object creation in **one factory**.

### Payment Example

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

Factory:

```java
class PaymentFactory {

    public static Payment createPayment(String type) {

        if (type.equals("UPI")) {
            return new UPIPayment();
        }

        if (type.equals("CARD")) {
            return new CardPayment();
        }

        return null;
    }
}
```

Usage:

```java
Payment payment = PaymentFactory.createPayment("UPI");

payment.pay();
```

### Structure

```text
Client
  ↓
PaymentFactory
  ↓
 ┌──────┬──────┐
UPI    Card   Wallet
```

**Note:** Simple Factory is commonly taught as a factory pattern, but it is **not one of the original Gang of Four (GoF) 23 patterns**.

---

# 3. Factory Method Pattern

Factory Method moves the creation decision to **subclasses**.

### Payment Example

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

Creator:

```java
abstract class PaymentProcessor {

    abstract Payment createPayment();

    void processPayment() {
        Payment payment = createPayment();
        payment.pay();
    }
}
```

UPI creator:

```java
class UPIProcessor extends PaymentProcessor {

    @Override
    Payment createPayment() {
        return new UPIPayment();
    }
}
```

Card creator:

```java
class CardProcessor extends PaymentProcessor {

    @Override
    Payment createPayment() {
        return new CardPayment();
    }
}
```

Usage:

```java
PaymentProcessor processor = new UPIProcessor();

processor.processPayment();
```

### Structure

```text
          PaymentProcessor
                 │
          createPayment()
                 △
          ┌──────┴──────┐
          │             │
    UPIProcessor   CardProcessor
          │             │
     UPIPayment     CardPayment
```

### Key idea

> **The parent defines the creation method, but the child decides which object to create.**

---

# 4. Abstract Factory Pattern

Abstract Factory is used when we need to create **multiple related objects that belong to the same family**.

### Payment Gateway Example

Suppose we support:

```text
Paytm
Razorpay
```

Each has:

```text
Payment
Refund
```

So we have families:

```text
Paytm Family
 ├── PaytmPayment
 └── PaytmRefund

Razorpay Family
 ├── RazorpayPayment
 └── RazorpayRefund
```

### Product interfaces

```java
interface Payment {
    void pay();
}

interface Refund {
    void refund();
}
```

### Abstract Factory

```java
interface PaymentFactory {

    Payment createPayment();

    Refund createRefund();
}
```

### Paytm Factory

```java
class PaytmFactory implements PaymentFactory {

    public Payment createPayment() {
        return new PaytmPayment();
    }

    public Refund createRefund() {
        return new PaytmRefund();
    }
}
```

### Razorpay Factory

```java
class RazorpayFactory implements PaymentFactory {

    public Payment createPayment() {
        return new RazorpayPayment();
    }

    public Refund createRefund() {
        return new RazorpayRefund();
    }
}
```

Usage:

```java
PaymentFactory factory = new PaytmFactory();

Payment payment = factory.createPayment();
Refund refund = factory.createRefund();
```

Both objects come from the **same Paytm family**.

---

# 5. Main Difference

| Pattern | What it does |
|---|---|
| **Simple Factory** | One factory creates different objects |
| **Factory Method** | Subclasses decide which object to create |
| **Abstract Factory** | Creates a family of related objects |

### Easy way to remember

```text
Simple Factory
    ↓
"Create one required object."

Factory Method
    ↓
"Let the subclass decide which object."

Abstract Factory
    ↓
"Create a complete family of related objects."
```

All three are related to **object creation**, so they come under:

```text
Creational Design Patterns
        ↓
     Factories
        ├── Simple Factory
        ├── Factory Method
        └── Abstract Factory
```