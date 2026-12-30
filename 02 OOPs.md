## Day 1 — Part 2: OOPs

### 1. OOP — Way of Designing

**OOP (Object-Oriented Programming)** is a way of designing software using **objects and classes**.

Instead of putting all logic in one place, we divide the system into objects, where each object has:

- **Data** → properties/state
- **Behavior** → methods

**Payment Service example:**

```text
Payment
 ├── paymentId
 ├── amount
 ├── status
 └── makePayment()
```

```text
UPIPayment
 ├── upiId
 └── pay()
```

OOP helps us build systems that are **maintainable, extensible, and modular**.

---

# 2. Encapsulation

**Encapsulation = Keeping data and the methods that operate on that data together, while restricting direct access to the data.**

Usually achieved using:

- `private` variables
- `public` methods

### Payment example

```java
class Payment {

    private double amount;

    public void setAmount(double amount) {
        if (amount > 0) {
            this.amount = amount;
        }
    }

    public double getAmount() {
        return amount;
    }
}
```

Here `amount` cannot be directly changed from outside.

```text
Payment
 ├── private amount
 ├── setAmount()
 └── getAmount()
```

This protects the object's data.

---

# 3. Abstraction

**Abstraction = Showing only the necessary details and hiding the internal implementation.**

### Payment example

When using UPI:

```text
User
 ↓
pay()
 ↓
Payment Service
 ↓
Bank
 ↓
UPI Network
```

The user only needs:

```java
payment.pay();
```

They don't need to know the internal process of:

- Bank verification
- UPI processing
- Transaction validation
- Database updates

### Java example

```java
interface Payment {

    void pay(double amount);
}
```

Implementation:

```java
class UPIPayment implements Payment {

    public void pay(double amount) {
        // UPI payment logic
    }
}
```

The interface exposes **what to do**, while the implementation handles **how to do it**.

---

# 4. Inheritance

**Inheritance = One class acquiring properties and behavior of another class.**

### Swiggy example

```text
             User
               |
        ┌──────┴──────┐
        ↓             ↓
   Customer       DeliveryPartner
```

```java
class User {

    String name;

    void login() {
        System.out.println("Login");
    }
}

class Customer extends User {

    void placeOrder() {
        System.out.println("Place Order");
    }
}
```

`Customer` gets `name` and `login()` from `User`.

### Payment example

```text
Payment
   |
   ├── UPIPayment
   ├── CardPayment
   └── WalletPayment
```

Inheritance represents an **IS-A relationship**.

```text
UPIPayment IS-A Payment
CardPayment IS-A Payment
```

---

# 5. Polymorphism

**Polymorphism = Same method/interface, different behavior.**

There are two major types in Java.

---

## A. Compile-Time Polymorphism

Also called **Method Overloading**.

Same method name but **different parameters**.

```java
class PaymentService {

    void pay(double amount) {
        System.out.println("Payment");
    }

    void pay(double amount, String upiId) {
        System.out.println("UPI Payment");
    }

    void pay(double amount, String cardNumber, String cvv) {
        System.out.println("Card Payment");
    }
}
```

The compiler decides which method to call.

```text
Same method name
       ↓
Different parameters
       ↓
Compile-time polymorphism
```

---

## B. Runtime Polymorphism

Also called **Method Overriding**.

A parent reference can point to different child objects.

```java
class Payment {

    void pay() {
        System.out.println("Payment");
    }
}

class UPIPayment extends Payment {

    @Override
    void pay() {
        System.out.println("UPI Payment");
    }
}

class CardPayment extends Payment {

    @Override
    void pay() {
        System.out.println("Card Payment");
    }
}
```

```java
Payment payment;

payment = new UPIPayment();
payment.pay();       // UPI Payment

payment = new CardPayment();
payment.pay();       // Card Payment
```

The actual object determines which `pay()` executes **at runtime**.

This is very important in LLD.

---

# 6. Access Modifiers

Access modifiers control **who can access a class member**.

| Modifier | Same Class | Same Package | Child Class | Anywhere |
|---|---:|---:|---:|---:|
| `private` | ✅ | ❌ | ❌* | ❌ |
| default | ✅ | ✅ | ✅** | ❌ |
| `protected` | ✅ | ✅ | ✅ | ❌ |
| `public` | ✅ | ✅ | ✅ | ✅ |

### `private`

Accessible only inside the same class.

```java
class Payment {

    private double amount;
}
```

Used mainly for **encapsulation**.

---

### `protected`

Accessible:

- Inside the same class
- Same package
- Child classes

```java
class Payment {

    protected double amount;
}
```

Useful when child classes need access to parent functionality/data.

---

### `public`

Accessible from anywhere.

```java
class Payment {

    public void pay() {
        // payment logic
    }
}
```

Used when functionality needs to be exposed to other classes.

---

### Important LLD Connection

These OOP concepts are not just theory. They are the **building blocks of LLD**:

```text
OOP
 │
 ├── Encapsulation
 ├── Abstraction
 ├── Inheritance
 ├── Polymorphism
 └── Access Control
          ↓
     Better Classes
          ↓
     Better LLD
          ↓
 Maintainable + Extensible + Modular Systems
```