1. Learning Objectives
After studying this guide, you should be able to:

•	Explain why a class may declare a function as a friend.

•	Distinguish a friend function from a member function.

•	Overload arithmetic, comparison, stream, and unary operators.

•	Choose between a member operator and a non-member operator.

•	Write readable operator overloads that preserve the familiar meaning of each operator.


4. What Is a Friend Function?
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

