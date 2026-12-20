# 🐍 Python OOP: Operator Overloading (Less Than `<`)

## 🎯 AIM

To write a Python program that demonstrates **operator overloading** by overloading the **less than (`<`)** operator using a custom class.

---

## 🧠 ALGORITHM

1. **Create Class `A`**:
   - Define the `__init__()` method to initialize the object with a value `a`.

2. **Overload the `<` Operator**:
   - Define the `__lt__()` method with logic:
     - If `self.a < o.a`, return `"ob1 is less than ob2"`
     - Else, return `"ob2 is less than ob1"`

3. **Create Objects**:
   - Instantiate two objects `ob1` and `ob2` with values.

4. **Use `<` Operator**:
   - Use `print(ob1 < ob2)` to trigger the overloaded behavior.

---

## 💻 Program
~~~python
class Point:
   def __init__(self, x=0, y=0):
       self.x = x
       self.y = y
   def __add__(self, other):
       return Point(self.x + other.x, self.y + other.y)
# Creating two points
p1 = Point(1, 2)
p2 = Point(3, 4)
# Adding points using the overloaded + operator
p3 = p1 + p2
print((p3.x, p3.y)) # Output: (4, 6)
~~~
## Output
<img width="470" height="218" alt="image" src="https://github.com/user-attachments/assets/365d1ee0-4298-42d9-b8c0-fcc6377bd0d5" />

## Result
 a Python program that demonstrates **operator overloading** by overloading the **less than (`<`)** operator using a custom class.
