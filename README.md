1. Learning Objectives
 
After studying this guide, you should be able to:

•	Explain why a class may declare a function as a friend.

•	Distinguish a friend function from a member function.

•	Overload arithmetic, comparison, stream, and unary operators.

•	Choose between a member operator and a non-member operator.

•	Write readable operator overloads that preserve the familiar meaning of each operator.


2. What Is a Friend Function?
A friend function is an ordinary non-member function that is granted access to the private and protected members of a class. It is declared inside the class using the keyword friend, but it is usually defined outside the class.

Basic syntax:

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


<img width="900" height="405" alt="image" src="https://github.com/user-attachments/assets/86dedac1-5b2b-4ad3-b44f-1975b9a36cd7" />


Figure 1: A friend function can access private members; a non-friend function cannot.

Important points

•	A friend function is called like a normal function: `showLength(box)`.

•	It is not a member function and has no implicit `this` pointer.

•	It is not called using the member-access operator (`box.showLength()`).

•	Friendship must be explicitly granted by the class.

•	Friendship is not automatically inherited, mutual, or transitive.

•	Use friendship carefully because it creates a close relationship between a function and a class.

<img width="900" height="315" alt="image" src="https://github.com/user-attachments/assets/b30579ae-7eba-41fc-ba13-92b0af076c0d" />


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

<img width="900" height="383" alt="image" src="https://github.com/user-attachments/assets/2900af1d-5613-48b6-a27a-6e2e207cf93c" />


Figure 3: How the compiler interprets a + b for member and non-member overloads.

4. Friend Functions and Operators Together

A friend operator is useful when an operator should be a non-member function but still needs access to private class data. A common example is the stream insertion operator <<.

friend std::ostream& operator<<(std::ostream& out,

                                const Student& student);
                                

In the expression std::cout << student, the left operand is an output stream, not a Student object. Therefore, a non-member operator is the natural design. Declaring it as a friend allows it to read private Student data. Returning the stream by reference supports chained output.


<img width="900" height="338" alt="image" src="https://github.com/user-attachments/assets/a715eb51-d107-4066-b458-b20f84e56738" />


Figure 4: Returning the stream by reference allows chained output.









