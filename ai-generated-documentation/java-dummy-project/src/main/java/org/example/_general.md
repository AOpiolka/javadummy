![Capgemini Logo](https://www.capgemini.com/wp-content/themes/capgemini2020/assets/images/logo.svg)

### Make it real.

---

## General Documentation for example package
The `example` package consists of two main classes, `Client` and `Service`, which work together to provide personalized greetings based on the length of input names and perform basic arithmetic checks. The `Client` class interacts with a `Service` object to determine if the name length is even or odd and generates appropriate greetings. The `Service` class contains methods for checking if an integer is even and printing statements based on the signs of three input integers.

## Table of Contents
- [Client.md](Client.md)
  - **Description:** The `Client` class interacts with a `Service` object to generate personalized greetings based on the length of the input name. It checks if the name is not null or empty and determines whether the length of the name is even or odd to return the greeting in uppercase or original case.
- [Service.md](Service.md)
  - **Description:** The `Service` class provides methods for checking if an integer is even (`isEven`) and printing statements based on the signs of three input integers (`highComplexityMethod`). It uses basic arithmetic operations and conditional logic to perform these tasks.