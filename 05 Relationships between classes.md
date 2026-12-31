# Day 2 — Part 1: Relationships Between Classes

In LLD, classes need to **communicate and relate to each other**. The most important relationships are **IS-A** and **HAS-A**.

---

## 1. IS-A Relationship

**IS-A = Inheritance relationship.**

It means one class is a specialized type of another class.

### Payment Example

```text
Payment
   ↑
   ├── UPIPayment
   ├── CardPayment
   └── WalletPayment
```

```java
class Payment {
    void pay() {
        System.out.println("Payment");
    }
}

class UPIPayment extends Payment {
    // UPI-specific logic
}
```

Here:

```text
UPIPayment IS-A Payment
CardPayment IS-A Payment
WalletPayment IS-A Payment
```

In Java, **IS-A is generally represented using `extends` or `implements`.**

### Swiggy Example

```text
User
 ↑
 ├── Customer
 └── DeliveryPartner
```

A `Customer` **IS-A** `User`.

---

# 2. HAS-A Relationship

**HAS-A = One class contains or uses another class.**

It is generally achieved through **composition or aggregation**.

### Swiggy Example

An `Order` has a `Payment`.

```java
class Order {

    private Payment payment;
}
```

```text
Order
  │
  └── HAS-A → Payment
```

An order also has:

```text
Order
 ├── Customer
 ├── Restaurant
 ├── Payment
 └── Delivery
```

These are **HAS-A relationships**.

---

# 3. Aggregation

**Aggregation = Weak HAS-A relationship.**

The contained object can **exist independently** of the container.

### Swiggy Example

Consider:

```text
Restaurant
    ↓
DeliveryPartner
```

A restaurant may have a delivery partner assigned to it, but the delivery partner can exist even if that restaurant is removed.

```java
class Restaurant {

    private DeliveryPartner deliveryPartner;

    Restaurant(DeliveryPartner deliveryPartner) {
        this.deliveryPartner = deliveryPartner;
    }
}
```

```text
Restaurant ───────→ DeliveryPartner
       Aggregation
```

Both have independent lifecycles.

```text
Restaurant exists independently
DeliveryPartner exists independently
```

---

# 4. Composition

**Composition = Strong HAS-A relationship.**

The contained object's lifecycle is strongly dependent on the owner.

### Swiggy Example

Consider an `Order` and its `OrderItem`.

```text
Order
 ├── OrderItem
 ├── OrderItem
 └── OrderItem
```

If the order is permanently removed, its order items don't have an independent meaning outside that order.

```java
class Order {

    private List<OrderItem> items;

    Order() {
        items = new ArrayList<>();

        items.add(new OrderItem("Pizza"));
        items.add(new OrderItem("Burger"));
    }
}
```

```text
Order
 │
 ├── OrderItem
 ├── OrderItem
 └── OrderItem
      ↑
  Composition
```

The `Order` **owns** its `OrderItem`s.

---

# 5. Aggregation vs Composition

| Aggregation | Composition |
|---|---|
| Weak HAS-A | Strong HAS-A |
| Objects can exist independently | Child depends on parent |
| No strong ownership | Strong ownership |
| Independent lifecycle | Dependent lifecycle |
| Example: Restaurant → DeliveryPartner | Example: Order → OrderItem |

### Easy way to remember

```text
Aggregation:
Restaurant ─────→ DeliveryPartner
                   ↑
             Can exist alone


Composition:
Order ───────────→ OrderItem
                    ↑
              Belongs to Order
```

---

# 6. IS-A vs HAS-A

| IS-A | HAS-A |
|---|---|
| Inheritance | Composition/Aggregation |
| `extends` / `implements` | Object reference |
| Represents specialization | Represents association/ownership |
| `UPIPayment IS-A Payment` | `Order HAS-A Payment` |

### LLD Design Rule

Prefer **HAS-A (composition)** over inheritance when inheritance is not genuinely required.

For example, instead of:

```text
Order extends Payment ❌
```

Use:

```text
Order HAS-A Payment ✅
```

because an order **uses a payment**, but an order is **not a type of payment**.