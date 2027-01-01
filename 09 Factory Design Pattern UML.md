Yes — for your **Day 3 Factory Design Pattern notes**, add UML like this:

## Factory Design Pattern — UML

### 1. Simple Factory

```text
                 ┌──────────────────┐
                 │ PaymentFactory   │
                 ├──────────────────┤
                 │ +createPayment()│
                 └────────┬─────────┘
                          │ creates
              ┌───────────┼───────────┐
              ▼           ▼           ▼
        UPIPayment   CardPayment  WalletPayment
              ▲           ▲           ▲
              └───────────┴───────────┘
                       implements
                          │
                     ┌────┴────┐
                     │ Payment │
                     └─────────┘
```

**Idea:** One factory creates different payment objects.

---

### 2. Factory Method

```text
              ┌─────────────────────┐
              │  PaymentProcessor   │
              ├─────────────────────┤
              │ #createPayment()    │
              │ +processPayment()   │
              └──────────▲──────────┘
                         │ extends
                 ┌───────┴────────┐
                 │                │
                 ▼                ▼
        ┌────────────────┐ ┌────────────────┐
        │ UPIProcessor   │ │ CardProcessor  │
        ├────────────────┤ ├────────────────┤
        │createPayment() │ │createPayment() │
        └───────┬────────┘ └───────┬────────┘
                │ creates           │ creates
                ▼                   ▼
          UPIPayment          CardPayment
```

**Idea:** The **subclass decides which object to create**.

---

### 3. Abstract Factory

```text
                 ┌─────────────────────┐
                 │   PaymentFactory    │
                 ├─────────────────────┤
                 │ +createPayment()    │
                 │ +createRefund()     │
                 └──────────▲──────────┘
                            │
                 ┌──────────┴──────────┐
                 │                     │
                 ▼                     ▼
        ┌────────────────┐    ┌─────────────────┐
        │ PaytmFactory   │    │ RazorpayFactory │
        └───────┬────────┘    └────────┬────────┘
                │                      │
        ┌───────┴──────┐       ┌───────┴────────┐
        ▼              ▼       ▼                ▼
 PaytmPayment   PaytmRefund  RazorpayPayment  RazorpayRefund
```

**Idea:** Creates a **family of related objects**.

### One-line difference

```text
Simple Factory   → One factory creates objects
Factory Method   → Subclasses create objects
Abstract Factory → Factory creates related object families
```