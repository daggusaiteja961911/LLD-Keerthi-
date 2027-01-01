# Day 4 — Part 2: Prototype Design Pattern

## 1. What is Prototype Pattern?

**Prototype** is a **Creational Design Pattern**.

It creates a new object by **copying an existing object (prototype)** instead of creating the object from scratch.

```text
Existing Object
      ↓
    clone()
      ↓
New Object
```

---

## 2. Why Prototype?

Suppose Swiggy has a complex `Order` object:

```text
Order
├── Customer
├── Restaurant
├── Address
├── Items
├── Payment
├── Delivery details
└── Other configuration
```

Creating every order from scratch may require many operations.

Instead:

```text
Existing Order
      ↓
     Clone
      ↓
New Order
```

Then modify only the required fields.

---

# 3. Basic Java Example

Java provides the `Cloneable` mechanism, but in LLD it is often better to define your own `clone()`/copy method.

```java
class Order {

    String restaurant;
    String address;
    double amount;

    Order(String restaurant, String address, double amount) {
        this.restaurant = restaurant;
        this.address = address;
        this.amount = amount;
    }

    Order cloneOrder() {
        return new Order(
            restaurant,
            address,
            amount
        );
    }
}
```

Usage:

```java
Order original =
    new Order("Pizza House", "Hyderabad", 500);

Order copy = original.cloneOrder();

copy.amount = 700;
```

Now:

```text
original → ₹500
copy     → ₹700
```

They are two different objects.

---

# 4. Prototype Interface

A cleaner design is to define a prototype contract.

```java
interface Prototype<T> {

    T clone();
}
```

Implementation:

```java
class Order implements Prototype<Order> {

    String restaurant;
    String address;
    double amount;

    Order(String restaurant, String address, double amount) {
        this.restaurant = restaurant;
        this.address = address;
        this.amount = amount;
    }

    @Override
    public Order clone() {

        return new Order(
            restaurant,
            address,
            amount
        );
    }
}
```

Usage:

```java
Order order1 =
    new Order("Pizza House", "Hyderabad", 500);

Order order2 = order1.clone();
```

---

# 5. Prototype Registry

A **Prototype Registry** stores already-created prototypes and allows clients to clone them.

### Swiggy Example

Suppose Swiggy has predefined order templates:

```text
Order Registry
│
├── NORMAL_ORDER
├── PREMIUM_ORDER
└── BULK_ORDER
```

```java
class OrderRegistry {

    private Map<String, Order> orders = new HashMap<>();

    public void register(String key, Order order) {
        orders.put(key, order);
    }

    public Order create(String key) {
        return orders.get(key).clone();
    }
}
```

Usage:

```java
OrderRegistry registry = new OrderRegistry();

registry.register(
    "NORMAL",
    new Order("Pizza House", "Hyderabad", 500)
);

Order newOrder = registry.create("NORMAL");
```

The registry returns a **clone**, not the original object.

---

# 6. Prototype UML

### Basic Prototype

```text
                 ┌────────────────────┐
                 │     Prototype      │
                 │    <<interface>>   │
                 ├────────────────────┤
                 │ +clone()           │
                 └─────────△──────────┘
                           │
                           │ implements
                           │
                  ┌────────┴─────────┐
                  │      Order       │
                  ├──────────────────┤
                  │ restaurant       │
                  │ address          │
                  │ amount           │
                  ├──────────────────┤
                  │ +clone()         │
                  └──────────────────┘
                           │
                         clone
                           ↓
                    New Order Object
```

### With Registry

```text
                   ┌────────────────┐
                   │ OrderRegistry  │
                   ├────────────────┤
                   │ +register()    │
                   │ +create()      │
                   └───────┬────────┘
                           │
                     clone()
                           │
                           ▼
                    ┌────────────┐
                    │   Order    │
                    │ Prototype  │
                    └────────────┘
```

---

# 7. Shallow Copy

**Shallow copy** copies the object's fields, but referenced objects are still shared.

Example:

```text
Order A
 ├── amount = 500
 └── Customer ─────┐
                    │
Order B             │
 ├── amount = 500  │
 └── Customer ─────┘
```

Both orders point to the **same Customer object**.

```java
Order copy = original.clone();
```

If the object contains references, those references may be shared.

---

# 8. Deep Copy

**Deep copy** creates copies of the referenced objects as well.

```text
Order A
 └── Customer A

Order B
 └── Customer B
```

Now changing Customer B doesn't affect Customer A.

Example:

```java
class Customer {

    String name;

    Customer(String name) {
        this.name = name;
    }

    Customer cloneCustomer() {
        return new Customer(name);
    }
}
```

```java
class Order {

    Customer customer;

    Order(Customer customer) {
        this.customer = customer;
    }

    Order cloneOrder() {
        return new Order(
            customer.cloneCustomer()
        );
    }
}
```

---

# 9. Prototype vs Factory

Both are **Creational Patterns**, but they solve different problems.

| Factory | Prototype |
|---|---|
| Creates a new object based on type | Copies an existing object |
| Uses creation logic | Uses cloning/copying |
| `createPayment("UPI")` | `existingOrder.clone()` |
| Useful when type selection matters | Useful when object creation is expensive/complex |

### Easy Memory

```text
Factory
"What type of object should I create?"

Prototype
"I already have a similar object.
Let me copy it."
```

---

# 10. When to Use Prototype?

Use Prototype when:

- Object creation is **expensive**
- Object has **many configurations**
- Creating from scratch is complicated
- Many objects are similar
- You need a **preconfigured template**
- You want to avoid repeating complex initialization

### Payment Example

Suppose a payment transaction contains many configurations:

```text
PaymentTransaction
├── Customer
├── Currency
├── Payment Gateway
├── Tax configuration
├── Retry configuration
├── Metadata
└── Security configuration
```

Instead of rebuilding everything:

```text
Configured Transaction
        ↓
      clone()
        ↓
New Transaction
        ↓
Change amount / customer / transactionId
```

---

## Prototype in One Picture

```text
              Existing Object
                    │
                    │ clone()
                    ▼
              ┌─────────────┐
              │ New Object  │
              └─────────────┘

        Same initial configuration
                 ↓
        Modify required fields
```

**Core idea:**

> **Prototype creates objects by copying an existing object rather than constructing everything from scratch.**