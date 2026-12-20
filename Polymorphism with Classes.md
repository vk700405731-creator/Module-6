# # 🐍 Python OOP: Polymorphism with Classes

## 🎯 AIM

To create two specific classes — `Beans` and `Mango`. Then, create a **generic function** that can accept any object and determine its **type** (Fruit or Vegetable) and **color**, using polymorphism.

---

## 🧠 ALGORITHM

1. **Create Class `Beans`**:
   - Define `type()` method that prints `"Vegetable"`.
   - Define `color()` method that prints `"Green"`.

2. **Create Class `Mango`**:
   - Define `type()` method that prints `"Fruit"`.
   - Define `color()` method that prints `"Yellow"`.

3. **Define Generic Function `func(obj)`**:
   - Call `obj.type()` and `obj.color()` — this works with both `Beans` and `Mango` objects, showcasing **polymorphism**.

4. **Create Objects**:
   - Instantiate `Beans` and `Mango`.
   - Pass them to `func()` and execute the program.

---

## 💻 Program
~~~python
# Polymorphism Example: Beans and Mango

class Beans:
    """Represents a vegetable: Beans"""
    def type(self):
        print("Vegetable")
    
    def color(self):
        print("Green")


class Mango:
    """Represents a fruit: Mango"""
    def type(self):
        print("Fruit")
    
    def color(self):
        print("Yellow")


def func(obj):
    """
    Generic function that accepts any object
    and calls its type() and color() methods.
    Demonstrates polymorphism.
    """
    # Ensure the object has required methods
    if not (hasattr(obj, 'type') and callable(getattr(obj, 'type'))):
        raise AttributeError("Object must have a callable 'type' method.")
    if not (hasattr(obj, 'color') and callable(getattr(obj, 'color'))):
        raise AttributeError("Object must have a callable 'color' method.")
    
    # Call methods
    obj.type()
    obj.color()


if __name__ == "__main__":
    # Create objects
    beans_obj = Beans()
    mango_obj = Mango()

    print("Beans Object:")
    func(beans_obj)  # Works for Beans

    print("\nMango Object:")
    func(mango_obj)  # Works for Mango
~~~
## Output
<img width="301" height="356" alt="image" src="https://github.com/user-attachments/assets/fe2e97ff-7fb9-4496-b758-1b4c2bc35f5a" />

## Result
two specific classes — `Beans` and `Mango`. Then, create a **generic function** that can accept any object and determine its **type** (Fruit or Vegetable) and **color**, using polymorphism.
