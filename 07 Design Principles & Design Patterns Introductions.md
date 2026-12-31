# Day 2 — Part 3: Design Principles & Design Patterns

## 1. Important Design Principles

These principles help us write **simple, maintainable, and flexible LLD code**.

---

### KISS — Keep It Simple, Stupid

> **Keep the design as simple as possible.**

Don't add unnecessary complexity when a simple solution is enough.

### ❌ Bad

For a simple payment:

```text
Order
 ↓
PaymentManager
 ↓
PaymentProcessorFactory
 ↓
PaymentStrategyResolver
 ↓
PaymentService
 ↓
UPI
```

Too many unnecessary layers.

### ✅ Good

```text
Order
 ↓
PaymentService
 ↓
UPIPayment
```

**LLD rule:** Don't make the design complicated just to make it look advanced.

---

## 2. YAGNI — You Aren't Gonna Need It

> **Don't build functionality until it is actually needed.**

Suppose Swiggy currently supports:

```text
UPI
Card
```

Don't immediately build:

```text
UPI
Card
Wallet
Net Banking
Crypto
International Payment
...
```

if those features aren't required.

Build what the current requirements need.

```text
Requirement
     ↓
Implement required functionality
     ↓
Future requirement comes
     ↓
Extend the design
```

---

## 3. DRY — Don't Repeat Yourself

> **Avoid duplicating the same logic in multiple places.**

### ❌ Bad

```java
class UPIPayment {

    void validateAmount() {
        // validation
    }

    void pay() {
        // payment
    }
}

class CardPayment {

    void validateAmount() {
        // same validation
    }

    void pay() {
        // payment
    }
}
```

The same validation logic is repeated.

### ✅ Better

```java
class PaymentValidator {

    void validateAmount(double amount) {
        // common validation
    }
}
```

Both payment methods can reuse it.

### Important

**DRY doesn't mean "never repeat a line of code."**

It means avoid duplicating **business logic / knowledge** unnecessarily.

---

# 4. What is a Design Pattern?

A **Design Pattern** is a **reusable solution to a commonly occurring software design problem**.

It is **not ready-made code**.

Think of it as a **proven design approach**.

### Payment example

Suppose Paytm supports:

```text
UPI
Card
Wallet
Net Banking
```

We need to create different payment objects dynamically.

Instead of putting object-creation logic everywhere, we may use a **Factory Pattern**.

```text
PaymentService
      ↓
 PaymentFactory
      ↓
 ┌────┼─────┬──────┐
 UPI  Card  Wallet  NetBanking
```

The pattern tells us **how to structure the solution**.

---

# 5. Three Main Categories of Design Patterns

Design patterns are commonly divided into **three categories**:

```text
Design Patterns
      │
      ├── Creational
      │
      ├── Structural
      │
      └── Behavioral
```

---

# 6. Creational Design Patterns

**Focus:** How objects are **created**.

They help control and simplify object creation.

### Common Creational Patterns

```text
Creational
│
├── Singleton
├── Factory
├── Abstract Factory
├── Builder
└── Prototype
```

### Payment example

Suppose we need different payment objects:

```text
PaymentFactory
      ↓
 ┌────┼─────┐
UPI  Card  Wallet
```

**Factory Pattern** helps create the appropriate object.

### Swiggy example

Creating different types of notifications:

```text
NotificationFactory
        ↓
 ┌──────┼────────┐
SMS    Email     Push
```

---

# 7. Structural Design Patterns

**Focus:** How classes and objects are **combined/connected** to form larger structures.

### Common Structural Patterns

```text
Structural
│
├── Adapter
├── Decorator
├── Facade
├── Proxy
├── Composite
├── Bridge
└── Flyweight
```

### Payment example — Adapter

Suppose your payment system expects:

```text
PaymentGateway
```

But an external bank provides:

```text
BankPaymentAPI
```

Their interfaces don't match.

An **Adapter** can connect them:

```text
PaymentService
      ↓
   Adapter
      ↓
BankPaymentAPI
```

The adapter converts one interface into the format your system expects.

---

# 8. Behavioral Design Patterns

**Focus:** How objects **communicate and behave**.

### Common Behavioral Patterns

```text
Behavioral
│
├── Strategy
├── Observer
├── Command
├── State
├── Template Method
├── Chain of Responsibility
├── Iterator
└── Mediator
```

### Payment example — Strategy

Suppose payment can happen through:

```text
UPI
Card
Wallet
```

We can select the payment strategy dynamically:

```text
PaymentService
      ↓
 PaymentStrategy
      ↓
 ┌────┼──────┐
UPI  Card   Wallet
```

The payment behavior can change without changing the main payment service.

### Swiggy example — Strategy

Delivery fee calculation:

```text
DeliveryFeeStrategy
       ↓
 ┌─────┼──────────┐
Normal  PeakHour  Rain
```

Different strategies calculate the delivery fee differently.

---

# Quick Revision

| Category | Main Focus | Examples |
|---|---|---|
| **Creational** | Object creation | Factory, Singleton, Builder |
| **Structural** | Object/class structure | Adapter, Decorator, Facade |
| **Behavioral** | Object behavior/communication | Strategy, Observer, State |

### Easy way to remember

```text
CREATIONAL  → How to CREATE objects?
STRUCTURAL  → How to CONNECT objects?
BEHAVIORAL  → How should objects BEHAVE/COMMUNICATE?
```

These three categories will become important when you start learning individual design patterns in LLD.