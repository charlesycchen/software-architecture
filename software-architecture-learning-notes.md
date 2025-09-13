# Design Principles

## SOLID Principles

### Single Responsibility Principle (SRP)
> A module should be responsible to one, and only one, actor.

- That word “cohesive” implies the SRP. Cohesion is the force that binds together the code responsible to a single actor.
- Each module has one reason to change.
- It focuses on the responsibilities of a class, ensuring that a class has only one reason to change.

### Liskov Substitution Principle (LSP)
Introduced by Barbara Liskov (1987):
> If S is a subtype of T, then objects of type T may be replaced with objects of type S without altering any desirable property of the program (correctness, task performed, etc.).

In simpler words:\
If you use a derived class (S) anywhere a base class (T) is expected, the program should still work as intended.

#### In C++
Use base class and `virtual` methods properly as an interface.

LSP-Compliant Example:
```cpp
class Shape {
public:
    virtual int getArea() const = 0;
    virtual ~Shape() = default;
};

class Rectangle : public Shape {
public:
    Rectangle(int w, int h) : width(w), height(h) {}
    int getArea() const override { return width * height; }
private:
    int width, height;
};

class Square : public Shape {
public:
    Square(int s) : side(s) {}
    int getArea() const override { return side * side; }
private:
    int side;
};

void printArea(const Shape& s) {
    std::cout << "Area: " << s.getArea() << "\n";
}

int main() {
    Rectangle r(5, 10);
    Square s(7);
    printArea(r);  // ✅ works
    printArea(s);  // ✅ works
}
```

#### In C
Simulate interface with "function table (`struct` with members of function pointers)".

LSP-Compliant Example:
```cpp
#include <stdio.h>

typedef struct Shape {
    int (*get_area)(struct Shape* self);
} Shape;

typedef struct {
    Shape base;
    int width;
    int height;
} Rectangle;

int rectangle_area(Shape* self) {
    Rectangle* r = (Rectangle*)self;
    return r->width * r->height;
}

Rectangle make_rectangle(int w, int h) {
    Rectangle r = { { rectangle_area }, w, h };
    return r;
}

typedef struct {
    Shape base;
    int side;
} Square;

int square_area(Shape* self) {
    Square* s = (Square*)self;
    return s->side * s->side;
}

Square make_square(int s) {
    Square sq = { { square_area }, s };
    return sq;
}

void print_area(Shape* shape) {
    printf("Area = %d\n", shape->get_area(shape));
}

int main() {
    Rectangle r = make_rectangle(5, 10);
    Square s = make_square(7);

    print_area((Shape*)&r); // ✅ works
    print_area((Shape*)&s); // ✅ works
}
```

### Interface Segragation Principle (ISP)
- In general, it is harmful to depend on modules that contain more than you need.
- If a module has cohesive functionality, it’s fine to keep them together. Group modules by "responsibility" to prevent from fragmenting modules too much.
- Each client depends only on what it needs.
- It focuses on the design of interfaces, ensuring that they are not bloated with unnecessary methods, and clients don't depend on methods they don't need.
