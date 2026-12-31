# Day 2 — Part 2: UML Class Diagram

**UML (Unified Modeling Language)** is a standard way to visually represent classes, their properties, methods, and relationships.

### 1. IS-A → Inheritance

**UML:**

```text
A ─────────▷ B
```

Meaning:

```text
A IS-A B
```

Example:

```text
UPIPayment ───────▷ Payment
```

```java
class UPIPayment extends Payment {
}
```

**Relationship:** Inheritance

---

### 2. HAS-A → Aggregation

**UML:**

```text
A ◇──────── B
```

The **hollow diamond is on A's side**.

Meaning:

```text
A HAS-A B
```

B can exist independently.

**Swiggy example:**

```text
Restaurant ◇──────── DeliveryPartner
```

```text
Restaurant HAS-A DeliveryPartner
```

The delivery partner can exist without that restaurant.

**Relationship:** Aggregation

---

### 3. HAS-A → Composition

**UML:**

```text
A ◆──────── B
```

The **filled diamond is on A's side**.

Meaning:

```text
A HAS-A B
```

B is a **part of A** and cannot meaningfully exist independently.

**Swiggy example:**

```text
Order ◆──────── OrderItem
```

```text
Order HAS-A OrderItem
```

`OrderItem` belongs to that particular order.

**Relationship:** Composition

---

### 4. Association — Bidirectional

**UML:**

```text
A ───────── B
```

Meaning both objects can know/call each other.

```text
Customer ───────── Order
```

```text
Customer → Order
Order → Customer
```

**Example:**

A customer can access their order, and an order can access its customer.

**Relationship:** Bidirectional Association.

---

### 5. Association — Unidirectional

**UML:**

```text
A ─────────→ B
```

A knows/calls B, but B does not know A.

**Payment example:**

```text
Order ─────────→ Payment
```

```text
Order → Payment
Payment ✕→ Order
```

`Order` can access `Payment`, but `Payment` doesn't need to access `Order`.

**Relationship:** Unidirectional Association.

---

### 6. Implements

**UML:**

```text
A - - - - - -▷ B
```

Dashed line + hollow triangle.

Meaning:

```text
A implements B
```

**Payment example:**

```text
UPIPayment - - - - - -▷ Payment
```

```java
class UPIPayment implements Payment {
}
```

---

# 7. UML Access Modifiers

Inside a UML class:

| Symbol | Meaning |
|---|---|
| `+` | `public` |
| `-` | `private` |
| `#` | `protected` |
| `~` | package/default |

**Important:** The symbol for `protected` is **`#`**, not `*`.

Example:

```text
Payment
-------------------------
- amount : double
# paymentId : String
+ pay() : void
```

Equivalent Java:

```java
class Payment {

    private double amount;

    protected String paymentId;

    public void pay() {
    }
}
```

---

# 8. Static

A **static attribute/method is underlined** in UML.

```text
-------------------------
__paymentCount : int__
__getCount() : int__
```

The underline means **static**.

Java:

```java
class Payment {

    private static int paymentCount;

    public static int getCount() {
        return paymentCount;
    }
}
```

---

## UML Quick Revision

```text
A ─────────▷ B       IS-A
                      Inheritance

A ◇──────── B        HAS-A
                      Aggregation

A ◆──────── B        HAS-A
                      Composition

A ───────── B        Association
                      Bidirectional

A ─────────→ B       Association
                      Unidirectional

A - - - - - -▷ B     Implements
```

### Symbols

```text
+  public
-  private
#  protected
~  default/package
underline  static
```

**Most important point:** In UML, the **diamond is placed on the owner/container side**, and the **triangle points toward the parent/interface**.