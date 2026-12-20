# 🐍 Python OOP: Encapsulation with Private Members

## 🎯 AIM

To implement **Encapsulation** in Python by defining a class `Rectangle` with **private member variables** `__length` and `__breadth`.

---

## 🧠 ALGORITHM

1. **Define the Class**:
   - Create a class `Rectangle` with two private attributes: `__length` and `__breadth`.

2. **Initialize Variables**:
   - Use the `__init__()` constructor to set initial values for `__length` and `__breadth`.

3. **Print Values**:
   - Display the private variables from within the class to demonstrate access.

4. **Instantiate the Object**:
   - Create an object of the `Rectangle` class to trigger the constructor.

---

## 💻 Program
~~~python
# Encapsulation Example: Rectangle class
# Private attributes: __length and __breadth

class Rectangle:
    def __init__(self, length, breadth):
        # Private attributes (name mangling will occur)
        self.__length = length
        self.__breadth = breadth
        
        # Display private variables from within the class
        print(f"Rectangle created with length = {self.__length} and breadth = {self.__breadth}")

    # Getter for length
    def get_length(self):
        return self.__length

    # Setter for length with validation
    def set_length(self, length):
        if length > 0:
            self.__length = length
        else:
            print("Length must be positive.")

    # Getter for breadth
    def get_breadth(self):
        return self.__breadth

    # Setter for breadth with validation
    def set_breadth(self, breadth):
        if breadth > 0:
            self.__breadth = breadth
        else:
            print("Breadth must be positive.")

    # Method to calculate area
    def area(self):
        return self.__length * self.__breadth


# Instantiate the object
try:
    rect = Rectangle(10, 5)  # Constructor triggers display

    # Access private variables via getters
    print("Length (via getter):", rect.get_length())
    print("Breadth (via getter):", rect.get_breadth())

    # Modify values via setters
    rect.set_length(15)
    rect.set_breadth(8)

    # Display updated values
    print("Updated Length:", rect.get_length())
    print("Updated Breadth:", rect.get_breadth())

    # Calculate and display area
    print("Area of Rectangle:", rect.area())

except Exception as e:
    print("Error:", e)
~~~
## Output
<img width="561" height="338" alt="image" src="https://github.com/user-attachments/assets/b246b8cb-260f-4184-b44e-f29e30cc0aea" />

## Result
**Encapsulation** in Python by defining a class `Rectangle` with **private member variables** `__length` and `__breadth`.
