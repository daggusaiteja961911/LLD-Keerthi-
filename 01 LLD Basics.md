### Day 1 — Part 1: LLD Basics

#### 1. Maintainable
Code should be **easy to understand, modify, debug, and fix** without breaking existing functionality.

**Payment Service example:**
- Today: UPI payment
- Tomorrow: Add Credit Card payment
- Good design → add the new payment method without changing a lot of existing code.

---

#### 2. Extensible
The system should be **easy to add new features** in the future.

**Payment Service example:**

Initially:
```text
Payment
 ├── UPI
 └── Credit Card
```

Later:
```text
Payment
 ├── UPI
 ├── Credit Card
 ├── Wallet
 └── Net Banking
```

A good LLD allows these new payment methods to be added with minimal changes.

---

#### 3. Modular
Break a large system into **small, independent modules**, where each module has a specific responsibility.

**Swiggy example:**
```text
Swiggy
 ├── User Module
 ├── Restaurant Module
 ├── Order Module
 ├── Payment Module
 ├── Delivery Module
 └── Notification Module
```

Each module handles its own responsibility instead of putting everything into one large class.

---

### 4. LLD vs HLD

| LLD | HLD |
|---|---|
| Low-Level Design | High-Level Design |
| Focuses on classes and objects | Focuses on system architecture |
| Interfaces | Services |
| Methods | APIs |
| Inheritance | Microservices |
| Design patterns | Databases |
| Relationships between classes | Load balancers |
| Detailed implementation design | Overall system structure |

**Example — Swiggy**

**HLD:**
```text
User
 ↓
API Gateway
 ↓
Order Service
 ↓
Payment Service
 ↓
Restaurant Service
```

**LLD — Payment Service:**
```text
Payment
   ↓
PaymentMethod
   ├── UPI
   ├── Card
   └── Wallet
```

**Simple way to remember:**

> **HLD = What components does the system need and how do they communicate?**  
> **LLD = How do we design the classes/objects inside those components?**