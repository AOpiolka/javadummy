![Capgemini Logo](https://www.capgemini.com/wp-content/themes/capgemini2020/assets/images/logo.svg)

### Make it real.

---
 ## General Documentation for example package
This documentation is generated based on the provided Markdown files, aggregating descriptions from those files. The example package contains two main classes: `Client` and `Service`.

The `Client` class takes a `Service` object as a constructor argument and provides a method called `greeting(String name)`. It checks if the input string `name` is not null or empty, then determines whether the length of the name is even using the `Service` object's `isEven` method. If the length of the name is even, it returns the greeting in uppercase; otherwise, it returns the greeting as is.

The `Service` class contains two methods: `isEven(int input)` and `highComplexityMethod(int a, int b, int c)`. The `isEven` method checks if an integer is even by determining whether it has a remainder of 0 when divided by 2. The `highComplexityMethod` prints out the signs of three integers (a, b, and c) to indicate their relationship with zero.

## Table of Contents
- [Client.md](Client.md)
  - **Description:** This file contains detailed documentation for the Client class, including its constructor, greeting method, and pseudo code. It explains how the Client class works and interacts with the Service class.
- [Service.md](Service.md)
  - **Description:** This document provides detailed information about the Service class, including its isEven and highComplexityMethod functions, key variables, assumptions or dependencies, and pseudo code. It explains the functionality of each method in the Service class.