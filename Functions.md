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
