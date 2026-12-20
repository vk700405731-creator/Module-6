# 🐟 Method Overriding-Fish and Shark Class Inheritance in Python

## 🧠 AIM:
To write a Python program that demonstrates class inheritance by creating a parent class `Fish` with a method `type`, and a child class `Shark` that overrides the `type` method.

## 📋 ALGORITHM:

1. Define the `Fish` class with a method named `type()` that prints `"fish"`.
2. Define the `Shark` class as a subclass of `Fish`, and override the `type()` method to print `"shark"`.
3. Create an instance of the `Fish` class named `obj_goldfish`.
4. Create an instance of the `Shark` class named `obj_hammerhead`.
5. Use a `for` loop to iterate over both objects.
6. Within the loop, call the `type()` method using the loop variable.
7. Output will demonstrate method overriding: printing `"fish"` and `"shark"` accordingly.

## 💻 PROGRAM:
~~~python
# Program to demonstrate class inheritance and method overriding

class Fish:
    """Parent class representing a generic fish."""
    def type(self):
        print("fish")  # Default type for Fish

class Shark(Fish):
    """Child class representing a shark, inherits from Fish."""
    def type(self):
        print("shark")  # Overrides the type method

def main():
    # Create instances of Fish and Shark
    obj_goldfish = Fish()
    obj_hammerhead = Shark()

    # Iterate over both objects and call their type() method
    for obj in (obj_goldfish, obj_hammerhead):
        obj.type()  # Demonstrates method overriding

if __name__ == "__main__":
    main()
~~~
## OUTPUT
<img width="322" height="252" alt="image" src="https://github.com/user-attachments/assets/1ce68cd1-2a20-40d5-9dbc-4d94f5810efc" />

## RESULT
a Python program that demonstrates class inheritance by creating a parent class `Fish` with a method `type`, and a child class `Shark` that overrides the `type` method.
