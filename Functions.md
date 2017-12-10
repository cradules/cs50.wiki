# Functions

[Function Video](https://youtu.be/jtuMIHebSu8)

* So far, all the programs we've been writing in the course have been written inside of a main().
* That hasn't been a problem yet, but it could be if our programs starts to become unwieldy.
* C and nearly all languages developed since allow us to write functions, sometimes also known as procedures, methods, or subroutines.
* Let's see what functions are all about. 
* What is a function?
  * A black box with set of 0+ inputs and 1 output
    ![](https://github.com/cradules/cs50/blob/master/images/func.PNG?raw=true)
* Why we call it a black box ?
  * If we aren't writing the functions ourselves, e dont need to know the underlying implementetion

![](https://github.com/cradules/cs50/blob/master/images/multab.PNG?raw=true)
* This is a part of the contract of using functions. The behavior is typical predictable based on the name. That's why most of functions have clear, obvious(ish) names, and are well-documented. 
* Why use functions?
  * Organization
     * Functions help break up a complicated problem into more manageable subparts.
  * Simplification
     * Smaller components tend to be easier to design, implement and debug
  * Re-usability
     * Function can be recycled; you only need to write them once, but can use them as often as you need!
* Function Declaration
  * The first step to creating functions is to declare it. This gives the compiler a heads-up that user-written function appears in the code.
  * Function declaration should alway go atop your code, before you begin writing main().
  * There for is a standard from that every function declaration fallows.
* Function Declaration
 
 ![](https://github.com/cradules/cs50/blob/master/images/function%20return-type.PNG?raw=true)
    
* The return-type is what kine of variable function will output.
* The name is what you want to call your function
* The argument-list is the comma-separated set of inputs to your function, each of which has a type and a name. 


### A simple example of a function to add two intergers

![](https://github.com/cradules/cs50/blob/master/images/function_example.PNG?raw=true)
* The sum of two integer is going to be an integer as well
* Given what this function dose, make sure to give it an appropriate name.
* There are two inputs to this function. There's nothing important about these inputs as far as we know, so giving them simple name is ok
* A function to multiply two floating points number
![](https://github.com/cradules/cs50/blob/master/images/float%20mult_two_reals.PNG?raw=true)
* The product of two float point numbers is also a float point number
* Let's be sure to give this a relevant name
* Again, the names of these particular inputs dont's seem to be important, so we can call them anything simple
* The second step of creating a function is to define it.
This allows for predictable behavior when a function is called with inputs
* Let's try to define mult_two_reals(), from a moment ago.

* A function definition looks almost identical with to a function declaration, with a small change:
![](https://github.com/cradules/cs50/blob/master/images/define_mult_two_reals.PNG?raw=true)

* Function Call
  * Now that you have created a function, time to use it!
  * To call a function, simply pass is appropriate arguments and assign its value to something of the correct type
  * To illustrate this, let's have a look at adder-1.c

`/ includes`

`#include <cs50.h>`

`#include <stdio.h>`

`// decleare functions`

`int add_two_ints(int a, int b);`

`int main(void)`

`{`

`     //ask for input`

`     printf("Give me and integer: ");`

`     int x = get_int();`

`     printf("Give me another integer: ");`

`     int y = get_int();`

`     // add the two numbers together via function call`

`     int z = add_two_ints(x,y);`
     
`     // output resaults`

`     printf("The sum of %i and %i is %i!\n", x, y, z);`
     
`}`

`// Function definition`

`int add_two_ints(int a, int b)`

`{`
     `int sum = a + b;`

     `return sum;`

`}`

* Function Miscellany
  *  Recall from data types that functions can sometimes take no inputs. In that case, we declare the function as having a void argument list.
  * Recall also that functions sometimes do not have an output. In that case, we declare the function as having a void return type.

* Practice Problem
  * Declare a write function called valid_triangle that takes three real numbers representing the lengths of the three sides of triangle as its arguments, and outputs either  true or false, depending on whether those three lengths are capable of making a triagle
  * Note the fallowing rules about triangles
    * A triangle may only have sides with positive length
    * The sum of the lengths of any two sides of the triangle must be greater than the length of the third side

* Resault

![](https://github.com/cradules/cs50/blob/master/images/problem.PNG?raw=true)
