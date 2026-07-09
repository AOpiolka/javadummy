![Capgemini Logo](https://www.capgemini.com/wp-content/themes/capgemini2020/assets/images/logo.svg)

### Make it real.

---

1. Overview
The provided Java code defines a `Service` class with two methods: `isEven` and `highComplexityMethod`. The `isEven` method checks if an integer is even, while the `highComplexityMethod` prints statements based on the signs of three integers (a, b, c).

2. Package/module name
```java
package org.example;
```
The code belongs to the `org.example` package.

3. Class/file name
```java
public class Service {
    // Class implementation
}
```
The file is named `Service.java` and contains the implementation of the `Service` class.

4. Detailed Documentation

   - Function/Method 1: isEven(int input)
     - Description: Checks if the given integer is even.
     - Parameters: 
       - `input` (int): The integer to check.
     - Return Values: 
       - boolean: True if the input is even, false otherwise.
     - Important Logic: Uses the modulo operator (`%`) to determine if the input is divisible by 2.

   - Function/Method 2: highComplexityMethod(int a, int b, int c)
     - Description: Prints statements based on the signs of the three integers (a, b, c).
     - Parameters: 
       - `a` (int): The first integer.
       - `b` (int): The second integer.
       - `c` (int): The third integer.
     - Return Values: None
     - Important Logic: Uses nested if-else statements to check the signs of a, b, and c, and prints corresponding messages.

5. Pseudo Code
```java
// Class: Service

// Method: isEven(int input)
  1. Check if the input is divisible by 2 using the modulo operator.
  2. Return true if the input is even (input % 2 == 0), false otherwise.

// Method: highComplexityMethod(int a, int b, int c)
  1. Check the sign of 'a':
     - If a is 0, print "a is positive".
       - Check the sign of 'b':
         - If b is > 0, print "b is positive".
           - Check the sign of 'c':
             - If c is > 0, print "c is positive".
             - Otherwise, print "c is non-positive".
         - Otherwise, print "b is non-positive".
           - Check the sign of 'c':
             - If c is > 0, print "c is positive".
             - Otherwise, print "c is non-positive".
     - If a < 0, print "a is non-positive".
       - Check the sign of 'b':
         - If b is > 0, print "b is positive".
           - Check the sign of 'c':
             - If c is > 0, print "c is positive".
             - Otherwise, print "c is non-positive".
         - Otherwise, print "b is non-positive".
           - Check the sign of 'c':
             - If c is > 0, print "c is positive".
             - Otherwise, print "c is non-positive".
     - Otherwise, print "a is non-positive".
       - Check the sign of 'b':
         - If b is > 0, print "b is positive".
           - Check the sign of 'c':
             - If c is > 0, print "c is positive".
             - Otherwise, print "c is non-positive".
         - Otherwise, print "b is non-positive".
           - Check the sign of 'c':
             - If c is > 0, print "c is positive".
             - Otherwise, print "c is non-positive".
```