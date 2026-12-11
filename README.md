C++ FRIEND FUNCTIONS
& OPERATOR OVERLOADING
 
1. Learning Objectives
After studying this guide, you should be able to:
•	Explain why a class may declare a function as a friend.
•	Distinguish a friend function from a member function.
•	Overload arithmetic, comparison, stream, and unary operators.
•	Choose between a member operator and a non-member operator.
•	Write readable operator overloads that preserve the familiar meaning of each operator.
2. What Is a Friend Function?
A friend function is an ordinary non-member function that is granted access to the private and protected members of a class. It is declared inside the class using the keyword friend, but it is usually defined outside the class.
Basic syntax
#include <iostream>

class Box {
private:
    int length;

public:
    explicit Box(int value) : length(value) {}
    friend void showLength(const Box& box);
};

void showLength(const Box& box) {
    std::cout << box.length << '\\n';
}

 
Figure 1: A friend function can access private members; a non-friend function cannot.
Important points
•	A friend function is called like a normal function: `showLength(box)`.
•	It is not a member function and has no implicit `this` pointer.
•	It is not called using the member-access operator (`box.showLength()`).
•	Friendship must be explicitly granted by the class.
•	Friendship is not automatically inherited, mutual, or transitive.
•	Use friendship carefully because it creates a close relationship between a function and a class.
 
Figure 2: Friendship is not inherited, mutual, or transitive.
3. What Is Operator Overloading?
Operator overloading allows an existing C++ operator to work with user-defined data types. For example, a programmer can define how the + operator combines two Complex objects.
Complex result = first + second;

// This can be more readable than:
Complex result = first.add(second);

General syntax
// Member operator
class Type {
public:
    Type operator+(const Type& other) const;
};

// Non-member operator
class Type {
public:
    friend Type operator+(const Type& left, const Type& right);
};

For a member overload, a + b is interpreted as a.operator+(b). For a non-member overload, it is interpreted as operator+(a, b). The compiler selects a valid overload using normal overload-resolution rules.
 
Figure 3: How the compiler interprets a + b for member and non-member overloads.
4. Friend Functions and Operators Together
A friend operator is useful when an operator should be a non-member function but still needs access to private class data. A common example is the stream insertion operator <<.
friend std::ostream& operator<<(std::ostream& out,
                                const Student& student);

In the expression std::cout << student, the left operand is an output stream, not a Student object. Therefore, a non-member operator is the natural design. Declaring it as a friend allows it to read private Student data. Returning the stream by reference supports chained output.
 
Figure 4: Returning the stream by reference allows chained output.
5. Complete C++ Examples
Example 1 — Basic Friend Function
This example calculates the area of a rectangle. The friend function area() reads the private width and height members.
#include <iostream>

class Rectangle {
private:
    double width;
    double height;

public:
    Rectangle(double w, double h) : width(w), height(h) {}
    friend double area(const Rectangle& rectangle);
};

double area(const Rectangle& rectangle) {
    return rectangle.width * rectangle.height;
}

int main() {
    Rectangle room(5.0, 3.0);
    std::cout << "Area: " << area(room) << '\\n';
    return 0;
}

**Expected output**
Area: 15

Example 2 — Overloading + as a Member Function
The + operator adds the meter values of two Distance objects. Here, operator+ is a member function.
#include <iostream>

class Distance {
private:
    int meters;

public:
    explicit Distance(int m = 0) : meters(m) {}

    Distance operator+(const Distance& other) const {
        return Distance(meters + other.meters);
    }

    void display() const {
        std::cout << meters << " meters\\n";
    }
};

int main() {
    Distance d1(12), d2(8);
    Distance total = d1 + d2;
    std::cout << "Total distance: ";
    total.display();
    return 0;
}

**Expected output**
Total distance: 20 meters

Example 3 — Overloading + as a Friend Function
This example performs the same addition as Example 2, but operator+ is a non-member friend function. Both operands are explicit parameters.
#include <iostream>

class Distance {
private:
    int meters;

public:
    explicit Distance(int m = 0) : meters(m) {}
    friend Distance operator+(const Distance& left,
                              const Distance& right);

    void display() const {
        std::cout << meters << " meters\\n";
    }
};

Distance operator+(const Distance& left, const Distance& right) {
    return Distance(left.meters + right.meters);
}

int main() {
    Distance d1(12), d2(8);
    Distance total = d1 + d2;
    std::cout << "Total distance: ";
    total.display();
    return 0;
}

**Expected output**
Total distance: 20 meters

Example 4 — Overloading << and >>
The extraction operator >> reads the coordinates of a Point, while the insertion operator << displays them. Both are friend functions because they need access to private coordinates.
#include <iostream>

class Point {
private:
    int x;
    int y;

public:
    Point(int xValue = 0, int yValue = 0) : x(xValue), y(yValue) {}

    friend std::ostream& operator<<(std::ostream& out, const Point& point);
    friend std::istream& operator>>(std::istream& in, Point& point);
};

std::ostream& operator<<(std::ostream& out, const Point& point) {
    out << '(' << point.x << ", " << point.y << ')';
    return out;
}

std::istream& operator>>(std::istream& in, Point& point) {
    in >> point.x >> point.y;
    return in;
}

int main() {
    Point p;
    std::cout << "Enter x and y: ";
    if (std::cin >> p) {
        std::cout << "Point = " << p << '\\n';
    } else {
        std::cerr << "Invalid input.\\n";
        return 1;
    }
    return 0;
}

**Example run**
Enter x and y: 4 9
Point = (4, 9)

The stream is returned by reference so that operations can be chained and normal stream behavior is preserved.
Example 5 — Comparison Operators
This example overloads == and < to compare two Temperature objects by their Celsius values.
#include <iostream>

class Temperature {
private:
    double celsius;

public:
    explicit Temperature(double value) : celsius(value) {}

    friend bool operator==(const Temperature& left,
                           const Temperature& right) {
        return left.celsius == right.celsius;
    }

    friend bool operator<(const Temperature& left,
                          const Temperature& right) {
        return left.celsius < right.celsius;
    }
};

int main() {
    Temperature morning(18.5), evening(22.0);
    std::cout << std::boolalpha;
    std::cout << "Same temperature? " << (morning == evening) << '\\n';
    std::cout << "Morning is cooler? " << (morning < evening) << '\\n';
    return 0;
}

**Expected output**
Same temperature? false
Morning is cooler? true

Note: Direct equality comparison of floating-point values can be affected by rounding. Real applications may need an appropriate tolerance.
Example 6 — Prefix and Postfix Decrement
Prefix decrement changes the value first and returns the updated object. Postfix decrement returns the old value and then changes the object. The unused int parameter distinguishes postfix from prefix.
#include <iostream>

class Counter {
private:
    int value;

public:
    explicit Counter(int start = 0) : value(start) {}

    // Prefix decrement: --counter
    Counter& operator--() {
        --value;
        return *this;
    }

    // Postfix decrement: counter--
    Counter operator--(int) {
        Counter oldValue(*this);
        --value;
        return oldValue;
    }

    friend std::ostream& operator<<(std::ostream& out,
                                    const Counter& counter) {
        return out << counter.value;
    }
};

int main() {
    Counter count(5);
    std::cout << "Initial: " << count << '\\n';
    std::cout << "Postfix result: " << count-- << '\\n';
    std::cout << "After postfix: " << count << '\\n';
    std::cout << "Prefix result: " << --count << '\\n';
    return 0;
}

**Expected output**
Initial: 5
Postfix result: 5
After postfix: 4
Prefix result: 3

 
Figure 5: Order of operations in postfix and prefix decrement.
6. Build and Run
Compile one example from the repository root using g++:
g++ -std=c++17 -Wall -Wextra -pedantic examples/01_friend_function.cpp -o friend_demo
./friend_demo

Change the source filename to compile another example. On Windows, run friend_demo.exe if needed. The -std=c++17 option selects the C++17 language standard, while the warning flags help identify common programming issues.
7. Important Rules and Limitations
•	You cannot create new operators; you can only overload existing C++ operators.
•	You cannot change an operator's precedence, associativity, or number of operands.
•	At least one operand must be a user-defined type (or a type involving one).
•	Operators such as `::`, `.`, `.*`, `?:`, and `sizeof` cannot be overloaded.
•	Some operators, including `=`, `[]`, `()`, and `->`, must be overloaded as member functions.
•	Operator overloading should preserve the operator's familiar meaning. For example, `+` should normally combine values.
•	Use const references for read-only class operands to avoid unnecessary copies.
•	A friend declaration grants access; it does not make the function a class member.
8. Member Operator vs Friend/Non-member Operator
Feature	Member operator	Friend / non-member operator
Declaration	Declared inside the class as a member.	Defined outside the class; may be declared friend.
Left operand	The left operand is the current class object.	Both operands are explicit parameters.
Private access	Can directly access private members.	Can access private members if friendship is granted.
Stream insertion	Not suitable for the usual `cout << object` form.	Natural choice for `cout << object`.
Symmetry	May be less flexible when the left operand needs conversion.	Often more flexible for symmetric operations.
**Rule of thumb:** use a member operator when the left operand naturally is the current object. Use a non-member operator when symmetry matters or when the left operand is another type, as with stream insertion.
9. Practice Tasks
1.	Create a `Complex` class and overload `+` using a friend function.
2.	Add `-` and `*` operators to the `Complex` class.
3.	Overload `!=` for a `Student` class.
4.	Create a `Time` class and overload `<<` to print hours and minutes.
5.	Overload prefix and postfix `++` for a `Counter` class.
6.	Explain why `operator<<` is generally implemented as a non-member function.
10. Conclusion
Friend functions provide controlled access to a class's private and protected members without becoming class members. Operator overloading allows user-defined objects to work naturally with familiar C++ operators. By completing these examples, learners can understand when to use member and non-member operators and how to write clear, reusable C++ code.
11. References
•	cppreference — Friend declaration: https://en.cppreference.com/w/cpp/language/friend
•	cppreference — Operator overloading: https://en.cppreference.com/w/cpp/language/operators
•	cppreference — Operator precedence: https://en.cppreference.com/w/cpp/language/operator_precedence
•	C++ Core Guidelines: https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines
•	LearnCpp — Overloading operators: https://www.learncpp.com/
