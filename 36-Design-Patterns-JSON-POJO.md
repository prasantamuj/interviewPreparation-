# 36. Design Patterns, POJO & JSON Handling — Java, Python, TypeScript

*Quick-reference guide: creational design patterns (Singleton, Factory Method, Abstract Factory, Prototype, Builder), POJO, and JSON object/array construction — each with minimal working code in Java, Python, and TypeScript, plus input/expected output.*

---

## 1. What is a Design Pattern?

**Answer:** A design pattern is a general, reusable, proven solution to a commonly occurring problem in software design — not finished code, but a template/approach you adapt to your specific situation. Patterns are typically grouped into three families (Gang of Four classification):
- **Creational** — how objects are created (Singleton, Factory Method, Abstract Factory, Prototype, Builder — covered below).
- **Structural** — how objects/classes are composed (Adapter, Decorator, Facade, Composite).
- **Behavioral** — how objects communicate/interact (Observer, Strategy, Command, State).
Patterns exist because certain design problems (controlling instantiation, decoupling object creation from usage, composing behavior) recur across unrelated projects, and giving them a shared name/vocabulary lets engineers communicate a whole design approach in one word ("just use a Factory here") instead of re-explaining the mechanics each time.

---

## 2. What is a "Creational" (Building) Pattern?

**Answer:** Creational patterns are the specific sub-family of design patterns concerned purely with **object creation** — deciding *how* and *when* objects get instantiated, so that object-creation logic is decoupled from the code that uses the objects. This matters because naked `new SomeClass()` calls scattered everywhere make it hard to change how objects are constructed later (e.g. switching from one implementation to another, enforcing a single shared instance, or building a complex object step-by-step) without touching every call site. The five classic creational patterns — **Singleton, Factory Method, Abstract Factory, Prototype, and Builder** — each solve a different flavor of that same underlying problem, covered individually below.

---

## 3. Singleton Pattern

**Answer:** Ensures a class has **exactly one instance** across the application, with a single global access point to it. Used for shared resources where having more than one instance would be wasteful or incorrect (a configuration manager, a connection pool, a logger).

**Java:**
```java
public class Singleton {
    private static final Singleton INSTANCE = new Singleton();
    private int counter = 0;
    private Singleton() {}
    public static Singleton getInstance() { return INSTANCE; }
    public void increment() { counter++; }
    public int getCounter() { return counter; }
}

// Usage
Singleton.getInstance().increment();
Singleton.getInstance().increment();
System.out.println(Singleton.getInstance().getCounter());
```
**Input:** two calls to `increment()` via `getInstance()`.
**Expected Output:** `2`

**Python:**
```python
class Singleton:
    _instance = None
    def __new__(cls):
        if cls._instance is None:
            cls._instance = super().__new__(cls)
            cls._instance.counter = 0
        return cls._instance
    def increment(self):
        self.counter += 1

Singleton().increment()
Singleton().increment()
print(Singleton().counter)
```
**Input:** two calls to `increment()`.
**Expected Output:** `2`

**TypeScript:**
```typescript
class Singleton {
    private static instance: Singleton;
    private counter = 0;
    private constructor() {}
    static getInstance(): Singleton {
        if (!Singleton.instance) Singleton.instance = new Singleton();
        return Singleton.instance;
    }
    increment() { this.counter++; }
    getCounter() { return this.counter; }
}

Singleton.getInstance().increment();
Singleton.getInstance().increment();
console.log(Singleton.getInstance().getCounter());
```
**Input:** two calls to `increment()`.
**Expected Output:** `2`

---

## 4. Factory Method Pattern

**Answer:** Defines a method for creating an object, but lets subclasses (or a parameter) decide *which concrete class* to instantiate — the calling code depends only on a common interface, not on concrete classes directly. Used when a class can't anticipate which exact type of object it needs to create ahead of time.

**Java:**
```java
interface Shape { String draw(); }
class Circle implements Shape { public String draw() { return "Circle"; } }
class Square implements Shape { public String draw() { return "Square"; } }

class ShapeFactory {
    static Shape create(String type) {
        return type.equals("circle") ? new Circle() : new Square();
    }
}

// Usage
System.out.println(ShapeFactory.create("circle").draw());
```
**Input:** `"circle"`
**Expected Output:** `Circle`

**Python:**
```python
class Circle:
    def draw(self): return "Circle"
class Square:
    def draw(self): return "Square"

def shape_factory(shape_type):
    return Circle() if shape_type == "circle" else Square()

print(shape_factory("circle").draw())
```
**Input:** `"circle"`
**Expected Output:** `Circle`

**TypeScript:**
```typescript
interface Shape { draw(): string; }
class Circle implements Shape { draw() { return "Circle"; } }
class Square implements Shape { draw() { return "Square"; } }

function shapeFactory(type: string): Shape {
    return type === "circle" ? new Circle() : new Square();
}

console.log(shapeFactory("circle").draw());
```
**Input:** `"circle"`
**Expected Output:** `Circle`

---

## 5. Abstract Factory Pattern

**Answer:** A "factory of factories" — provides an interface for creating **families of related objects** without specifying their concrete classes, ensuring the objects produced together are compatible (e.g. a UI toolkit producing a matching Button + Checkbox for either "Light" or "Dark" theme, never mixing themes). Factory Method creates *one* product; Abstract Factory creates a *related set*.

**Java:**
```java
interface Button { String render(); }
interface Checkbox { String render(); }
class LightButton implements Button { public String render() { return "LightButton"; } }
class LightCheckbox implements Checkbox { public String render() { return "LightCheckbox"; } }

interface GUIFactory { Button createButton(); Checkbox createCheckbox(); }
class LightFactory implements GUIFactory {
    public Button createButton() { return new LightButton(); }
    public Checkbox createCheckbox() { return new LightCheckbox(); }
}

// Usage
GUIFactory factory = new LightFactory();
System.out.println(factory.createButton().render() + ", " + factory.createCheckbox().render());
```
**Input:** `LightFactory` selected.
**Expected Output:** `LightButton, LightCheckbox`

**Python:**
```python
class LightButton:
    def render(self): return "LightButton"
class LightCheckbox:
    def render(self): return "LightCheckbox"

class LightFactory:
    def create_button(self): return LightButton()
    def create_checkbox(self): return LightCheckbox()

factory = LightFactory()
print(f"{factory.create_button().render()}, {factory.create_checkbox().render()}")
```
**Input:** `LightFactory` selected.
**Expected Output:** `LightButton, LightCheckbox`

**TypeScript:**
```typescript
interface Button { render(): string; }
interface Checkbox { render(): string; }
class LightButton implements Button { render() { return "LightButton"; } }
class LightCheckbox implements Checkbox { render() { return "LightCheckbox"; } }

interface GUIFactory { createButton(): Button; createCheckbox(): Checkbox; }
class LightFactory implements GUIFactory {
    createButton() { return new LightButton(); }
    createCheckbox() { return new LightCheckbox(); }
}

const factory: GUIFactory = new LightFactory();
console.log(`${factory.createButton().render()}, ${factory.createCheckbox().render()}`);
```
**Input:** `LightFactory` selected.
**Expected Output:** `LightButton, LightCheckbox`

---

## 6. Prototype Pattern

**Answer:** Creates new objects by **cloning an existing object** (a "prototype") rather than instantiating from scratch — useful when object creation is expensive, or you need a copy with the same state as an existing object as a starting point, without depending on that object's concrete class/constructor.

**Java:**
```java
class Point implements Cloneable {
    int x, y;
    Point(int x, int y) { this.x = x; this.y = y; }
    public Point clone() {
        try { return (Point) super.clone(); } catch (CloneNotSupportedException e) { throw new RuntimeException(e); }
    }
}

// Usage
Point p1 = new Point(3, 4);
Point p2 = p1.clone();
p2.x = 99;
System.out.println(p1.x + "," + p1.y + " | " + p2.x + "," + p2.y);
```
**Input:** clone `Point(3,4)`, then set clone's `x` to `99`.
**Expected Output:** `3,4 | 99,4`

**Python:**
```python
import copy

class Point:
    def __init__(self, x, y):
        self.x, self.y = x, y

p1 = Point(3, 4)
p2 = copy.copy(p1)
p2.x = 99
print(f"{p1.x},{p1.y} | {p2.x},{p2.y}")
```
**Input:** clone `Point(3,4)`, then set clone's `x` to `99`.
**Expected Output:** `3,4 | 99,4`

**TypeScript:**
```typescript
class Point {
    constructor(public x: number, public y: number) {}
    clone(): Point { return new Point(this.x, this.y); }
}

const p1 = new Point(3, 4);
const p2 = p1.clone();
p2.x = 99;
console.log(`${p1.x},${p1.y} | ${p2.x},${p2.y}`);
```
**Input:** clone `Point(3,4)`, then set clone's `x` to `99`.
**Expected Output:** `3,4 | 99,4`

---

## 7. Builder Pattern

**Answer:** Separates the construction of a complex object (with many optional fields/parts) from its final representation, building it up **step by step** via a fluent chain of calls, avoiding a constructor with a huge number of parameters (a "telescoping constructor"). Especially useful when many fields are optional and constructor-overload combinations would explode.

**Java:**
```java
class Pizza {
    private final String size;
    private final boolean cheese;
    private Pizza(Builder b) { this.size = b.size; this.cheese = b.cheese; }
    public String describe() { return size + (cheese ? " with cheese" : " no cheese"); }

    static class Builder {
        private String size = "medium";
        private boolean cheese = false;
        Builder size(String s) { this.size = s; return this; }
        Builder cheese(boolean c) { this.cheese = c; return this; }
        Pizza build() { return new Pizza(this); }
    }
}

// Usage
Pizza pizza = new Pizza.Builder().size("large").cheese(true).build();
System.out.println(pizza.describe());
```
**Input:** `.size("large").cheese(true)`
**Expected Output:** `large with cheese`

**Python:**
```python
class Pizza:
    def __init__(self, size="medium", cheese=False):
        self.size, self.cheese = size, cheese
    def describe(self):
        return f"{self.size} {'with cheese' if self.cheese else 'no cheese'}"

class PizzaBuilder:
    def __init__(self):
        self._size, self._cheese = "medium", False
    def size(self, s): self._size = s; return self
    def cheese(self, c): self._cheese = c; return self
    def build(self): return Pizza(self._size, self._cheese)

pizza = PizzaBuilder().size("large").cheese(True).build()
print(pizza.describe())
```
**Input:** `.size("large").cheese(True)`
**Expected Output:** `large with cheese`

**TypeScript:**
```typescript
class Pizza {
    constructor(public size: string, public cheese: boolean) {}
    describe() { return `${this.size} ${this.cheese ? "with cheese" : "no cheese"}`; }
}

class PizzaBuilder {
    private size = "medium";
    private cheese = false;
    setSize(s: string) { this.size = s; return this; }
    setCheese(c: boolean) { this.cheese = c; return this; }
    build() { return new Pizza(this.size, this.cheese); }
}

const pizza = new PizzaBuilder().setSize("large").setCheese(true).build();
console.log(pizza.describe());
```
**Input:** `.setSize("large").setCheese(true)`
**Expected Output:** `large with cheese`

---

## 8. What is a POJO?

**Answer:** POJO = **Plain Old Java Object** — a simple Java object with no special restrictions, not required to extend any particular class or implement any particular interface, and not tied to any framework (no mandatory annotations, no framework-specific base class). It typically just holds private fields plus public getters/setters (and optionally a constructor, `equals()`/`hashCode()`/`toString()`), used to represent data. The term exists specifically to contrast with heavyweight, framework-coupled objects (e.g. old-style EJB classes that had to implement specific interfaces) — a POJO is portable, easy to test in isolation, and has no hidden framework dependency. The equivalent concept in Python is typically just a plain class or `dataclass`; in TypeScript, a plain `class` or `interface`.

**Java (POJO):**
```java
public class User {
    private String name;
    private int age;
    public User(String name, int age) { this.name = name; this.age = age; }
    public String getName() { return name; }
    public int getAge() { return age; }
    @Override public String toString() { return name + " (" + age + ")"; }
}

// Usage
User u = new User("Asha", 30);
System.out.println(u);
```
**Input:** `new User("Asha", 30)`
**Expected Output:** `Asha (30)`

**Python (equivalent — dataclass):**
```python
from dataclasses import dataclass

@dataclass
class User:
    name: str
    age: int

u = User("Asha", 30)
print(f"{u.name} ({u.age})")
```
**Input:** `User("Asha", 30)`
**Expected Output:** `Asha (30)`

**TypeScript (equivalent — plain class):**
```typescript
class User {
    constructor(public name: string, public age: number) {}
    toString() { return `${this.name} (${this.age})`; }
}

const u = new User("Asha", 30);
console.log(u.toString());
```
**Input:** `new User("Asha", 30)`
**Expected Output:** `Asha (30)`

---

## 9. How to create a JSON Object from a String?

**Answer:** Parse a JSON-formatted string into an in-memory object you can read fields from. In Java this is commonly done with the `org.json` library's `JSONObject(String)` constructor (or Jackson/Gson in larger projects); Python's built-in `json` module does this natively; TypeScript/JavaScript has `JSON.parse()` built in.

**Java (using `org.json`):**
```java
import org.json.JSONObject;

String jsonString = "{\"name\":\"Asha\",\"age\":30}";
JSONObject obj = new JSONObject(jsonString);
System.out.println(obj.getString("name") + " is " + obj.getInt("age"));
```
**Input:** `"{\"name\":\"Asha\",\"age\":30}"`
**Expected Output:** `Asha is 30`

**Python:**
```python
import json

json_string = '{"name": "Asha", "age": 30}'
obj = json.loads(json_string)
print(f"{obj['name']} is {obj['age']}")
```
**Input:** `'{"name": "Asha", "age": 30}'`
**Expected Output:** `Asha is 30`

**TypeScript:**
```typescript
const jsonString = '{"name": "Asha", "age": 30}';
const obj = JSON.parse(jsonString);
console.log(`${obj.name} is ${obj.age}`);
```
**Input:** `'{"name": "Asha", "age": 30}'`
**Expected Output:** `Asha is 30`

---

## 10. How to create a JSONArray of JSONObjects in Java (and the equivalent in Python/TypeScript)?

**Answer:** Build a `JSONArray`, then `put()` individual `JSONObject`s into it (Java `org.json`), producing a JSON array of objects — the same shape Python builds as a `list` of `dict`s serialized via `json.dumps`, and TypeScript builds as an `array` of objects serialized via `JSON.stringify`.

**Java (using `org.json`):**
```java
import org.json.JSONArray;
import org.json.JSONObject;

JSONObject user1 = new JSONObject();
user1.put("name", "Asha");
user1.put("age", 30);

JSONObject user2 = new JSONObject();
user2.put("name", "Rahul");
user2.put("age", 25);

JSONArray users = new JSONArray();
users.put(user1);
users.put(user2);

System.out.println(users.toString());
```
**Input:** two users — `("Asha", 30)`, `("Rahul", 25)`.
**Expected Output:** `[{"name":"Asha","age":30},{"name":"Rahul","age":25}]`

**Python:**
```python
import json

users = [
    {"name": "Asha", "age": 30},
    {"name": "Rahul", "age": 25}
]
print(json.dumps(users))
```
**Input:** two users — `("Asha", 30)`, `("Rahul", 25)`.
**Expected Output:** `[{"name": "Asha", "age": 30}, {"name": "Rahul", "age": 25}]`

**TypeScript:**
```typescript
const users = [
    { name: "Asha", age: 30 },
    { name: "Rahul", age: 25 }
];
console.log(JSON.stringify(users));
```
**Input:** two users — `("Asha", 30)`, `("Rahul", 25)`.
**Expected Output:** `[{"name":"Asha","age":30},{"name":"Rahul","age":25}]`