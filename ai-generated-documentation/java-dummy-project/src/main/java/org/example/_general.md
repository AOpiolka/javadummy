![Capgemini Logo](https://www.capgemini.com/wp-content/themes/capgemini2020/assets/images/logo.svg)

### Make it real.

---
## General Documentation for example package

The **`example`** package is a Java-based utility package designed to demonstrate fundamental programming concepts such as **input validation**, **conditional logic**, **dependency injection**, and **code complexity analysis**. This package consists of two core classes: **`Client`** and **`Service`**, which collectively illustrate how to structure simple yet effective utility methods and how to interact with them in a client-server architecture.

The **`Client`** class serves as a **greeting generator** that leverages the **`Service`** class to determine whether the length of an input string is even or odd. Based on this check, it formats the greeting message in either **uppercase** (for even-length names) or **lowercase** (for odd-length names). The class includes **input validation** to ensure robustness, throwing an `IllegalArgumentException` if the input name is `null` or blank. This demonstrates **defensive programming** practices, ensuring the system fails gracefully when invalid inputs are provided.

The **`Service`** class, on the other hand, provides two distinct methods:
1. **`isEven(int input)`**: A straightforward utility method that checks whether an integer is even using the modulus operator (`%`). This method is **stateless**, **self-contained**, and serves as a basic example of a **pure function** with no side effects.
2. **`highComplexityMethod(int a, int b, int c)`**: A deliberately **overly complex** method designed to highlight **poor coding practices**. This method uses **redundant nested conditional logic** to print the positivity status of three integers, including a **logical bug** where the `else` branch incorrectly labels positive values as "non-positive." This serves as an **anti-pattern example**, illustrating how **deeply nested conditions** and **repetitive checks** can degrade code readability and maintainability.

Together, these classes provide a **practical yet educational** example of:
- **Dependency Injection**: The `Client` class relies on the `Service` class, demonstrating how to **decouple components** for better testability and modularity.
- **Input Validation**: The `Client` class validates inputs to prevent runtime errors, a critical practice in robust software development.
- **Code Quality Analysis**: The `Service` class highlights the importance of **clean, efficient code** by contrasting a simple method (`isEven`) with a convoluted one (`highComplexityMethod`).

This package is **non-security-sensitive** and is intended for **learning purposes**, particularly for developers looking to understand **basic Java constructs**, **best practices in code structure**, and **common pitfalls in software design**. The examples provided can be adapted to other programming languages, with equivalents for input validation, even-checking logic, and conditional statements.

---

## Table of Contents

- **[Client.md](Client.md)**
  - **Description:** This document details the **`Client`** class, which acts as a greeting generator that uses the **`Service`** class to determine whether the length of an input string is even or odd. It formats the greeting in uppercase for even-length names and lowercase for odd-length names, while also implementing **input validation** to ensure robustness. The class demonstrates **dependency injection**, **conditional logic**, and **defensive programming** by throwing exceptions for invalid inputs. The pseudo-code and cross-language equivalents provide insights into how similar functionality can be implemented in other programming languages.

- **[Service.md](Service.md)**
  - **Description:** This document describes the **`Service`** class, a utility class containing two methods: **`isEven(int input)`**, a simple and efficient method for checking evenness, and **`highComplexityMethod(int a, int b, int c)`**, an intentionally convoluted method designed to illustrate **poor coding practices**. The `isEven` method serves as a **best-practice example**, while `highComplexityMethod` highlights issues like **redundant nested conditions**, **logical bugs**, and **inefficient code structure**. The document includes pseudo-code, edge-case analysis, and cross-language equivalents to emphasize the importance of **clean, maintainable code** and to contrast effective and ineffective programming approaches.