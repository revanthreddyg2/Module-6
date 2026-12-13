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
```
from abc import ABC, abstractmethod

class Shape(ABC):
    @abstractmethod
    def calculate_area(self):
        pass

class Rectangle(Shape):
    def __init__(self):
        self.length = 10
        self.breadth = 5

    def calculate_area(self):
        area = self.length * self.breadth
        print("Rectangle Area:", area)

class Circle(Shape):
    def __init__(self):
        self.radius = 7

    def calculate_area(self):
        area = 3.14 * self.radius * self.radius
        print("Circle Area:", area)

r = Rectangle()
c = Circle()

r.calculate_area()
c.calculate_area()
```
## Output
<img width="674" height="361" alt="568240551-66db3278-87c0-403d-bd92-b0472f9962e1" src="https://github.com/user-attachments/assets/909c406d-d2ae-4a94-b629-5c8fe5da32fe" />

## Result

The Python program to implement an abstract class Shape with abstract method calculate_area and subclasses Rectangle and Circle was executed successfully and the output was verified.
