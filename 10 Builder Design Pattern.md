# Day 4 — Part 1: Builder Design Pattern

## 1. What is Builder Design Pattern?

**Builder Pattern** is a **Creational Design Pattern** used to construct **complex objects step-by-step**.

It is useful when an object has **many optional parameters**.

### Swiggy Example

Suppose we create an `Order`:

```text id="l1i3qk"
Order
├── orderId       → required
├── customer      → required
├── restaurant    → required
├── address       → optional
├── coupon        → optional
├── instructions  → optional
├── tip           → optional
└── payment       → optional
```

Using a constructor with everything becomes difficult:

```java
new Order(id, customer, restaurant, address, coupon,
          instructions, tip, payment);
```

Builder solves this problem.

---

# 2. Basic Structure

Builder Pattern generally contains:

```text id="w7x8ds"
             Client
                │
                ▼
             Builder
                │
        builds step-by-step
                │
                ▼
              Order
```

---

# 3. Directory / Structure

A typical project structure can look like:

```text id="v4n5qk"
order/
│
├── Order.java
├── OrderBuilder.java
└── OrderService.java
```

If using the **Director** concept:

```text id="z3k6pm"
order/
│
├── Order.java
├── OrderBuilder.java
├── OrderDirector.java
└── OrderService.java
```

---

# 4. Product

The **Product** is the complex object that we want to create.

```java id="c8t2qm"
class Order {

    private String orderId;
    private String customer;
    private String restaurant;
    private String address;
    private String coupon;
    private double tip;

    public Order(
        String orderId,
        String customer,
        String restaurant,
        String address,
        String coupon,
        double tip
    ) {
        this.orderId = orderId;
        this.customer = customer;
        this.restaurant = restaurant;
        this.address = address;
        this.coupon = coupon;
        this.tip = tip;
    }
}
```

---

# 5. Builder

The **Builder** provides methods to construct the object step-by-step.

```java id="r5e4zy"
class OrderBuilder {

    private String orderId;
    private String customer;
    private String restaurant;
    private String address;
    private String coupon;
    private double tip;

    public OrderBuilder setOrderId(String orderId) {
        this.orderId = orderId;
        return this;
    }

    public OrderBuilder setCustomer(String customer) {
        this.customer = customer;
        return this;
    }

    public OrderBuilder setRestaurant(String restaurant) {
        this.restaurant = restaurant;
        return this;
    }

    public OrderBuilder setAddress(String address) {
        this.address = address;
        return this;
    }

    public OrderBuilder setCoupon(String coupon) {
        this.coupon = coupon;
        return this;
    }

    public OrderBuilder setTip(double tip) {
        this.tip = tip;
        return this;
    }

    public Order build() {
        return new Order(
            orderId,
            customer,
            restaurant,
            address,
            coupon,
            tip
        );
    }
}
```

---

# 6. How to Use Builder

```java id="h4g8tc"
Order order = new OrderBuilder()
        .setOrderId("ORD101")
        .setCustomer("Vasudeva")
        .setRestaurant("Pizza House")
        .setAddress("Hyderabad")
        .setCoupon("SWIGGY50")
        .setTip(50)
        .build();
```

Notice that we can choose which optional fields to provide.

```text id="n4p2xq"
OrderBuilder
    ↓
setOrderId()
    ↓
setCustomer()
    ↓
setRestaurant()
    ↓
setAddress()
    ↓
setCoupon()
    ↓
setTip()
    ↓
build()
    ↓
Order
```

---

# 7. Why `return this`?

Example:

```java id="7p4m2x"
public OrderBuilder setTip(double tip) {
    this.tip = tip;
    return this;
}
```

`return this` allows **method chaining**:

```java id="7yk3hv"
builder
    .setCustomer(...)
    .setRestaurant(...)
    .setAddress(...)
    .setTip(...);
```

Without `return this`, we would need separate statements.

---

# 8. Director

A **Director** is an optional component.

Its responsibility is to define a **specific construction process** using the Builder.

### Example

Suppose Swiggy has:

```text id="8r1m0f"
Normal Order
Premium Order
Scheduled Order
```

Director can define standard construction procedures.

```java id="8cx6e4"
class OrderDirector {

    public Order createNormalOrder(
            OrderBuilder builder) {

        return builder
                .setOrderId("ORD101")
                .setCustomer("Customer")
                .setRestaurant("Restaurant")
                .setAddress("Hyderabad")
                .build();
    }
}
```

Usage:

```java id="2k9q5x"
OrderBuilder builder = new OrderBuilder();

OrderDirector director = new OrderDirector();

Order order = director.createNormalOrder(builder);
```

### Important

**Builder** → knows **how to construct** the object.

**Director** → knows **the sequence/recipe for constructing** a particular type of object.

**Client** → decides what object/construction it needs.

---

# 9. Builder with Interface / Abstract Builder

Builder can also be designed using an **interface or abstract class**, especially when different builders follow the same construction contract.

### Interface

```java id="x7p4bz"
interface OrderBuilder {

    OrderBuilder setCustomer(String customer);

    OrderBuilder setRestaurant(String restaurant);

    OrderBuilder setAddress(String address);

    Order build();
}
```

Concrete builder:

```java id="j2n8vc"
class SwiggyOrderBuilder implements OrderBuilder {

    // implementation
}
```

Another implementation could be:

```java id="m6q1za"
class ScheduledOrderBuilder implements OrderBuilder {

    // implementation
}
```

This is useful when we have **different ways of building related products**.

---

# 10. Builder UML

### Standard Builder Pattern

```text id="t8y3qw"
                 ┌─────────────┐
                 │   Client    │
                 └──────┬──────┘
                        │
                        ▼
              ┌──────────────────┐
              │     Builder      │
              ├──────────────────┤
              │ +setCustomer()   │
              │ +setRestaurant() │
              │ +setAddress()    │
              │ +build()         │
              └────────┬─────────┘
                       │ creates
                       ▼
                ┌─────────────┐
                │    Order    │
                └─────────────┘
```

### With Director

```text id="f1z6mt"
                 ┌─────────────┐
                 │   Client    │
                 └──────┬──────┘
                        │
                        ▼
                ┌──────────────┐
                │   Director   │
                └──────┬───────┘
                       │ uses
                       ▼
                ┌──────────────┐
                │    Builder   │
                └──────┬───────┘
                       │
                     build()
                       │
                       ▼
                ┌──────────────┐
                │    Order     │
                └──────────────┘
```

### With Interface

```text id="w2k7pn"
                 ┌────────────────┐
                 │ OrderBuilder   │
                 │  <<interface>> │
                 └───────△────────┘
                         │
              ┌──────────┴──────────┐
              │                     │
              │ implements          │ implements
              ▼                     ▼
   ┌──────────────────┐   ┌────────────────────┐
   │ SwiggyOrderBuilder│   │ ScheduledOrderBuilder│
   └─────────┬────────┘   └──────────┬─────────┘
             │                       │
             └───────────┬───────────┘
                         ▼
                    ┌─────────┐
                    │  Order  │
                    └─────────┘
```

---

# 11. When Should We Use Builder?

Use Builder when:

- Object has **many parameters**
- Many parameters are **optional**
- Constructor becomes difficult to read
- You want **step-by-step construction**
- You want to avoid **constructor telescoping**
- You want immutable objects with controlled construction

### Payment Example

A payment transaction could have:

```text id="m7q2wx"
PaymentTransaction
├── transactionId
├── amount
├── currency
├── customer
├── paymentMethod
├── coupon
├── callbackUrl
├── metadata
└── description
```

Instead of:

```java
new PaymentTransaction(
    id, amount, currency, customer,
    paymentMethod, coupon, callbackUrl,
    metadata, description
);
```

Builder makes it much clearer:

```java
PaymentTransaction transaction =
    new PaymentTransactionBuilder()
        .setTransactionId("TXN101")
        .setAmount(500)
        .setCurrency("INR")
        .setCustomer("User1")
        .setPaymentMethod("UPI")
        .setCoupon("PAY50")
        .build();
```

---

# 12. Why Use Builder?

```text id="8k0z5s"
Many parameters
      ↓
Constructor becomes confusing
      ↓
Builder
      ↓
Step-by-step construction
      ↓
Readable + Maintainable code
```

### Key difference

**Factory Pattern:**

> **Which object should I create?**

**Builder Pattern:**

> **How should I construct this object?**

```text id="q9w2ac"
Factory  → Object selection / creation
Builder  → Object construction / configuration
```

This distinction is very important for LLD interviews.