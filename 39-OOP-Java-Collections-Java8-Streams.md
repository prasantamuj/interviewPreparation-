# 39. OOP Concepts, Java Collections Framework & Java 8 Streams

*A single reference covering: (Part 1) core OOP concepts explained with real-life analogies and minimal code in Java, Python, and TypeScript; (Part 2) the Java Collections Framework overview; (Part 3) Collections Framework interview Q&A with runnable examples and explicit input/output in all three languages; (Part 4) Java 8 features — lambdas, functional interfaces, method references — and the Stream API.*

---

# Part 1 — OOP Concepts (with Real-Life Examples)

## 1. What is a Class and an Object?

**Real-life analogy:** A **class** is a blueprint — like an architect's house design/floor plan. An **object** is an actual house built from that blueprint. You can build many different houses (objects) from the same floor plan (class), each with its own address and paint color (its own state), but all following the same structural design.

**Java:**
```java
class Car {
    String color;
    Car(String color) { this.color = color; }
    String drive() { return color + " car is driving"; }
}
public class Main {
    public static void main(String[] args) {
        Car myCar = new Car("Red");
        System.out.println(myCar.drive());
    }
}
```
**Input:** `new Car("Red")`
**Expected Output:** `Red car is driving`

**Python:**
```python
class Car:
    def __init__(self, color):
        self.color = color
    def drive(self):
        return f"{self.color} car is driving"

my_car = Car("Red")
print(my_car.drive())
```
**Input:** `Car("Red")`
**Expected Output:** `Red car is driving`

**TypeScript:**
```typescript
class Car {
    constructor(public color: string) {}
    drive(): string { return `${this.color} car is driving`; }
}
const myCar = new Car("Red");
console.log(myCar.drive());
```
**Input:** `new Car("Red")`
**Expected Output:** `Red car is driving`

---

## 2. Encapsulation

**Real-life analogy:** A bank ATM. You can deposit/withdraw money through the ATM's buttons (public methods), but you can never directly reach into the vault and change the account balance by hand (private data) — the internal state is protected and only modified through controlled, validated operations.

**Java:**
```java
class BankAccount {
    private double balance; // hidden, can't be accessed directly from outside
    BankAccount(double initial) { this.balance = initial; }
    void deposit(double amount) { if (amount > 0) balance += amount; }
    boolean withdraw(double amount) {
        if (amount > 0 && amount <= balance) { balance -= amount; return true; }
        return false;
    }
    double getBalance() { return balance; }
}
// Usage
BankAccount acc = new BankAccount(100);
acc.deposit(50);
acc.withdraw(30);
System.out.println(acc.getBalance());
```
**Input:** start with 100, deposit 50, withdraw 30.
**Expected Output:** `120.0`

**Python:**
```python
class BankAccount:
    def __init__(self, initial):
        self.__balance = initial  # name-mangled, effectively private
    def deposit(self, amount):
        if amount > 0:
            self.__balance += amount
    def withdraw(self, amount):
        if 0 < amount <= self.__balance:
            self.__balance -= amount
            return True
        return False
    def get_balance(self):
        return self.__balance

acc = BankAccount(100)
acc.deposit(50)
acc.withdraw(30)
print(acc.get_balance())
```
**Input:** start with 100, deposit 50, withdraw 30.
**Expected Output:** `120`

**TypeScript:**
```typescript
class BankAccount {
    #balance: number; // true private field
    constructor(initial: number) { this.#balance = initial; }
    deposit(amount: number) { if (amount > 0) this.#balance += amount; }
    withdraw(amount: number): boolean {
        if (amount > 0 && amount <= this.#balance) { this.#balance -= amount; return true; }
        return false;
    }
    getBalance(): number { return this.#balance; }
}
const acc = new BankAccount(100);
acc.deposit(50);
acc.withdraw(30);
console.log(acc.getBalance());
```
**Input:** start with 100, deposit 50, withdraw 30.
**Expected Output:** `120`

---

## 3. Inheritance

**Real-life analogy:** A child inherits general traits from a parent (eye color, last name) but can also have their own unique traits. In code, a `SavingsAccount` "is-a" `BankAccount` — it inherits deposit/withdraw behavior but adds its own interest-calculation behavior on top.

**Java:**
```java
class Animal {
    String name;
    Animal(String name) { this.name = name; }
    String makeSound() { return name + " makes a sound"; }
}
class Dog extends Animal {
    Dog(String name) { super(name); }
    String bark() { return name + " barks: Woof!"; }
}
// Usage
Dog d = new Dog("Rex");
System.out.println(d.makeSound()); // inherited method
System.out.println(d.bark());      // own method
```
**Input:** `new Dog("Rex")`
**Expected Output:**
```
Rex makes a sound
Rex barks: Woof!
```

**Python:**
```python
class Animal:
    def __init__(self, name):
        self.name = name
    def make_sound(self):
        return f"{self.name} makes a sound"

class Dog(Animal):
    def bark(self):
        return f"{self.name} barks: Woof!"

d = Dog("Rex")
print(d.make_sound())
print(d.bark())
```
**Input:** `Dog("Rex")`
**Expected Output:**
```
Rex makes a sound
Rex barks: Woof!
```

**TypeScript:**
```typescript
class Animal {
    constructor(public name: string) {}
    makeSound(): string { return `${this.name} makes a sound`; }
}
class Dog extends Animal {
    bark(): string { return `${this.name} barks: Woof!`; }
}
const d = new Dog("Rex");
console.log(d.makeSound());
console.log(d.bark());
```
**Input:** `new Dog("Rex")`
**Expected Output:**
```
Rex makes a sound
Rex barks: Woof!
```

---

## 4. Polymorphism — Compile-Time (Method Overloading)

**Real-life analogy:** A single word "cut" means different things depending on context — "cut paper" (scissors), "cut hair" (clippers), "cut a cake" (knife). Same method name, different tool/behavior chosen based on what's passed in — decided at compile time based on the argument types/count.

**Java:**
```java
class Calculator {
    int add(int a, int b) { return a + b; }
    double add(double a, double b) { return a + b; }
    int add(int a, int b, int c) { return a + b + c; }
}
// Usage
Calculator calc = new Calculator();
System.out.println(calc.add(2, 3));
System.out.println(calc.add(2.5, 3.5));
System.out.println(calc.add(1, 2, 3));
```
**Input:** `add(2,3)`, `add(2.5,3.5)`, `add(1,2,3)`
**Expected Output:**
```
5
6.0
6
```
**Note:** Python and TypeScript don't support true method overloading by argument type (Python — only one method definition survives per name; TypeScript — supports overload *signatures* but a single implementation body). The idiomatic equivalent is default/optional parameters or manual type checking:

**Python (equivalent via default/variable arguments):**
```python
class Calculator:
    def add(self, a, b, c=None):
        return a + b + c if c is not None else a + b

calc = Calculator()
print(calc.add(2, 3))
print(calc.add(1, 2, 3))
```
**Input:** `add(2,3)`, `add(1,2,3)`
**Expected Output:**
```
5
6
```

**TypeScript (equivalent via overload signatures + one implementation):**
```typescript
class Calculator {
    add(a: number, b: number): number;
    add(a: number, b: number, c: number): number;
    add(a: number, b: number, c?: number): number {
        return c !== undefined ? a + b + c : a + b;
    }
}
const calc = new Calculator();
console.log(calc.add(2, 3));
console.log(calc.add(1, 2, 3));
```
**Input:** `add(2,3)`, `add(1,2,3)`
**Expected Output:**
```
5
6
```

---

## 5. Polymorphism — Runtime (Method Overriding)

**Real-life analogy:** Different animals respond differently to the same instruction "make a sound" — a dog barks, a cat meows — the *specific* behavior is decided at the moment the animal is asked, based on which actual animal it is, not what type of reference is holding it.

**Java:**
```java
class Shape {
    double area() { return 0; }
}
class Circle extends Shape {
    double radius;
    Circle(double r) { this.radius = r; }
    @Override double area() { return Math.PI * radius * radius; }
}
class Square extends Shape {
    double side;
    Square(double s) { this.side = s; }
    @Override double area() { return side * side; }
}
// Usage
Shape[] shapes = { new Circle(2), new Square(3) };
for (Shape s : shapes) System.out.println(s.area());
```
**Input:** `Circle(2)`, `Square(3)`
**Expected Output:**
```
12.566370614359172
9.0
```

**Python:**
```python
class Shape:
    def area(self):
        return 0

class Circle(Shape):
    def __init__(self, radius):
        self.radius = radius
    def area(self):
        return 3.14159265358979 * self.radius ** 2

class Square(Shape):
    def __init__(self, side):
        self.side = side
    def area(self):
        return self.side ** 2

shapes = [Circle(2), Square(3)]
for s in shapes:
    print(s.area())
```
**Input:** `Circle(2)`, `Square(3)`
**Expected Output:**
```
12.56637061435916
9
```

**TypeScript:**
```typescript
abstract class Shape {
    abstract area(): number;
}
class Circle extends Shape {
    constructor(private radius: number) { super(); }
    area(): number { return Math.PI * this.radius ** 2; }
}
class Square extends Shape {
    constructor(private side: number) { super(); }
    area(): number { return this.side ** 2; }
}
const shapes: Shape[] = [new Circle(2), new Square(3)];
shapes.forEach(s => console.log(s.area()));
```
**Input:** `Circle(2)`, `Square(3)`
**Expected Output:**
```
12.566370614359172
9
```

---

## 6. Abstraction — Abstract Class

**Real-life analogy:** A "vehicle" concept is abstract — you never actually drive "a vehicle," you drive a *specific* car or motorcycle. An abstract class defines a common template (every vehicle must have a `start()` behavior) but can't be instantiated on its own, and leaves some details to be filled in by concrete subclasses.

**Java:**
```java
abstract class Vehicle {
    abstract String start();          // must be implemented by subclasses
    String describe() { return "This vehicle: " + start(); } // shared, concrete behavior
}
class Motorcycle extends Vehicle {
    @Override String start() { return "kick-starts the engine"; }
}
// Usage
Vehicle v = new Motorcycle();
System.out.println(v.describe());
```
**Input:** `new Motorcycle()`
**Expected Output:** `This vehicle: kick-starts the engine`

**Python (via `abc` module):**
```python
from abc import ABC, abstractmethod

class Vehicle(ABC):
    @abstractmethod
    def start(self): pass
    def describe(self):
        return f"This vehicle: {self.start()}"

class Motorcycle(Vehicle):
    def start(self):
        return "kick-starts the engine"

v = Motorcycle()
print(v.describe())
```
**Input:** `Motorcycle()`
**Expected Output:** `This vehicle: kick-starts the engine`

**TypeScript:**
```typescript
abstract class Vehicle {
    abstract start(): string;
    describe(): string { return `This vehicle: ${this.start()}`; }
}
class Motorcycle extends Vehicle {
    start(): string { return "kick-starts the engine"; }
}
const v = new Motorcycle();
console.log(v.describe());
```
**Input:** `new Motorcycle()`
**Expected Output:** `This vehicle: kick-starts the engine`

---

## 7. Abstraction — Interface

**Real-life analogy:** A power socket standard — any appliance that implements the "plug shape" contract (interface) can be plugged in, regardless of whether it's a lamp, a fridge, or a laptop charger internally. The interface only guarantees *what* can be done (plug in and draw power), not *how* each appliance uses that power internally.

**Java:**
```java
interface Payable {
    double calculatePay();
}
class Employee implements Payable {
    double hours, rate;
    Employee(double hours, double rate) { this.hours = hours; this.rate = rate; }
    public double calculatePay() { return hours * rate; }
}
// Usage
Payable p = new Employee(40, 25);
System.out.println(p.calculatePay());
```
**Input:** `Employee(40, 25)`
**Expected Output:** `1000.0`

**Python (duck-typing / Protocol style):**
```python
from typing import Protocol

class Payable(Protocol):
    def calculate_pay(self) -> float: ...

class Employee:
    def __init__(self, hours, rate):
        self.hours, self.rate = hours, rate
    def calculate_pay(self):
        return self.hours * self.rate

p: Payable = Employee(40, 25)
print(p.calculate_pay())
```
**Input:** `Employee(40, 25)`
**Expected Output:** `1000`

**TypeScript:**
```typescript
interface Payable {
    calculatePay(): number;
}
class Employee implements Payable {
    constructor(private hours: number, private rate: number) {}
    calculatePay(): number { return this.hours * this.rate; }
}
const p: Payable = new Employee(40, 25);
console.log(p.calculatePay());
```
**Input:** `new Employee(40, 25)`
**Expected Output:** `1000`

**Interview note — Abstract class vs Interface (Java):** An abstract class can have constructors, instance fields, and a mix of abstract + concrete methods; a class can extend only **one** abstract class (single inheritance). An interface (Java 8+) can have `default`/`static` methods too, but no instance state (constructor/fields) — and a class can implement **multiple** interfaces, which is how Java achieves multiple-inheritance-like behavior for *behavior contracts* without the "diamond problem" ambiguity full multiple inheritance would cause for state.

---

## 8. Association, Aggregation & Composition (bonus — object relationships)

**Real-life analogy:**
- **Association** — two independent objects that just know about/use each other (a `Teacher` and a `Student` — related, but neither owns the other's lifecycle).
- **Aggregation** ("has-a", weak ownership) — a `Department` has `Professor`s, but a professor can exist and move to another department independently; the department doesn't "own" the professor's existence.
- **Composition** ("has-a", strong ownership) — a `House` has `Room`s; if the house is destroyed, the rooms cease to exist too — the parts can't meaningfully exist without the whole.

**Java (Composition example):**
```java
class Engine {
    String start() { return "Engine starting..."; }
}
class Car {
    private final Engine engine = new Engine(); // Car OWNS its Engine — composition
    String drive() { return engine.start() + " Car is moving."; }
}
// Usage
System.out.println(new Car().drive());
```
**Input:** `new Car().drive()`
**Expected Output:** `Engine starting... Car is moving.`

**Python:**
```python
class Engine:
    def start(self):
        return "Engine starting..."

class Car:
    def __init__(self):
        self.engine = Engine()  # Car owns its Engine
    def drive(self):
        return f"{self.engine.start()} Car is moving."

print(Car().drive())
```
**Expected Output:** `Engine starting... Car is moving.`

**TypeScript:**
```typescript
class Engine {
    start(): string { return "Engine starting..."; }
}
class Car {
    private engine = new Engine(); // Car owns its Engine
    drive(): string { return `${this.engine.start()} Car is moving.`; }
}
console.log(new Car().drive());
```
**Expected Output:** `Engine starting... Car is moving.`

---

# Part 2 — Java Collections Framework Overview

## Hierarchy

```
                         Iterable
                             │
                        Collection
            ┌────────────────┼────────────────┐
          List              Set              Queue
           │                 │                 │
   ArrayList, LinkedList,  HashSet,        PriorityQueue,
   Vector, Stack          LinkedHashSet,   ArrayDeque,
                          TreeSet          LinkedList

                            Map  (separate hierarchy — not a Collection)
                             │
          HashMap, LinkedHashMap, TreeMap, Hashtable, ConcurrentHashMap
```
`Map` is deliberately **not** part of the `Collection` interface hierarchy (it deals in key-value pairs, not single elements), though it's still considered part of the Collections *Framework* as a whole.

## Core Interfaces & Their Purpose

- **`Collection`** — root interface: add/remove/size/iterate over a group of objects.
- **`List`** — ordered, allows duplicates, indexed access (`get(i)`).
- **`Set`** — no duplicates; `HashSet` (no order guarantee, O(1) average ops), `LinkedHashSet` (insertion order), `TreeSet` (sorted order, backed by a Red-Black tree).
- **`Queue`/`Deque`** — FIFO processing (`Queue`) or double-ended (`Deque`); `PriorityQueue` orders elements by natural ordering/comparator rather than insertion order.
- **`Map`** — key→value pairs, unique keys; `HashMap` (no order), `LinkedHashMap` (insertion order), `TreeMap` (sorted by key).

## Key Implementation Characteristics

| Class | Ordering | Duplicates | Null allowed | Thread-safe | Typical use |
|---|---|---|---|---|---|
| `ArrayList` | Insertion order | Yes | Yes | No | Fast random access, frequent reads |
| `LinkedList` | Insertion order | Yes | Yes | No | Frequent insert/delete at ends, used as `Deque`/`Queue` too |
| `Vector` | Insertion order | Yes | Yes | Yes (synchronized) | Legacy; rarely used in new code |
| `HashSet` | No guarantee | No | One `null` | No | Fast uniqueness checks |
| `LinkedHashSet` | Insertion order | No | One `null` | No | Uniqueness + predictable iteration order |
| `TreeSet` | Sorted | No | No | No | Uniqueness + always-sorted iteration |
| `HashMap` | No guarantee | Keys unique | One `null` key | No | General-purpose key-value store |
| `LinkedHashMap` | Insertion order | Keys unique | One `null` key | No | Key-value store + predictable order (also usable as an LRU cache base) |
| `TreeMap` | Sorted by key | Keys unique | No `null` key | No | Sorted key-value store, range queries |
| `Hashtable` | No guarantee | Keys unique | No nulls at all | Yes (synchronized) | Legacy; superseded by `ConcurrentHashMap` |
| `ConcurrentHashMap` | No guarantee | Keys unique | No nulls | Yes (fine-grained locking) | Concurrent access without full-map locking |

## Iterator vs ListIterator

- **`Iterator`** — forward-only traversal, works on any `Collection` (`hasNext()`, `next()`, `remove()`).
- **`ListIterator`** — extends `Iterator`, works only on `List`s, adds backward traversal (`hasPrevious()`, `previous()`), index access, and in-place `set()`/`add()` during iteration.

## Comparable vs Comparator

- **`Comparable`** — the class itself defines its *natural* ordering by implementing `compareTo()` (e.g. a `Person` class sorting naturally by age). Only **one** natural ordering per class.
- **`Comparator`** — an external, separate object defining *a* particular ordering via `compare()`, passed to a sort method — lets you sort the same class multiple different ways (by name, by age, by salary) without modifying the class itself, and lets you sort classes you don't own/can't modify.

## Fail-Fast vs Fail-Safe Iterators

- **Fail-fast** (`ArrayList`, `HashMap`, most standard collections) — throws `ConcurrentModificationException` if the collection is structurally modified while iterating (except via the iterator's own `remove()`), detected via an internal `modCount` check — a safety mechanism catching a real bug (mutating a collection while iterating it) rather than allowing silently undefined behavior.
- **Fail-safe** (`CopyOnWriteArrayList`, `ConcurrentHashMap`'s iterator) — iterates over a snapshot/clone (or tolerates concurrent structural changes without throwing), trading a small memory/consistency cost (the iteration may not reflect very-latest concurrent changes) for safe concurrent use without exceptions.

---

# Part 3 — Collections Framework Interview Q&A

*Python and TypeScript don't have a 1:1 "Collections Framework" — the equivalent examples below use their closest native structures (`list`/`dict`/`set` in Python; `Array`/`Map`/`Set` in TypeScript) to demonstrate the same behavior/operation, noting where a concept is Java-specific.*

### Q1. What is the difference between ArrayList and LinkedList?

**Answer:** `ArrayList` is backed by a resizable array — O(1) random access (`get(i)`), but O(n) insertion/deletion in the middle (elements must shift). `LinkedList` is a doubly-linked list — O(1) insertion/deletion at a known node (including both ends, making it usable as a `Deque`), but O(n) random access (must walk the list). Rule of thumb: use `ArrayList` by default (most access patterns are read-heavy); use `LinkedList` specifically when you need frequent insert/delete at the ends or mid-list via an iterator.

**Java:**
```java
List<Integer> arrayList = new ArrayList<>(List.of(1, 2, 3));
arrayList.add(1, 99);   // insert at index 1 — O(n) shift
System.out.println(arrayList);

LinkedList<Integer> linkedList = new LinkedList<>(List.of(1, 2, 3));
linkedList.addFirst(0); // O(1)
System.out.println(linkedList);
```
**Input:** insert `99` at index 1 into `[1,2,3]`; add `0` to front of `[1,2,3]`.
**Expected Output:**
```
[1, 99, 2, 3]
[0, 1, 2, 3]
```

**Python (list — dynamic array; `collections.deque` — doubly-linked-list-like):**
```python
array_list = [1, 2, 3]
array_list.insert(1, 99)
print(array_list)

from collections import deque
linked_list = deque([1, 2, 3])
linked_list.appendleft(0)
print(list(linked_list))
```
**Expected Output:**
```
[1, 99, 2, 3]
[0, 1, 2, 3]
```

**TypeScript:**
```typescript
const arrayList = [1, 2, 3];
arrayList.splice(1, 0, 99);
console.log(arrayList);

// TS/JS has no built-in linked-list type; array unshift() approximates addFirst (O(n) in JS, unlike true O(1) LinkedList)
const linkedList = [1, 2, 3];
linkedList.unshift(0);
console.log(linkedList);
```
**Expected Output:**
```
[ 1, 99, 2, 3 ]
[ 0, 1, 2, 3 ]
```

---

### Q2. How does HashMap work internally?

**Answer:** A `HashMap` stores entries in an array of "buckets." For a given key, `hashCode()` is called and passed through an internal spreading function to compute a bucket index. The entry is placed in that bucket; if another key hashes to the *same* bucket (a collision), entries are chained (a linked list, or — since Java 8 — a balanced red-black tree if a bucket grows beyond a threshold of 8 entries, to keep worst-case lookup O(log n) instead of O(n)). Looking up a key re-computes its hash, jumps to the bucket, then uses `equals()` to find the exact matching key within that bucket. When the map's load factor (default 0.75 — i.e. 75% full) is exceeded, the internal array is resized (typically doubled) and all entries are rehashed — an O(n) operation that's why default-capacity guessing matters for performance-sensitive code.

**Java:**
```java
Map<String, Integer> map = new HashMap<>();
map.put("apple", 1);
map.put("banana", 2);
System.out.println(map.get("apple"));
System.out.println(map.containsKey("banana"));
```
**Input:** put `apple→1`, `banana→2`; get `apple`.
**Expected Output:**
```
1
true
```

**Python (dict — also hash-table backed internally):**
```python
m = {}
m["apple"] = 1
m["banana"] = 2
print(m["apple"])
print("banana" in m)
```
**Expected Output:**
```
1
True
```

**TypeScript:**
```typescript
const m = new Map<string, number>();
m.set("apple", 1);
m.set("banana", 2);
console.log(m.get("apple"));
console.log(m.has("banana"));
```
**Expected Output:**
```
1
true
```

---

### Q3. What is the contract between `equals()` and `hashCode()`, and why does violating it break HashMap/HashSet?

**Answer:** The contract: **if two objects are equal according to `equals()`, they must return the same `hashCode()`.** (The reverse isn't required — two unequal objects *can* share a hash code, a "collision," which is allowed and handled via chaining, Q2.) If you override `equals()` without also overriding `hashCode()` consistently, two "equal" objects can land in *different* buckets — a `HashSet`/`HashMap` would then treat them as distinct entries even though your own `equals()` says they're the same, silently breaking uniqueness/lookup.

**Java:**
```java
class Point {
    int x, y;
    Point(int x, int y) { this.x = x; this.y = y; }
    @Override public boolean equals(Object o) {
        if (!(o instanceof Point p)) return false;
        return x == p.x && y == p.y;
    }
    @Override public int hashCode() { return Objects.hash(x, y); }
}
// Usage
Set<Point> points = new HashSet<>();
points.add(new Point(1, 2));
points.add(new Point(1, 2)); // "equal" point — should NOT be added again
System.out.println(points.size());
```
**Input:** add `Point(1,2)` twice.
**Expected Output:** `1`

**Python (`__eq__` and `__hash__` — the same contract applies):**
```python
class Point:
    def __init__(self, x, y):
        self.x, self.y = x, y
    def __eq__(self, other):
        return isinstance(other, Point) and self.x == other.x and self.y == other.y
    def __hash__(self):
        return hash((self.x, self.y))

points = set()
points.add(Point(1, 2))
points.add(Point(1, 2))
print(len(points))
```
**Expected Output:** `1`

**TypeScript (no native operator overload — Sets use reference equality for objects by default, so value-equality requires a serialized key workaround):**
```typescript
class Point {
    constructor(public x: number, public y: number) {}
    key(): string { return `${this.x},${this.y}`; } // manual "hashCode" equivalent
}
const seen = new Set<string>();
const points: Point[] = [];
for (const p of [new Point(1, 2), new Point(1, 2)]) {
    if (!seen.has(p.key())) { seen.add(p.key()); points.push(p); }
}
console.log(points.length);
```
**Expected Output:** `1`
**Note:** this TS example makes explicit what Java's `equals()`/`hashCode()` does implicitly — JavaScript/TypeScript's native `Set` has no concept of custom value-equality for objects, so a manual "key" function is the idiomatic workaround.

---

### Q4. HashSet vs LinkedHashSet vs TreeSet — what's the ordering difference?

**Answer:** `HashSet` gives no ordering guarantee at all (fastest, O(1) average operations). `LinkedHashSet` preserves **insertion order** (a doubly-linked list threaded through the hash table). `TreeSet` keeps elements in **sorted order** at all times (backed by a red-black tree, O(log n) operations), using `Comparable`/`Comparator` (Part 2).

**Java:**
```java
Set<Integer> hashSet = new HashSet<>(List.of(5, 1, 3));
Set<Integer> linkedHashSet = new LinkedHashSet<>(List.of(5, 1, 3));
Set<Integer> treeSet = new TreeSet<>(List.of(5, 1, 3));
System.out.println(linkedHashSet); // insertion order
System.out.println(treeSet);       // sorted order
```
**Input:** insert `5, 1, 3` in that order.
**Expected Output:**
```
[5, 1, 3]
[1, 3, 5]
```

**Python (dict/set is insertion-ordered since 3.7 for dict; use `sorted()` for TreeSet-like behavior):**
```python
linked_like = dict.fromkeys([5, 1, 3])  # dict preserves insertion order
tree_like = sorted({5, 1, 3})
print(list(linked_like.keys()))
print(tree_like)
```
**Expected Output:**
```
[5, 1, 3]
[1, 3, 5]
```

**TypeScript (`Set` preserves insertion order natively; sort manually for TreeSet-like behavior):**
```typescript
const linkedLike = new Set([5, 1, 3]);
const treeLike = [...new Set([5, 1, 3])].sort((a, b) => a - b);
console.log([...linkedLike]);
console.log(treeLike);
```
**Expected Output:**
```
[ 5, 1, 3 ]
[ 1, 3, 5 ]
```

---

### Q5. What is the difference between Comparable and Comparator? Show sorting a list both ways.

**Answer:** Covered conceptually in Part 2. `Comparable.compareTo()` is implemented *inside* the class for its one natural ordering; `Comparator.compare()` is a separate object passed to a sort call, allowing multiple orderings without touching the class.

**Java:**
```java
class Person implements Comparable<Person> {
    String name; int age;
    Person(String name, int age) { this.name = name; this.age = age; }
    public int compareTo(Person other) { return this.age - other.age; } // natural order: by age
    public String toString() { return name + "(" + age + ")"; }
}
// Usage
List<Person> people = new ArrayList<>(List.of(new Person("Bob", 30), new Person("Ana", 25)));
Collections.sort(people); // uses Comparable (by age)
System.out.println(people);
people.sort(Comparator.comparing(p -> p.name)); // uses Comparator (by name)
System.out.println(people);
```
**Input:** `[Bob(30), Ana(25)]`
**Expected Output:**
```
[Ana(25), Bob(30)]
[Ana(25), Bob(30)]
```

**Python (sort with `key=`, the idiomatic Comparator equivalent):**
```python
people = [("Bob", 30), ("Ana", 25)]
by_age = sorted(people, key=lambda p: p[1])
by_name = sorted(people, key=lambda p: p[0])
print(by_age)
print(by_name)
```
**Expected Output:**
```
[('Ana', 25), ('Bob', 30)]
[('Ana', 25), ('Bob', 30)]
```

**TypeScript:**
```typescript
const people = [{ name: "Bob", age: 30 }, { name: "Ana", age: 25 }];
const byAge = [...people].sort((a, b) => a.age - b.age);
const byName = [...people].sort((a, b) => a.name.localeCompare(b.name));
console.log(byAge);
console.log(byName);
```
**Expected Output:**
```
[ { name: 'Ana', age: 25 }, { name: 'Bob', age: 30 } ]
[ { name: 'Ana', age: 25 }, { name: 'Bob', age: 30 } ]
```

---

### Q6. What is the difference between fail-fast and fail-safe iterators? Demonstrate a ConcurrentModificationException.

**Answer:** Explained in Part 2. Demonstrating the failure:

**Java:**
```java
List<Integer> list = new ArrayList<>(List.of(1, 2, 3));
try {
    for (Integer i : list) {
        if (i == 2) list.remove(i); // structural modification during iteration — fail-fast
    }
} catch (ConcurrentModificationException e) {
    System.out.println("Caught: ConcurrentModificationException");
}

// Correct way — use the iterator's own remove()
Iterator<Integer> it = list.iterator();
while (it.hasNext()) {
    if (it.next() == 2) it.remove(); // safe
}
System.out.println(list);
```
**Expected Output:**
```
Caught: ConcurrentModificationException
[1, 3]
```
**Python/TypeScript note:** neither language has an equivalent checked exception — Python raises `RuntimeError: dictionary changed size during iteration` for `dict`/`set` (but `list` iteration during mutation silently produces *wrong* results, e.g. skipped elements, rather than an exception); TypeScript/JS's `Array`/`Map`/`Set` iteration during mutation is similarly not exception-safe and can silently skip/duplicate elements — the safe pattern in both is the same as Java's fix: iterate over a copy, or build a new filtered collection instead of mutating in place.
```python
lst = [1, 2, 3]
lst = [i for i in lst if i != 2]  # build a new list instead of mutating during iteration
print(lst)
```
**Expected Output:** `[1, 3]`
```typescript
let arr = [1, 2, 3];
arr = arr.filter(i => i !== 2); // build a new array instead of mutating during iteration
console.log(arr);
```
**Expected Output:** `[ 1, 3 ]`

---

### Q7. HashMap vs TreeMap vs LinkedHashMap — when would you choose each?

**Answer:** `HashMap` — default choice, fastest average-case O(1) operations, no ordering needed. `LinkedHashMap` — need predictable iteration order (insertion order, or access order for a simple LRU cache via its `accessOrder` constructor flag). `TreeMap` — need keys always sorted, or need range queries (`headMap()`, `tailMap()`, `firstKey()`).

**Java:**
```java
Map<String, Integer> treeMap = new TreeMap<>();
treeMap.put("banana", 2);
treeMap.put("apple", 1);
treeMap.put("cherry", 3);
System.out.println(treeMap); // always sorted by key
```
**Input:** insert `banana, apple, cherry` in that order.
**Expected Output:** `{apple=1, banana=2, cherry=3}`

**Python (regular dict is insertion-ordered like LinkedHashMap; sort manually for TreeMap-like behavior):**
```python
d = {"banana": 2, "apple": 1, "cherry": 3}
tree_like = dict(sorted(d.items()))
print(tree_like)
```
**Expected Output:** `{'apple': 1, 'banana': 2, 'cherry': 3}`

**TypeScript (`Map` is insertion-ordered like LinkedHashMap; sort manually for TreeMap-like behavior):**
```typescript
const m = new Map([["banana", 2], ["apple", 1], ["cherry", 3]]);
const treeLike = new Map([...m.entries()].sort((a, b) => a[0].localeCompare(b[0])));
console.log(Object.fromEntries(treeLike));
```
**Expected Output:** `{ apple: 1, banana: 2, cherry: 3 }`

---

### Q8. What is a PriorityQueue and how does it order elements?

**Answer:** A `Queue` implementation backed by a binary heap — elements are dequeued in priority order (smallest first by default, via natural ordering/`Comparable`, or via a supplied `Comparator`), not insertion order. `poll()`/`offer()` are O(log n); `peek()` (view the highest-priority element) is O(1).

**Java:**
```java
PriorityQueue<Integer> pq = new PriorityQueue<>();
pq.addAll(List.of(5, 1, 3, 2));
while (!pq.isEmpty()) System.out.print(pq.poll() + " ");
```
**Input:** insert `5, 1, 3, 2`.
**Expected Output:** `1 2 3 5 `

**Python (`heapq` — a min-heap built on a plain list):**
```python
import heapq

pq = [5, 1, 3, 2]
heapq.heapify(pq)
while pq:
    print(heapq.heappop(pq), end=" ")
```
**Expected Output:** `1 2 3 5 `

**TypeScript (no built-in priority queue — sort-based approximation for small inputs):**
```typescript
const pq = [5, 1, 3, 2].sort((a, b) => a - b);
while (pq.length) console.log(pq.shift());
```
**Expected Output (one per line):**
```
1
2
3
5
```
**Note:** `.sort()` + `.shift()` is O(n log n) upfront and O(n) per removal — fine for small/interview-scale inputs, but a real production TypeScript priority queue needs a proper binary-heap implementation (or a library like `tinyqueue`) to match `PriorityQueue`'s O(log n) per-operation guarantee.

---

### Q9. What is the difference between `Iterator` and `ListIterator`? Demonstrate reverse traversal.

**Answer:** Covered in Part 2. `ListIterator` allows backward traversal — something a plain `Iterator` cannot do.

**Java:**
```java
List<String> list = new ArrayList<>(List.of("a", "b", "c"));
ListIterator<String> it = list.listIterator(list.size()); // start at the end
while (it.hasPrevious()) System.out.print(it.previous() + " ");
```
**Expected Output:** `c b a `

**Python:**
```python
lst = ["a", "b", "c"]
for item in reversed(lst):
    print(item, end=" ")
```
**Expected Output:** `c b a `

**TypeScript:**
```typescript
const list = ["a", "b", "c"];
for (let i = list.length - 1; i >= 0; i--) process.stdout.write(list[i] + " ");
```
**Expected Output:** `c b a `

---

### Q10. How do you make a collection unmodifiable/read-only?

**Answer:** Wrap it — the wrapper throws `UnsupportedOperationException` on any mutation attempt, protecting the original data from accidental modification by code that only needs to read it (a defensive-programming pattern, especially useful when returning an internal collection from a method).

**Java:**
```java
List<Integer> mutable = new ArrayList<>(List.of(1, 2, 3));
List<Integer> readOnly = Collections.unmodifiableList(mutable);
try {
    readOnly.add(4);
} catch (UnsupportedOperationException e) {
    System.out.println("Caught: UnsupportedOperationException");
}
// Java 9+ shorthand for a genuinely immutable list:
List<Integer> immutable = List.of(1, 2, 3);
```
**Expected Output:** `Caught: UnsupportedOperationException`

**Python (tuples are immutable; lists have no built-in read-only wrapper):**
```python
mutable = [1, 2, 3]
read_only = tuple(mutable)  # tuples can't be appended to
try:
    read_only + (4,)  # this creates a NEW tuple, doesn't mutate — true mutation attempt below
    read_only.append(4)  # AttributeError: 'tuple' object has no attribute 'append'
except AttributeError as e:
    print("Caught: AttributeError -", e)
```
**Expected Output:** `Caught: AttributeError - 'tuple' object has no attribute 'append'`

**TypeScript:**
```typescript
const mutable = [1, 2, 3];
const readOnly: readonly number[] = Object.freeze([...mutable]);
try {
    (readOnly as number[]).push(4);
} catch (e) {
    console.log("Caught:", (e as Error).message);
}
```
**Expected Output:** `Caught: Cannot add property 3, object is not extensible`

---

# Part 4 — Java 8 Features & Stream API

## 1. Lambda Expressions

**Answer:** A lambda is a concise, anonymous function — Java's answer to passing behavior as a value without writing a full anonymous inner class. Syntax: `(parameters) -> expression` or `(parameters) -> { statements }`.

**Java (before vs after Java 8):**
```java
// Before Java 8 — anonymous inner class
Comparator<String> byLengthOld = new Comparator<String>() {
    public int compare(String a, String b) { return a.length() - b.length(); }
};

// Java 8 — lambda
Comparator<String> byLength = (a, b) -> a.length() - b.length();

List<String> words = new ArrayList<>(List.of("banana", "kiwi", "fig"));
words.sort(byLength);
System.out.println(words);
```
**Input:** `["banana", "kiwi", "fig"]`
**Expected Output:** `[fig, kiwi, banana]`

**Python (lambdas are native, single-expression only):**
```python
words = ["banana", "kiwi", "fig"]
words.sort(key=lambda w: len(w))
print(words)
```
**Expected Output:** `['fig', 'kiwi', 'banana']`

**TypeScript (arrow functions are the equivalent):**
```typescript
const words = ["banana", "kiwi", "fig"];
words.sort((a, b) => a.length - b.length);
console.log(words);
```
**Expected Output:** `[ 'fig', 'kiwi', 'banana' ]`

---

## 2. Functional Interfaces — Predicate, Function, Supplier, Consumer, BiFunction

**Answer:** A functional interface has exactly **one** abstract method (marked with `@FunctionalInterface`, optional but recommended), making it a valid target for a lambda. Java's `java.util.function` package provides the most common ones ready-made:
- **`Predicate<T>`** — `T -> boolean` (a test/filter condition).
- **`Function<T, R>`** — `T -> R` (a transformation).
- **`Supplier<T>`** — `() -> T` (produces a value, no input).
- **`Consumer<T>`** — `T -> void` (does something with a value, returns nothing).
- **`BiFunction<T, U, R>`** — `(T, U) -> R` (two inputs, one output).

**Java:**
```java
Predicate<Integer> isEven = n -> n % 2 == 0;
Function<Integer, Integer> square = n -> n * n;
Supplier<String> greeting = () -> "Hello!";
Consumer<String> printer = s -> System.out.println("Got: " + s);
BiFunction<Integer, Integer, Integer> add = (a, b) -> a + b;

System.out.println(isEven.test(4));
System.out.println(square.apply(5));
System.out.println(greeting.get());
printer.accept("test");
System.out.println(add.apply(3, 4));
```
**Expected Output:**
```
true
25
Hello!
Got: test
7
```

**Python (functions/lambdas are already first-class; `typing.Callable` documents the "shape"):**
```python
is_even = lambda n: n % 2 == 0
square = lambda n: n * n
greeting = lambda: "Hello!"
printer = lambda s: print(f"Got: {s}")
add = lambda a, b: a + b

print(is_even(4))
print(square(5))
print(greeting())
printer("test")
print(add(3, 4))
```
**Expected Output:**
```
True
25
Hello!
Got: test
7
```

**TypeScript (function types directly express the same shapes — no separate "functional interface" concept needed):**
```typescript
const isEven = (n: number): boolean => n % 2 === 0;
const square = (n: number): number => n * n;
const greeting = (): string => "Hello!";
const printer = (s: string): void => console.log(`Got: ${s}`);
const add = (a: number, b: number): number => a + b;

console.log(isEven(4));
console.log(square(5));
console.log(greeting());
printer("test");
console.log(add(3, 4));
```
**Expected Output:**
```
true
25
Hello!
Got: test
7
```

---

## 3. Method References

**Answer:** A shorthand for a lambda that does nothing but call an existing method — `ClassName::methodName` instead of `x -> ClassName.methodName(x)`. Four kinds: static (`Integer::parseInt`), instance-of-particular-object (`myList::add`), instance-of-arbitrary-object-of-a-type (`String::toUpperCase`), and constructor (`ArrayList::new`).

**Java:**
```java
List<String> words = List.of("apple", "banana", "kiwi");
words.stream().map(String::toUpperCase).forEach(System.out::println);
```
**Input:** `["apple", "banana", "kiwi"]`
**Expected Output:**
```
APPLE
BANANA
KIWI
```

**Python (no direct method-reference syntax; pass the unbound method/function itself, which is idiomatic Python):**
```python
words = ["apple", "banana", "kiwi"]
for w in map(str.upper, words):
    print(w)
```
**Expected Output:**
```
APPLE
BANANA
KIWI
```

**TypeScript (no method-reference shorthand; pass a bound arrow function — the practical equivalent):**
```typescript
const words = ["apple", "banana", "kiwi"];
words.map(w => w.toUpperCase()).forEach(w => console.log(w));
```
**Expected Output:**
```
APPLE
BANANA
KIWI
```

---

## 4. Stream API — `map`, `filter`, `collect`

**Answer:** A `Stream` is a lazily-evaluated pipeline over a data source — intermediate operations (`map`, `filter`, `sorted`, `distinct`) build up a chain of transformations without executing anything, and a single terminal operation (`collect`, `forEach`, `reduce`, `count`) triggers the whole pipeline to actually run, once, element by element. This is functional-style, declarative data processing replacing manual for-loops with explicit mutable accumulators.

**Java:**
```java
List<Integer> numbers = List.of(1, 2, 3, 4, 5, 6, 7, 8, 9, 10);
List<Integer> result = numbers.stream()
        .filter(n -> n % 2 == 0)   // keep evens
        .map(n -> n * n)            // square each
        .collect(Collectors.toList());
System.out.println(result);
```
**Input:** `[1..10]`
**Expected Output:** `[4, 16, 36, 64, 100]`

**Python (list comprehension is the idiomatic equivalent — arguably more concise for simple cases):**
```python
numbers = list(range(1, 11))
result = [n * n for n in numbers if n % 2 == 0]
print(result)
```
**Expected Output:** `[4, 16, 36, 64, 100]`

**TypeScript (chained array methods are the direct equivalent):**
```typescript
const numbers = Array.from({ length: 10 }, (_, i) => i + 1);
const result = numbers.filter(n => n % 2 === 0).map(n => n * n);
console.log(result);
```
**Expected Output:** `[ 4, 16, 36, 64, 100 ]`

---

## 5. Stream API — `reduce`, `sorted`, `distinct`, `limit`/`skip`

**Java:**
```java
List<Integer> numbers = List.of(5, 3, 8, 3, 1, 9, 5);

int sum = numbers.stream().reduce(0, Integer::sum);
List<Integer> sortedDistinct = numbers.stream().distinct().sorted().collect(Collectors.toList());
List<Integer> firstThree = numbers.stream().limit(3).collect(Collectors.toList());
List<Integer> skipFirstThree = numbers.stream().skip(3).collect(Collectors.toList());

System.out.println(sum);
System.out.println(sortedDistinct);
System.out.println(firstThree);
System.out.println(skipFirstThree);
```
**Input:** `[5, 3, 8, 3, 1, 9, 5]`
**Expected Output:**
```
34
[1, 3, 5, 8, 9]
[5, 3, 8]
[3, 1, 9, 5]
```

**Python:**
```python
from functools import reduce

numbers = [5, 3, 8, 3, 1, 9, 5]
total = reduce(lambda a, b: a + b, numbers, 0)
sorted_distinct = sorted(set(numbers))
first_three = numbers[:3]
skip_first_three = numbers[3:]

print(total)
print(sorted_distinct)
print(first_three)
print(skip_first_three)
```
**Expected Output:**
```
34
[1, 3, 5, 8, 9]
[5, 3, 8]
[3, 1, 9, 5]
```

**TypeScript:**
```typescript
const numbers = [5, 3, 8, 3, 1, 9, 5];

const total = numbers.reduce((a, b) => a + b, 0);
const sortedDistinct = [...new Set(numbers)].sort((a, b) => a - b);
const firstThree = numbers.slice(0, 3);
const skipFirstThree = numbers.slice(3);

console.log(total);
console.log(sortedDistinct);
console.log(firstThree);
console.log(skipFirstThree);
```
**Expected Output:**
```
34
[ 1, 3, 5, 8, 9 ]
[ 5, 3, 8 ]
[ 3, 1, 9, 5 ]
```

---

## 6. Collectors — `groupingBy`, `joining`, `counting`, `toMap`

**Answer:** `Collectors` provides ready-made terminal-collection strategies for `stream().collect(...)` beyond plain `toList()` — most notably `groupingBy` (Java's stream equivalent of a SQL `GROUP BY`).

**Java:**
```java
List<String> words = List.of("apple", "banana", "avocado", "blueberry", "cherry");

Map<Character, List<String>> byFirstLetter = words.stream()
        .collect(Collectors.groupingBy(w -> w.charAt(0)));
String joined = words.stream().collect(Collectors.joining(", "));
long count = words.stream().filter(w -> w.length() > 5).count();

System.out.println(byFirstLetter);
System.out.println(joined);
System.out.println(count);
```
**Input:** `["apple", "banana", "avocado", "blueberry", "cherry"]`
**Expected Output:**
```
{a=[apple, avocado], b=[banana, blueberry], c=[cherry]}
apple, banana, avocado, blueberry, cherry
3
```

**Python (dict comprehension + `itertools.groupby`, or manual accumulation — Python's `groupby` requires pre-sorted input, unlike Java's):**
```python
from collections import defaultdict

words = ["apple", "banana", "avocado", "blueberry", "cherry"]

by_first_letter = defaultdict(list)
for w in words:
    by_first_letter[w[0]].append(w)

joined = ", ".join(words)
count = sum(1 for w in words if len(w) > 5)

print(dict(by_first_letter))
print(joined)
print(count)
```
**Expected Output:**
```
{'a': ['apple', 'avocado'], 'b': ['banana', 'blueberry'], 'c': ['cherry']}
apple, banana, avocado, blueberry, cherry
3
```

**TypeScript:**
```typescript
const words = ["apple", "banana", "avocado", "blueberry", "cherry"];

const byFirstLetter = words.reduce((acc: Record<string, string[]>, w) => {
    const key = w[0];
    (acc[key] ??= []).push(w);
    return acc;
}, {});
const joined = words.join(", ");
const count = words.filter(w => w.length > 5).length;

console.log(byFirstLetter);
console.log(joined);
console.log(count);
```
**Expected Output:**
```
{ a: [ 'apple', 'avocado' ], b: [ 'banana', 'blueberry' ], c: [ 'cherry' ] }
apple, banana, avocado, blueberry, cherry
3
```

---

## 7. Optional — Avoiding NullPointerException

**Answer:** `Optional<T>` is a container that may or may not hold a non-null value, making the *possibility of absence* explicit in a method's return type — forcing callers to consciously handle the "might not be there" case rather than risking an unchecked `NullPointerException` from a plain `null` return that's easy to forget to check.

**Java:**
```java
Optional<String> findUser(int id) {
    return id == 1 ? Optional.of("Asha") : Optional.empty();
}
// Usage
String name1 = findUser(1).orElse("Unknown");
String name2 = findUser(2).orElse("Unknown");
System.out.println(name1);
System.out.println(name2);
findUser(1).ifPresent(n -> System.out.println("Found: " + n));
```
**Expected Output:**
```
Asha
Unknown
Found: Asha
```

**Python (`Optional[str]` type hint + `None` — Python doesn't enforce the check at compile time, but the idiom is the same):**
```python
from typing import Optional

def find_user(user_id: int) -> Optional[str]:
    return "Asha" if user_id == 1 else None

name1 = find_user(1) or "Unknown"
name2 = find_user(2) or "Unknown"
print(name1)
print(name2)
if (found := find_user(1)) is not None:
    print(f"Found: {found}")
```
**Expected Output:**
```
Asha
Unknown
Found: Asha
```

**TypeScript (`string | undefined` union type is the structural equivalent, checked at compile time):**
```typescript
function findUser(id: number): string | undefined {
    return id === 1 ? "Asha" : undefined;
}
const name1 = findUser(1) ?? "Unknown";
const name2 = findUser(2) ?? "Unknown";
console.log(name1);
console.log(name2);
const found = findUser(1);
if (found !== undefined) console.log(`Found: ${found}`);
```
**Expected Output:**
```
Asha
Unknown
Found: Asha
```

---

## 8. Default and Static Methods in Interfaces

**Answer:** Before Java 8, adding a new method to an interface broke every existing implementing class (they'd suddenly fail to compile, missing the new method). Java 8's **default methods** let an interface provide a method body directly, so existing implementers inherit the default behavior automatically without being forced to implement it — this is specifically what enabled the entire Stream API to be retrofitted onto the existing `Collection` interface (e.g. `stream()` is a default method) without breaking every pre-existing custom `Collection` implementation in the world. **Static methods** on an interface provide utility/factory methods scoped to the interface itself (e.g. `Comparator.comparing(...)`), without needing a separate utility class.

**Java:**
```java
interface Greeter {
    String name();
    default String greet() { return "Hello, " + name() + "!"; } // default method
    static Greeter of(String n) { return () -> n; }              // static factory method
}
// Usage
Greeter g = Greeter.of("Asha");
System.out.println(g.greet());
```
**Expected Output:** `Hello, Asha!`

**Python note:** Python's `abc.ABC` doesn't need a special "default method" concept — a regular method body in a base class already provides shared, overridable behavior; there's no historical binary-compatibility problem being solved here since Python doesn't compile interfaces separately from implementers.
**TypeScript note:** similarly, TypeScript `interface`s are purely structural/compile-time (erased at runtime) and have no method bodies at all — the equivalent of a "default method" in TS is just a method on an `abstract class` instead of a plain `interface`.

---

## 9. Stream Pipeline — Practical Combined Example

**Answer:** A realistic multi-step Stream pipeline, showing several operations chained together — find the total salary of all employees over 30, grouped by department:

**Java:**
```java
record Employee(String name, String department, int age, double salary) {}

List<Employee> employees = List.of(
    new Employee("Asha", "Engineering", 32, 95000),
    new Employee("Rahul", "Engineering", 28, 85000),
    new Employee("Mei", "Sales", 35, 70000),
    new Employee("Sam", "Sales", 40, 75000)
);

Map<String, Double> totalSalaryOver30ByDept = employees.stream()
        .filter(e -> e.age() > 30)
        .collect(Collectors.groupingBy(Employee::department, Collectors.summingDouble(Employee::salary)));

System.out.println(totalSalaryOver30ByDept);
```
**Expected Output:** `{Engineering=95000.0, Sales=145000.0}`

**Python:**
```python
from collections import defaultdict

employees = [
    {"name": "Asha", "department": "Engineering", "age": 32, "salary": 95000},
    {"name": "Rahul", "department": "Engineering", "age": 28, "salary": 85000},
    {"name": "Mei", "department": "Sales", "age": 35, "salary": 70000},
    {"name": "Sam", "department": "Sales", "age": 40, "salary": 75000},
]

totals = defaultdict(float)
for e in employees:
    if e["age"] > 30:
        totals[e["department"]] += e["salary"]

print(dict(totals))
```
**Expected Output:** `{'Engineering': 95000.0, 'Sales': 145000.0}`

**TypeScript:**
```typescript
type Employee = { name: string; department: string; age: number; salary: number };

const employees: Employee[] = [
    { name: "Asha", department: "Engineering", age: 32, salary: 95000 },
    { name: "Rahul", department: "Engineering", age: 28, salary: 85000 },
    { name: "Mei", department: "Sales", age: 35, salary: 70000 },
    { name: "Sam", department: "Sales", age: 40, salary: 75000 },
];

const totals = employees
    .filter(e => e.age > 30)
    .reduce((acc: Record<string, number>, e) => {
        acc[e.department] = (acc[e.department] ?? 0) + e.salary;
        return acc;
    }, {});

console.log(totals);
```
**Expected Output:** `{ Engineering: 95000, Sales: 145000 }`

---

## 10. Interview Q&A — Streams

*Streams are a Java-specific API, so these focus primarily on Java, with a Python/TypeScript equivalent noted wherever a genuinely comparable construct exists (generators, itertools, array methods).*

### Q1. What is a Stream, and how is it different from a Collection?

**Answer:** A `Collection` (List/Set/Map) is a **data structure** — it stores elements in memory and you can iterate it as many times as you like. A `Stream` is **not** a data structure — it's a one-time, lazily-evaluated *pipeline of computations* over a data source (a collection, an array, a file, an I/O channel), producing no storage of its own. Key differences: a stream is **traversed once** (Q4 below), is **lazy** (Q6), can be **infinite** (Q10), and is **functional in style** (operations return new streams rather than mutating the source) — none of which apply to a `Collection`.
```java
List<Integer> list = List.of(1, 2, 3);   // a Collection — reusable, stores data
Stream<Integer> stream = list.stream();   // a Stream — one-shot pipeline over that data
```

---

### Q2. What is a Stream pipeline, and what are its three parts?

**Answer:** Every stream pipeline has exactly three parts: **(1) a source** (`collection.stream()`, `Stream.of(...)`, `Arrays.stream(arr)`), **(2) zero or more intermediate operations** (`filter`, `map`, `sorted`, `distinct` — each returns a new `Stream`, lazily), and **(3) exactly one terminal operation** (`collect`, `forEach`, `reduce`, `count` — triggers execution and produces a non-stream result or side effect). Without a terminal operation, nothing in the pipeline ever actually runs (Q6).
```java
List<String> result = names.stream()          // (1) source
        .filter(n -> n.length() > 3)            // (2) intermediate
        .map(String::toUpperCase)               // (2) intermediate
        .collect(Collectors.toList());          // (3) terminal — triggers execution
```

---

### Q3. What are Collectors in the Stream API, and name the most commonly used ones.

**Answer:** `Collectors` is a utility class providing ready-made implementations of the `Collector` interface for the `collect()` terminal operation — the most common: `toList()`/`toSet()`/`toUnmodifiableList()` (gather into a collection), `joining()` (concatenate `Stream<String>` into one `String`), `groupingBy()` (SQL-`GROUP BY`-style bucketing, Part 4 §6), `partitioningBy()` (Q14 below — a special two-bucket `true`/`false` grouping), `counting()`, `summingInt()`/`summingDouble()`, `averagingInt()`, and `toMap()` (Q15 below).

---

### Q4. Is a Stream reusable? What happens if you call a terminal operation twice on the same stream?

**Answer:** No — a `Stream` can only be traversed/consumed **once**. Calling a terminal operation on an already-consumed stream throws `IllegalStateException: stream has already been operated upon or closed`.
```java
Stream<Integer> s = List.of(1, 2, 3).stream();
s.forEach(System.out::println); // consumes the stream
s.forEach(System.out::println); // throws IllegalStateException
```
**Expected Output:**
```
1
2
3
```
then an `IllegalStateException` on the second call. To "reuse" a pipeline, re-create the stream from the source collection each time (`list.stream()` again), since the stream itself is a one-shot pipeline, not the data source.

---

### Q5. What's the difference between `map()` and `flatMap()`?

**Answer:** `map()` transforms each element 1-to-1 (`Stream<T> → Stream<R>`). `flatMap()` transforms each element into its *own* stream and then flattens all those inner streams into one single stream — used when each input element produces *multiple* output elements (e.g. a list of lists that needs flattening into one list).
```java
List<List<Integer>> nested = List.of(List.of(1, 2), List.of(3, 4), List.of(5));
List<Integer> flat = nested.stream().flatMap(List::stream).collect(Collectors.toList());
System.out.println(flat);
```
**Input:** `[[1,2],[3,4],[5]]`
**Expected Output:** `[1, 2, 3, 4, 5]`

**Python (`flatMap` equivalent — nested comprehension, or `itertools.chain`):**
```python
nested = [[1, 2], [3, 4], [5]]
flat = [x for sub in nested for x in sub]
print(flat)
```
**Expected Output:** `[1, 2, 3, 4, 5]`

**TypeScript (`Array.prototype.flatMap`):**
```typescript
const nested = [[1, 2], [3, 4], [5]];
const flat = nested.flatMap(sub => sub);
console.log(flat);
```
**Expected Output:** `[ 1, 2, 3, 4, 5 ]`

---

### Q6. What is the difference between intermediate and terminal operations, and why does laziness matter?

**Answer:** Intermediate operations (`map`, `filter`, `sorted`) are **lazy** — they just build up a description of the pipeline and return a new `Stream`, doing no actual work yet. Only calling a **terminal** operation (`collect`, `forEach`, `count`, `reduce`) triggers execution — and even then, elements are processed one at a time through the *entire* chain of intermediate operations, rather than fully computing one stage for all elements before starting the next. This matters practically: `stream().filter(...).findFirst()` can stop after processing just enough elements to find one match, rather than filtering the *entire* source first — a real performance benefit laziness enables that an eagerly-evaluated equivalent (like building an intermediate filtered list first) wouldn't get for free.

---

### Q7. What is short-circuiting in streams? Name the short-circuiting operations.

**Answer:** A short-circuiting operation can stop processing the stream **before examining every element**, once it has enough information to produce a result — directly exploiting the laziness from Q6. Short-circuiting **intermediate** operations: `limit(n)` (stop after n elements), `takeWhile()` (stop as soon as a condition first fails). Short-circuiting **terminal** operations: `findFirst()`, `findAny()`, `anyMatch()`, `allMatch()`, `noneMatch()` — each can return as soon as the answer is determined, without touching the rest of a potentially huge (or infinite, Q10) stream.
```java
boolean hasNegative = Stream.of(1, 2, -3, 4, 5)
        .peek(n -> System.out.println("Checking: " + n))
        .anyMatch(n -> n < 0);
System.out.println(hasNegative);
```
**Input:** `[1, 2, -3, 4, 5]`
**Expected Output:**
```
Checking: 1
Checking: 2
Checking: -3
true
```
Note `4` and `5` are **never checked** — `anyMatch` stops the instant it finds a match, proof of short-circuiting in action (the `peek` calls for them simply never happen).

---

### Q8. What is the difference between `findFirst()` and `findAny()`?

**Answer:** `findFirst()` always returns the first element in encounter order (deterministic, even on a parallel stream — it may cost more in parallel since the runtime must still respect ordering). `findAny()` returns *some* matching element with no ordering guarantee — on a **sequential** stream it typically behaves like `findFirst()` in practice, but on a **parallel** stream (Q9) it can return whichever matching element any thread happens to find first, which is faster precisely because it doesn't need to coordinate/preserve order across threads. Rule of thumb: use `findAny()` when you only care *that* a match exists and which one is irrelevant (especially in parallel code); use `findFirst()` when order matters.

---

### Q9. What is the difference between a Stream and a Parallel Stream?

**Answer:** `stream()` processes elements sequentially, one at a time, on the calling thread. `parallelStream()` (or calling `.parallel()` on an existing stream) splits the source into chunks processed concurrently across multiple threads (backed by the common `ForkJoinPool`), then combines the results — potentially faster for large datasets with CPU-heavy per-element work, but with real caveats: **ordering isn't guaranteed** unless you explicitly use an order-preserving terminal op; **shared mutable state accessed inside the lambda is a data race** (a classic bug — e.g. incrementing a plain non-thread-safe counter inside `forEach` on a parallel stream); and **overhead can make it slower than sequential** for small collections or cheap per-element operations, since thread coordination itself has a cost.
```java
List<Integer> numbers = List.of(1, 2, 3, 4, 5, 6, 7, 8);
int sum = numbers.parallelStream().mapToInt(Integer::intValue).sum(); // thread-safe reduction — sum() handles the combining safely
System.out.println(sum);
```
**Expected Output:** `36`

---

### Q10. How do you create an infinite stream, and how do you safely consume one?

**Answer:** `Stream.iterate(seed, fn)` generates an infinite sequence by repeatedly applying a function to the previous value; `Stream.generate(supplier)` generates an infinite sequence by repeatedly calling a `Supplier` with no relationship between elements. Both are **infinite** — they must always be paired with a short-circuiting operation (Q7), typically `limit(n)`, or they'll run forever (or throw `OutOfMemoryError` if you try to `collect()` them without limiting first).
```java
List<Integer> powersOfTwo = Stream.iterate(1, n -> n * 2).limit(5).collect(Collectors.toList());
System.out.println(powersOfTwo);
```
**Expected Output:** `[1, 2, 4, 8, 16]`

**Python (generator function — the direct conceptual equivalent of `Stream.iterate`):**
```python
def powers_of_two():
    n = 1
    while True:
        yield n
        n *= 2

from itertools import islice
print(list(islice(powers_of_two(), 5)))
```
**Expected Output:** `[1, 2, 4, 8, 16]`

**TypeScript (generator function):**
```typescript
function* powersOfTwo(): Generator<number> {
    let n = 1;
    while (true) { yield n; n *= 2; }
}
const result: number[] = [];
const gen = powersOfTwo();
for (let i = 0; i < 5; i++) result.push(gen.next().value as number);
console.log(result);
```
**Expected Output:** `[ 1, 2, 4, 8, 16 ]`

---

### Q11. What is the difference between `peek()` and `map()`?

**Answer:** Both are intermediate operations that receive each element, but `map()` **transforms** the element and passes the transformed value downstream (`Stream<T> → Stream<R>`); `peek()` passes the **same, unchanged** element downstream and is meant purely for a side effect (typically debugging/logging, as in Q7's example) — it should never be used to actually mutate/produce the real result of a pipeline, since the JDK docs explicitly warn `peek()` may not execute at all if the runtime can determine the result without visiting every element (Q7's short-circuiting), which would silently skip whatever side effect you were relying on.

---

### Q12. What's the difference between `IntStream`/`LongStream`/`DoubleStream` and a regular `Stream<Integer>`?

**Answer:** `IntStream`, `LongStream`, `DoubleStream` are **primitive specializations** of `Stream` — they store primitive `int`/`long`/`double` values directly rather than boxed `Integer`/`Long`/`Double` wrapper objects, avoiding the memory/performance overhead of autoboxing every single element. They also expose numeric-specific terminal operations not on the generic `Stream<T>` (`sum()`, `average()`, `max()`, `summaryStatistics()`).
```java
int[] nums = {1, 2, 3, 4, 5};
IntSummaryStatistics stats = Arrays.stream(nums).summaryStatistics();
System.out.println("Sum: " + stats.getSum() + ", Avg: " + stats.getAverage() + ", Max: " + stats.getMax());
```
**Expected Output:** `Sum: 15, Avg: 3.0, Max: 5`
Convert between them with `mapToInt()`/`mapToObj()`/`boxed()` as needed (e.g. `stream.mapToInt(String::length)` to go from `Stream<String>` to `IntStream`).

---

### Q13. How would you find duplicate elements in a list using streams?

**Answer:** Track "already seen" elements in a `Set` inside a `filter()` predicate — an element is a duplicate if adding it to the seen-set *fails* (i.e. it was already present):
```java
List<Integer> nums = List.of(1, 2, 3, 2, 4, 3, 5);
Set<Integer> seen = new HashSet<>();
List<Integer> duplicates = nums.stream()
        .filter(n -> !seen.add(n)) // add() returns false if n was already in the set
        .collect(Collectors.toList());
System.out.println(duplicates);
```
**Input:** `[1, 2, 3, 2, 4, 3, 5]`
**Expected Output:** `[2, 3]`

**Python:**
```python
nums = [1, 2, 3, 2, 4, 3, 5]
seen, duplicates = set(), []
for n in nums:
    if n in seen:
        duplicates.append(n)
    seen.add(n)
print(duplicates)
```
**Expected Output:** `[2, 3]`

**TypeScript:**
```typescript
const nums = [1, 2, 3, 2, 4, 3, 5];
const seen = new Set<number>();
const duplicates = nums.filter(n => seen.has(n) ? true : (seen.add(n), false));
console.log(duplicates);
```
**Expected Output:** `[ 2, 3 ]`

---

### Q14. What is the difference between `Collectors.partitioningBy()` and `Collectors.groupingBy()`?

**Answer:** `partitioningBy()` is a specialized two-bucket grouping — it always produces a `Map<Boolean, List<T>>` with exactly two keys (`true`/`false`) based on a predicate, even if one bucket ends up empty. `groupingBy()` is general-purpose — it can produce **any number** of buckets, keyed by whatever classifier function you provide (not limited to boolean). Use `partitioningBy` specifically when the split is a genuine yes/no condition (it's marginally more efficient and clearer intent than `groupingBy` with a boolean classifier).
```java
List<Integer> nums = List.of(1, 2, 3, 4, 5, 6, 7, 8);
Map<Boolean, List<Integer>> partitioned = nums.stream()
        .collect(Collectors.partitioningBy(n -> n % 2 == 0));
System.out.println(partitioned);
```
**Input:** `[1..8]`
**Expected Output:** `{false=[1, 3, 5, 7], true=[2, 4, 6, 8]}`

---

### Q15. Explain `Collectors.toMap()` and how to handle duplicate keys.

**Answer:** `Collectors.toMap(keyFn, valueFn)` builds a `Map` from a stream — but throws `IllegalStateException` if the key function produces a **duplicate key** for two different elements, since a plain `Map` can't hold two values for the same key and `toMap` refuses to silently pick one arbitrarily. Pass a third argument — a merge function — to resolve the collision explicitly:
```java
List<String> words = List.of("apple", "avocado", "banana", "blueberry");
Map<Character, String> firstWordPerLetter = words.stream()
        .collect(Collectors.toMap(w -> w.charAt(0), w -> w, (existing, incoming) -> existing)); // keep the first seen
System.out.println(firstWordPerLetter);
```
**Input:** `["apple", "avocado", "banana", "blueberry"]`
**Expected Output:** `{a=apple, b=banana}`
Without the third `(existing, incoming) -> existing` merge function, this would throw `IllegalStateException: Duplicate key a` on `"avocado"`.

---

### Q16. How do you convert a `Stream` to an array?

**Answer:**
```java
String[] arr = Stream.of("a", "b", "c").toArray(String[]::new); // generator constructor reference, sized correctly
System.out.println(Arrays.toString(arr));
```
**Expected Output:** `[a, b, c]`
The `String[]::new` generator (a constructor reference) is needed rather than a plain no-arg `toArray()` (which returns `Object[]`) because Java's generics are erased at runtime — the stream doesn't inherently know it should produce a `String[]` rather than a generic array without this explicit hint.

---

### Q17. How do you handle a checked exception thrown inside a stream lambda?

**Answer:** Lambda bodies used in standard functional interfaces (`Function`, `Consumer`, etc.) **cannot declare checked exceptions** — a checked exception thrown inside must be caught and handled (or wrapped in an unchecked exception) right there, since the functional interface's abstract method signature doesn't declare `throws`.
```java
List<String> paths = List.of("file1.txt", "file2.txt");
List<String> contents = paths.stream()
        .map(path -> {
            try {
                return Files.readString(Path.of(path)); // readString declares a checked IOException
            } catch (IOException e) {
                throw new UncheckedIOException(e); // wrap it as unchecked to satisfy the lambda's signature
            }
        })
        .collect(Collectors.toList());
```
The wrap-in-a-try-catch-and-rethrow-unchecked pattern above is the standard idiom — there's no clean built-in way to propagate a checked exception through a stream pipeline directly.

---

### Q18. How would you find the maximum/minimum element in a stream of custom objects?

**Answer:** `max()`/`min()` are terminal operations taking a `Comparator` and returning an `Optional<T>` (empty if the stream was empty — forcing you to handle that case explicitly rather than risking a `null`/exception, per Part 4 §7).
```java
record Employee(String name, double salary) {}
List<Employee> employees = List.of(new Employee("Asha", 95000), new Employee("Rahul", 85000));
Optional<Employee> highestPaid = employees.stream().max(Comparator.comparingDouble(Employee::salary));
highestPaid.ifPresent(e -> System.out.println(e.name() + ": " + e.salary()));
```
**Expected Output:** `Asha: 95000.0`

---

### Q19. What is the difference between `forEach()` and `forEachOrdered()`?

**Answer:** On a **sequential** stream, they behave identically. On a **parallel** stream (Q9), `forEach()` makes no guarantee about processing order (elements may be visited by whichever thread gets to them, in any order) — faster, since no thread coordination for ordering is needed. `forEachOrdered()` forces processing in the stream's encounter order even when parallel, at the cost of giving up most of parallelism's performance benefit (since threads must now coordinate to preserve order) — use it only when order genuinely matters for the side effect (e.g. writing lines to a file in a specific sequence) on an otherwise-parallel stream.

---

### Q20. How do you concatenate two streams, and how do you convert a `Stream<String>` into a single comma-separated `String`?

**Answer:** `Stream.concat()` for joining two streams into one; `Collectors.joining()` for flattening a `Stream<String>` into one delimited `String`.
```java
Stream<Integer> first = Stream.of(1, 2, 3);
Stream<Integer> second = Stream.of(4, 5);
List<Integer> combined = Stream.concat(first, second).collect(Collectors.toList());
System.out.println(combined);

String csv = Stream.of("a", "b", "c").collect(Collectors.joining(", ", "[", "]"));
System.out.println(csv);
```
**Expected Output:**
```
[1, 2, 3, 4, 5]
[a, b, c]
```
(`joining(delimiter, prefix, suffix)` — the 3-arg overload — wraps the result with a prefix/suffix in addition to joining with the delimiter, useful for exactly this kind of bracketed/formatted output.)

---

## 11. Practical Stream Programming Exercises (Java Stream + Python)

*Common hands-on coding-round exercises — solved with Java Streams and Python, each with explicit input/output.*

### 1. Print the sum of all numbers

**Java:**
```java
List<Integer> numbers = List.of(1, 2, 3, 4, 5);
int sum = numbers.stream().mapToInt(Integer::intValue).sum();
System.out.println(sum);
```
**Input:** `[1, 2, 3, 4, 5]`
**Expected Output:** `15`

**Python:**
```python
numbers = [1, 2, 3, 4, 5]
total = sum(numbers)
print(total)
```
**Input:** `[1, 2, 3, 4, 5]`
**Expected Output:** `15`

---

### 2. Find the average of all numbers in a stream

**Java:**
```java
List<Integer> numbers = List.of(1, 2, 3, 4, 5);
OptionalDouble average = numbers.stream().mapToInt(Integer::intValue).average();
System.out.println(average.orElse(0));
```
**Input:** `[1, 2, 3, 4, 5]`
**Expected Output:** `3.0`
**Note:** `average()` returns `OptionalDouble` (not a plain `double`) specifically because averaging an **empty** stream is undefined — `orElse(0)` handles that case explicitly rather than risking a silent wrong answer or exception.

**Python:**
```python
numbers = [1, 2, 3, 4, 5]
average = sum(numbers) / len(numbers) if numbers else 0
print(average)
```
**Input:** `[1, 2, 3, 4, 5]`
**Expected Output:** `3.0`

---

### 3. Square each number, filter, then find the average (compound pipeline)

**Problem:** Square every number, keep only squares greater than 10, then find the average of what remains.

**Java:**
```java
List<Integer> numbers = List.of(1, 2, 3, 4, 5, 6);
OptionalDouble result = numbers.stream()
        .map(n -> n * n)          // square
        .filter(sq -> sq > 10)     // filter
        .mapToInt(Integer::intValue)
        .average();                // average
System.out.println(result.orElse(0));
```
**Input:** `[1, 2, 3, 4, 5, 6]` → squares: `[1, 4, 9, 16, 25, 36]` → filtered (`>10`): `[16, 25, 36]`
**Expected Output:** `25.666666666666668`

**Python:**
```python
numbers = [1, 2, 3, 4, 5, 6]
squared = [n * n for n in numbers]
filtered = [sq for sq in squared if sq > 10]
average = sum(filtered) / len(filtered) if filtered else 0
print(average)
```
**Input:** `[1, 2, 3, 4, 5, 6]`
**Expected Output:** `25.666666666666668`

---

### 4. Print odd and even numbers separately

**Java (using `Collectors.partitioningBy`, Part 4 §Q14):**
```java
List<Integer> numbers = List.of(1, 2, 3, 4, 5, 6, 7, 8, 9, 10);
Map<Boolean, List<Integer>> partitioned = numbers.stream()
        .collect(Collectors.partitioningBy(n -> n % 2 == 0));
System.out.println("Even: " + partitioned.get(true));
System.out.println("Odd: " + partitioned.get(false));
```
**Input:** `[1..10]`
**Expected Output:**
```
Even: [2, 4, 6, 8, 10]
Odd: [1, 3, 5, 7, 9]
```

**Python:**
```python
numbers = list(range(1, 11))
even = [n for n in numbers if n % 2 == 0]
odd = [n for n in numbers if n % 2 != 0]
print("Even:", even)
print("Odd:", odd)
```
**Input:** `[1..10]`
**Expected Output:**
```
Even: [2, 4, 6, 8, 10]
Odd: [1, 3, 5, 7, 9]
```

---

### 5. Print numbers that start with the prefix "2" using a stream

**Java:**
```java
List<Integer> numbers = List.of(2, 12, 20, 25, 200, 34, 3, 27);
List<Integer> startsWithTwo = numbers.stream()
        .filter(n -> String.valueOf(n).startsWith("2"))
        .collect(Collectors.toList());
System.out.println(startsWithTwo);
```
**Input:** `[2, 12, 20, 25, 200, 34, 3, 27]`
**Expected Output:** `[2, 20, 25, 200, 27]`

**Python:**
```python
numbers = [2, 12, 20, 25, 200, 34, 3, 27]
starts_with_two = [n for n in numbers if str(n).startswith("2")]
print(starts_with_two)
```
**Input:** `[2, 12, 20, 25, 200, 34, 3, 27]`
**Expected Output:** `[2, 20, 25, 200, 27]`

---

### 6. Find the duplicate elements from a List

**Java:**
```java
List<Integer> numbers = List.of(1, 5, 2, 3, 5, 4, 2, 6);
Set<Integer> seen = new HashSet<>();
List<Integer> duplicates = numbers.stream()
        .filter(n -> !seen.add(n))   // add() returns false if already present
        .distinct()                   // dedupe the duplicates list itself, in case a value repeats 3+ times
        .collect(Collectors.toList());
System.out.println(duplicates);
```
**Input:** `[1, 5, 2, 3, 5, 4, 2, 6]`
**Expected Output:** `[5, 2]`

**Python:**
```python
numbers = [1, 5, 2, 3, 5, 4, 2, 6]
seen, duplicates = set(), []
for n in numbers:
    if n in seen and n not in duplicates:
        duplicates.append(n)
    seen.add(n)
print(duplicates)
```
**Input:** `[1, 5, 2, 3, 5, 4, 2, 6]`
**Expected Output:** `[5, 2]`

---

### 7. Find the duplicate elements from an Array

**Java:**
```java
int[] numbers = {1, 5, 2, 3, 5, 4, 2, 6};
Set<Integer> seen = new HashSet<>();
List<Integer> duplicates = Arrays.stream(numbers)
        .boxed()                      // IntStream -> Stream<Integer>, needed since a Set<Integer> can't hold primitive int
        .filter(n -> !seen.add(n))
        .distinct()
        .collect(Collectors.toList());
System.out.println(duplicates);
```
**Input:** `int[]{1, 5, 2, 3, 5, 4, 2, 6}`
**Expected Output:** `[5, 2]`

**Python (a plain `list` is used for both "list" and "array" in Python — there's no separate primitive-array collection type at this level):**
```python
numbers = [1, 5, 2, 3, 5, 4, 2, 6]
seen, duplicates = set(), []
for n in numbers:
    if n in seen and n not in duplicates:
        duplicates.append(n)
    seen.add(n)
print(duplicates)
```
**Input:** `[1, 5, 2, 3, 5, 4, 2, 6]`
**Expected Output:** `[5, 2]`
**Note:** if truly using a fixed-size numeric array specifically (`numpy` or Python's `array` module), the logic is identical — `numpy.array([1,5,2,3,5,4,2,6])` can be converted to a Python `list` (`.tolist()`) and processed the same way, since the duplicate-detection algorithm itself doesn't depend on the container type.

---

### 8. Find the max and min values

**Java:**
```java
List<Integer> numbers = List.of(4, 9, 1, 7, 3, 8);
int max = numbers.stream().mapToInt(Integer::intValue).max().orElseThrow();
int min = numbers.stream().mapToInt(Integer::intValue).min().orElseThrow();
System.out.println("Max: " + max + ", Min: " + min);
```
**Input:** `[4, 9, 1, 7, 3, 8]`
**Expected Output:** `Max: 9, Min: 1`

**Python:**
```python
numbers = [4, 9, 1, 7, 3, 8]
print(f"Max: {max(numbers)}, Min: {min(numbers)}")
```
**Input:** `[4, 9, 1, 7, 3, 8]`
**Expected Output:** `Max: 9, Min: 1`

---

### 9. Arrange numbers in sorted order (ascending and descending)

**Java:**
```java
List<Integer> numbers = List.of(4, 9, 1, 7, 3, 8);
List<Integer> ascending = numbers.stream().sorted().collect(Collectors.toList());
List<Integer> descending = numbers.stream().sorted(Comparator.reverseOrder()).collect(Collectors.toList());
System.out.println("Ascending: " + ascending);
System.out.println("Descending: " + descending);
```
**Input:** `[4, 9, 1, 7, 3, 8]`
**Expected Output:**
```
Ascending: [1, 3, 4, 7, 8, 9]
Descending: [9, 8, 7, 4, 3, 1]
```

**Python:**
```python
numbers = [4, 9, 1, 7, 3, 8]
ascending = sorted(numbers)
descending = sorted(numbers, reverse=True)
print("Ascending:", ascending)
print("Descending:", descending)
```
**Input:** `[4, 9, 1, 7, 3, 8]`
**Expected Output:**
```
Ascending: [1, 3, 4, 7, 8, 9]
Descending: [9, 8, 7, 4, 3, 1]
```

---

### 10. Find the Nth highest number from a stream

**Java:**
```java
List<Integer> numbers = List.of(4, 9, 1, 7, 3, 8, 7, 9);
int n = 3; // find the 3rd highest DISTINCT value
Optional<Integer> nthHighest = numbers.stream()
        .distinct()
        .sorted(Comparator.reverseOrder())
        .skip(n - 1)
        .findFirst();
System.out.println(nthHighest.orElse(null));
```
**Input:** `[4, 9, 1, 7, 3, 8, 7, 9]`, n = 3
**Expected Output:** `7`
**Explanation:** distinct values sorted descending → `[9, 8, 7, 4, 3, 1]`; skip the first 2 (`9`, `8`), the next one (`skip(n-1).findFirst()`) is the 3rd highest → `7`.

**Python:**
```python
numbers = [4, 9, 1, 7, 3, 8, 7, 9]
n = 3
distinct_sorted_desc = sorted(set(numbers), reverse=True)
nth_highest = distinct_sorted_desc[n - 1] if len(distinct_sorted_desc) >= n else None
print(nth_highest)
```
**Input:** `[4, 9, 1, 7, 3, 8, 7, 9]`, n = 3
**Expected Output:** `7`

---

### 11. Compare two ArrayLists (equality, and finding the differences)

**Java:**
```java
List<Integer> listA = new ArrayList<>(List.of(1, 2, 3, 4, 5));
List<Integer> listB = new ArrayList<>(List.of(3, 4, 5, 6, 7));

// 1. Are they exactly equal (same elements, same order)?
System.out.println("Equal: " + listA.equals(listB));

// 2. Elements in A but not in B (stream-based set difference)
List<Integer> onlyInA = listA.stream().filter(n -> !listB.contains(n)).collect(Collectors.toList());
System.out.println("Only in A: " + onlyInA);

// 3. Common elements (intersection)
List<Integer> common = listA.stream().filter(listB::contains).collect(Collectors.toList());
System.out.println("Common: " + common);
```
**Input:** `listA=[1,2,3,4,5]`, `listB=[3,4,5,6,7]`
**Expected Output:**
```
Equal: false
Only in A: [1, 2]
Common: [3, 4, 5]
```

**Python:**
```python
list_a = [1, 2, 3, 4, 5]
list_b = [3, 4, 5, 6, 7]

print("Equal:", list_a == list_b)

only_in_a = [n for n in list_a if n not in list_b]
print("Only in A:", only_in_a)

common = [n for n in list_a if n in list_b]
print("Common:", common)
```
**Input:** `list_a=[1,2,3,4,5]`, `list_b=[3,4,5,6,7]`
**Expected Output:**
```
Equal: False
Only in A: [1, 2]
Common: [3, 4, 5]
```
**Note:** `listA.equals(listB)` in Java (and `list_a == list_b` in Python) checks **order-sensitive** equality for `List`/`list` — `[1,2,3]` and `[3,2,1]` would be considered *not* equal even though they contain the same elements; if order shouldn't matter, compare as sets instead (`new HashSet<>(listA).equals(new HashSet<>(listB))` in Java, `set(list_a) == set(list_b)` in Python).

---

## 12. Stream API Method-by-Method Reference

*A single quick-reference for the core Stream methods, each shown against the same base list so the output differences are easy to compare directly. All examples use:*
```java
List<Integer> nums = List.of(5, 3, 8, 3, 1, 9, 2);
```

| Method | Type | Purpose (one line) |
|---|---|---|
| `map()` | Intermediate | Transform each element 1-to-1 |
| `filter()` | Intermediate | Keep only elements matching a condition |
| `sorted()` | Intermediate | Sort elements (natural order or a `Comparator`) |
| `flatMap()` | Intermediate | Flatten a stream-of-streams into one stream |
| `distinct()` | Intermediate | Remove duplicate elements |
| `peek()` | Intermediate | Run a side effect per element without changing the stream |
| `collect()` | Terminal | Gather stream elements into a collection/result |
| `forEach()` | Terminal | Run an action per element, return nothing |
| `reduce()` | Terminal | Combine all elements into a single value |
| `count()` | Terminal | Count the elements |
| `findFirst()` | Terminal | Return the first element (as `Optional`) |
| `allMatch()` | Terminal | `true` if every element matches a condition |
| `anyMatch()` | Terminal | `true` if at least one element matches a condition |

---

### `map()` — transform each element

```java
List<Integer> doubled = nums.stream()
        .map(n -> n * 2)
        .collect(Collectors.toList());
System.out.println(doubled);
```
**Input:** `[5, 3, 8, 3, 1, 9, 2]`
**Expected Output:** `[10, 6, 16, 6, 2, 18, 4]`

---

### `filter()` — keep only matching elements

```java
List<Integer> greaterThan3 = nums.stream()
        .filter(n -> n > 3)
        .collect(Collectors.toList());
System.out.println(greaterThan3);
```
**Input:** `[5, 3, 8, 3, 1, 9, 2]`
**Expected Output:** `[5, 8, 9]`

---

### `sorted()` — sort the elements

```java
List<Integer> ascending = nums.stream().sorted().collect(Collectors.toList());
List<Integer> descending = nums.stream().sorted(Comparator.reverseOrder()).collect(Collectors.toList());
System.out.println(ascending);
System.out.println(descending);
```
**Input:** `[5, 3, 8, 3, 1, 9, 2]`
**Expected Output:**
```
[1, 2, 3, 3, 5, 8, 9]
[9, 8, 5, 3, 3, 2, 1]
```
No-arg `sorted()` requires the elements to implement `Comparable` (Part 2); pass a `Comparator` for custom/reverse ordering.

---

### `flatMap()` — flatten a stream of streams

```java
List<List<Integer>> nested = List.of(List.of(1, 2), List.of(3, 4), List.of(5));
List<Integer> flat = nested.stream()
        .flatMap(List::stream)   // each inner List becomes its own stream, then all are merged into one
        .collect(Collectors.toList());
System.out.println(flat);
```
**Input:** `[[1, 2], [3, 4], [5]]`
**Expected Output:** `[1, 2, 3, 4, 5]`
Contrast with `map(List::stream)` alone, which would produce a `Stream<Stream<Integer>>` (still nested) — `flatMap` is specifically what merges the inner streams into one flat outer stream.

---

### `distinct()` — remove duplicates

```java
List<Integer> unique = nums.stream().distinct().collect(Collectors.toList());
System.out.println(unique);
```
**Input:** `[5, 3, 8, 3, 1, 9, 2]`
**Expected Output:** `[5, 3, 8, 1, 9, 2]`
Uniqueness is determined via `equals()` (Part 3 Q3) — the second `3` is dropped, and all other elements (already unique) keep their original relative order.

---

### `peek()` — side effect only, doesn't change the stream

```java
List<Integer> result = nums.stream()
        .peek(n -> System.out.println("Saw: " + n))  // just observes/logs — doesn't transform
        .filter(n -> n > 5)
        .collect(Collectors.toList());
System.out.println("Result: " + result);
```
**Input:** `[5, 3, 8, 3, 1, 9, 2]`
**Expected Output:**
```
Saw: 5
Saw: 3
Saw: 8
Saw: 3
Saw: 1
Saw: 9
Saw: 2
Result: [8, 9]
```
`peek()` is intended for debugging/logging only (Part 4 §10 Q11) — the elements passed downstream are exactly the same objects that came in, unlike `map()`.

---

### `collect()` — terminal: gather into a collection or custom result

```java
List<Integer> asList = nums.stream().collect(Collectors.toList());
Set<Integer> asSet = nums.stream().collect(Collectors.toSet());
String asCsv = nums.stream().map(String::valueOf).collect(Collectors.joining(", "));
System.out.println(asList);
System.out.println(asCsv);
```
**Input:** `[5, 3, 8, 3, 1, 9, 2]`
**Expected Output:**
```
[5, 3, 8, 3, 1, 9, 2]
5, 3, 8, 3, 1, 9, 2
```
`collect()` is the general-purpose terminal operation — it accepts any `Collector` strategy (Part 4 §6), not just plain list-building.

---

### `forEach()` — terminal: perform an action per element

```java
nums.stream().forEach(n -> System.out.print(n + " "));
```
**Input:** `[5, 3, 8, 3, 1, 9, 2]`
**Expected Output:** `5 3 8 3 1 9 2 `
`forEach()` returns `void` — use it purely for side effects (printing, adding to an external structure); use `collect()`/`map()` when you actually need a transformed result back.

---

### `reduce()` — terminal: combine all elements into one value

```java
int sum = nums.stream().reduce(0, Integer::sum);              // with an identity/starting value
Optional<Integer> max = nums.stream().reduce(Integer::max);    // without an identity — returns Optional
System.out.println(sum);
System.out.println(max.orElse(0));
```
**Input:** `[5, 3, 8, 3, 1, 9, 2]`
**Expected Output:**
```
31
9
```
The 2-arg form (`reduce(identity, accumulator)`) always returns a plain value (safe even on an empty stream, since it falls back to the identity). The 1-arg form (`reduce(accumulator)`) returns `Optional<T>` because an empty stream has no meaningful result to reduce to.

---

### `count()` — terminal: count the elements

```java
long total = nums.stream().count();
long evenCount = nums.stream().filter(n -> n % 2 == 0).count();
System.out.println(total);
System.out.println(evenCount);
```
**Input:** `[5, 3, 8, 3, 1, 9, 2]`
**Expected Output:**
```
7
2
```
Returns a `long`, not an `int` — consistent with `Collection.size()`-adjacent APIs that may in principle deal with very large counts.

---

### `findFirst()` — terminal: return the first matching element

```java
Optional<Integer> firstEven = nums.stream().filter(n -> n % 2 == 0).findFirst();
System.out.println(firstEven.orElse(-1));
```
**Input:** `[5, 3, 8, 3, 1, 9, 2]`
**Expected Output:** `8`
Returns `Optional<T>` — empty if nothing matched — forcing the caller to explicitly handle the "nothing found" case (`orElse`, `orElseThrow`, `ifPresent`) rather than risking a `null`. Short-circuits (Part 4 §10 Q7) — it stops as soon as the first match (`8`) is found, never even examining `3, 1, 9, 2` afterward.

---

### `allMatch()` — terminal: do ALL elements match?

```java
boolean allPositive = nums.stream().allMatch(n -> n > 0);
boolean allEven = nums.stream().allMatch(n -> n % 2 == 0);
System.out.println(allPositive);
System.out.println(allEven);
```
**Input:** `[5, 3, 8, 3, 1, 9, 2]`
**Expected Output:**
```
true
false
```
Short-circuits on the **first non-match** — for `allEven`, it stops the instant it hits `5` (the first odd number) and immediately returns `false`, without checking the rest. Note: `allMatch()` on an **empty** stream always returns `true` ("vacuous truth" — there's no element that *fails* to match).

---

### `anyMatch()` — terminal: does AT LEAST ONE element match?

```java
boolean hasNegative = nums.stream().anyMatch(n -> n < 0);
boolean hasGreaterThan8 = nums.stream().anyMatch(n -> n > 8);
System.out.println(hasNegative);
System.out.println(hasGreaterThan8);
```
**Input:** `[5, 3, 8, 3, 1, 9, 2]`
**Expected Output:**
```
false
true
```
Short-circuits on the **first match** — for `hasGreaterThan8`, it stops the instant it reaches `9` and returns `true` without checking `2`. (The sibling method `noneMatch()` — not explicitly listed above but worth knowing — is simply the logical negation of `anyMatch()`, returning `true` if **zero** elements match.)

---

*(Related content: general Java/TypeScript/Python coding questions are in file 17; RestAssured/API-testing-specific Java code is in file 18; Postman/JS testing patterns are in file 23.)*