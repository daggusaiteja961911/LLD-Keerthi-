## DAY 4 — PART 3: SINGLETON DESIGN PATTERN

### 1. What is Singleton?

**Singleton** is a **Creational Design Pattern**.

It ensures that:

- Only **one object/instance** of a class is created.
- That same instance is reused whenever needed.
- Provides a **global access point** to that instance.

**Core idea:**

> One class → One object → Reuse the same object

---

### 2. Why Singleton?

Suppose an application needs only one shared object:

- Configuration Manager
- Logger
- Cache Manager
- Database Connection Manager
- Payment Configuration Manager

Creating multiple objects would be unnecessary.

---

## 3. Basic Singleton Structure

```java
class Singleton {

    // 1. Static instance
    private static Singleton instance;

    // 2. Private constructor
    private Singleton() {
    }

    // 3. Static getter
    public static Singleton getInstance() {

        if (instance == null) {
            instance = new Singleton();
        }

        return instance;
    }
}
```

### Important Parts

#### 1. Private Constructor

```java
private Singleton() {
}
```

Prevents other classes from doing:

```java
Singleton obj = new Singleton();
```

So the class controls object creation.

---

#### 2. Static Instance

```java
private static Singleton instance;
```

Stores the **single object** of the class.

`static` means it belongs to the class rather than individual objects.

---

#### 3. Static Getter

```java
public static Singleton getInstance()
```

Provides the only access point to obtain the object.

---

#### 4. Object Creation

```java
if (instance == null) {
    instance = new Singleton();
}
```

The object is created only when it is needed.

This is called **Lazy Initialization**.

---

## 4. How It Works

```java
Singleton obj1 = Singleton.getInstance();

Singleton obj2 = Singleton.getInstance();
```

First call:

```text
instance == null
      ↓
create Singleton object
      ↓
return object
```

Second call:

```text
instance != null
      ↓
return existing object
```

Therefore:

```java
obj1 == obj2
```

is:

```text
true
```

---

## 5. Real-World Example — Payment Configuration

Suppose a payment system has one common configuration manager.

```java
class PaymentConfig {

    private static PaymentConfig instance;

    private PaymentConfig() {
    }

    public static PaymentConfig getInstance() {

        if (instance == null) {
            instance = new PaymentConfig();
        }

        return instance;
    }

    public void showConfig() {
        System.out.println("Payment configuration");
    }
}
```

Usage:

```java
PaymentConfig config1 = PaymentConfig.getInstance();
PaymentConfig config2 = PaymentConfig.getInstance();
```

Both refer to the **same PaymentConfig object**.

---

## 6. Eager Initialization

Instead of creating the object when needed:

```java
private static Singleton instance =
        new Singleton();
```

Example:

```java
class Singleton {

    private static Singleton instance = new Singleton();

    private Singleton() {
    }

    public static Singleton getInstance() {
        return instance;
    }
}
```

Here the object is created when the class is loaded.

### Lazy vs Eager

| Lazy | Eager |
|---|---|
| Created when needed | Created during class loading |
| Saves initial resource usage | Simple |
| Needs thread-safety consideration | Naturally thread-safe initialization |

---

## 7. Singleton and Multithreading

The basic lazy version can have a problem when **multiple threads** call `getInstance()` simultaneously.

Two threads could both see:

```java
instance == null
```

and potentially create two objects.

So in multithreaded applications, Singleton must be designed carefully.

---

## 8. Synchronized Version

```java
public static synchronized Singleton getInstance() {

    if (instance == null) {
        instance = new Singleton();
    }

    return instance;
}
```

This makes the method thread-safe, but synchronization can add overhead.

---

## 9. Double-Checked Locking

A commonly used approach:

```java
class Singleton {

    private static volatile Singleton instance;

    private Singleton() {
    }

    public static Singleton getInstance() {

        if (instance == null) {

            synchronized (Singleton.class) {

                if (instance == null) {
                    instance = new Singleton();
                }
            }
        }

        return instance;
    }
}
```

### Why `volatile`?

It ensures proper **visibility** of the instance between threads and prevents certain instruction-reordering problems.

---

## 10. Singleton Using Enum

Java also provides a very simple Singleton approach:

```java
enum Singleton {

    INSTANCE;

    public void doSomething() {
        System.out.println("Working...");
    }
}
```

Usage:

```java
Singleton.INSTANCE.doSomething();
```

Enum Singleton provides strong protection against common issues such as serialization and reflection.

---

## 11. Singleton UML

```text
┌─────────────────────────┐
│       Singleton         │
├─────────────────────────┤
│ - instance : Singleton  │
├─────────────────────────┤
│ - Singleton()           │
│ + getInstance()         │
└────────────┬────────────┘
             │
             │ creates/returns
             ▼
       Single Object
```

`-` → private  
`+` → public

---

## 12. When to Use Singleton?

Use Singleton when the application genuinely needs **one shared instance**, such as:

- Configuration Manager
- Logger
- Cache Manager
- Shared application settings
- Certain resource managers

### Important

Don't use Singleton everywhere just because it is convenient.

It can introduce **global state** and make testing harder.

---

### Singleton vs Factory vs Builder vs Prototype

| Pattern | Main Purpose |
|---|---|
| **Factory** | Decide which object to create |
| **Builder** | Construct a complex object step-by-step |
| **Prototype** | Create object by copying an existing object |
| **Singleton** | Ensure only one instance exists |

**Memory:**

> Factory → Which object?  
> Builder → How to build?  
> Prototype → Copy existing object  
> Singleton → Only one object