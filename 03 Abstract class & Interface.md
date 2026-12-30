## Day 1 — Part 3: Abstract Class & Interface

Both are mainly used for **abstraction** and are very important in LLD.

---

# 1. Abstract Class

An **abstract class** is a class that cannot be directly instantiated.

It can contain:

- Abstract methods
- Concrete methods
- Variables
- Constructors

### Payment Service Example

```java
abstract class Payment {

    protected double amount;

    Payment(double amount) {
        this.amount = amount;
    }

    // Abstract method
    abstract void pay();

    // Concrete method
    void showAmount() {
        System.out.println("Amount: " + amount);
    }
}
```

Child classes provide the implementation:

```java
class UPIPayment extends Payment {

    UPIPayment(double amount) {
        super(amount);
    }

    @Override
    void pay() {
        System.out.println("Paying through UPI");
    }
}
```

Usage:

```java
Payment payment = new UPIPayment(500);

payment.pay();
payment.showAmount();
```

### Why use it?

When different classes have **common state and common behavior**, but some behavior must be implemented differently.

```text
Payment
 ├── common amount
 ├── common showAmount()
 │
 └── abstract pay()
       ├── UPIPayment
       ├── CardPayment
       └── WalletPayment
```

---

# 2. Interface

An **interface** defines a contract that implementing classes must follow.

Example:

```java
interface Payment {

    void pay(double amount);
}
```

Different payment methods implement it:

```java
class UPIPayment implements Payment {

    @Override
    public void pay(double amount) {
        System.out.println("UPI Payment");
    }
}
```

```java
class CardPayment implements Payment {

    @Override
    public void pay(double amount) {
        System.out.println("Card Payment");
    }
}
```

Usage:

```java
Payment payment = new UPIPayment();

payment.pay(500);
```

The caller only knows:

```text
Payment
   ↓
pay()
```

It doesn't need to know how UPI actually processes the payment.

---

# 3. Abstract Class vs Interface

| Abstract Class | Interface |
|---|---|
| `abstract class` | `interface` |
| Can have instance variables | Mainly defines contract |
| Can have constructor | No constructor |
| Can have abstract + concrete methods | Can have abstract + default/static methods |
| Class can extend only one class | Class can implement multiple interfaces |
| Useful for shared state/behavior | Useful for common capability/contract |

### LLD Example

**Abstract class:**

```text
Payment
   ↓
UPIPayment
CardPayment
WalletPayment
```

Use when these payment types share **common state/logic**.

**Interface:**

```text
Payment
   ↑
 ┌─┼─────────────┐
UPI  Card      Wallet
```

Use when you mainly want to define a **common contract**.

---

### Important LLD Rule

A common design approach is:

```java
interface Payment {

    void pay(double amount);
}
```

Then:

```java
class UPIPayment implements Payment { }
class CardPayment implements Payment { }
class WalletPayment implements Payment { }
```

This gives **polymorphism + loose coupling + extensibility**, which are very important in LLD.