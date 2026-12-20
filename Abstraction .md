# 🐍 Python OOP: Abstract Class & Method Example

## 🎯 AIM

To create an **abstract class** named `Shape` with an **abstract method** `calculate_area`, and implement this method in two subclasses: `Rectangle` and `Circle`.

---

## 🧠 ALGORITHM

1. **Import ABC module**:
   - Use `from abc import ABC, abstractmethod` to define abstract classes and methods.

2. **Create Abstract Class `Shape`**:
   - Define an abstract method `calculate_area()` with `@abstractmethod`.

3. **Create Subclass `Rectangle`**:
   - Set default values for `length` and `breadth`.
   - Override `calculate_area()` to compute the rectangle area.

4. **Create Subclass `Circle`**:
   - Set default value for `radius`.
   - Override `calculate_area()` to compute the circle area.

5. **Create Objects & Call Methods**:
   - Instantiate `Rectangle` and `Circle`.
   - Call their `calculate_area()` methods.

---

## 💻 Program
~~~python
from abc import ABC, abstractmethod
import math

# Abstract base class
class Shape(ABC):
    @abstractmethod
    def calculate_area(self):
        """Abstract method to calculate area of the shape."""
        pass

# Rectangle subclass
class Rectangle(Shape):
    def __init__(self, length=1.0, breadth=1.0):
        # Input validation
        if length <= 0 or breadth <= 0:
            raise ValueError("Length and breadth must be positive numbers.")
        self.length = length
        self.breadth = breadth

    def calculate_area(self):
        """Calculate area of rectangle."""
        return self.length * self.breadth

# Circle subclass
class Circle(Shape):
    def __init__(self, radius=1.0):
        # Input validation
        if radius <= 0:
            raise ValueError("Radius must be a positive number.")
        self.radius = radius

    def calculate_area(self):
        """Calculate area of circle."""
        return math.pi * (self.radius ** 2)

# Main program
if __name__ == "__main__":
    try:
        # Create Rectangle object
        rect = Rectangle(length=5, breadth=3)
        print(f"Rectangle Area: {rect.calculate_area():.2f}")

        # Create Circle object
        circ = Circle(radius=4)
        print(f"Circle Area: {circ.calculate_area():.2f}")

    except ValueError as e:
        print(f"Error: {e}")
~~~
## Output
<img width="378" height="248" alt="image" src="https://github.com/user-attachments/assets/b87384d8-9d1a-498f-b5b5-43f8fbb74e53" />

## Result
an **abstract class** named `Shape` with an **abstract method** `calculate_area`, and implement this method in two subclasses: `Rectangle` and `Circle`.
