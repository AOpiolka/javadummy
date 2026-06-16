![Capgemini Logo](https://www.capgemini.com/wp-content/themes/capgemini2020/assets/images/logo.svg)

### Make it real.

---
---
### **1. Overview**
The provided `Client.java` file defines a simple client class that interacts with a `Service` object to generate a greeting message. The greeting is formatted based on the length of the input `name`:
- If the length of the `name` is even, the greeting is returned in uppercase.
- If the length is odd, the greeting is returned in lowercase (default).
- The class includes input validation to ensure the `name` is not `null` or blank.

This is a **non-security-sensitive** file, but it demonstrates basic input validation and conditional logic.

---

### **2. Package/Module Name**
`org.example`

---

### **3. Class/File Name**
`Client.java`

---

### **4. Detailed Documentation**

#### **Class: `Client`**
- **Purpose**: A client class that uses a `Service` to generate a greeting message based on the length of the input name.
- **Dependencies**:
  - `Service` class (assumed to be defined elsewhere, with a method `isEven(int)`).
- **Key Variables**:
  - `private final Service service`: An immutable reference to a `Service` object used for checking if a number is even.

---

#### **Constructor: `Client(Service service)`**
- **Description**:
  Initializes a new `Client` instance with a `Service` dependency.
- **Parameters**:
  - `Service service`: The `Service` object to be injected for even-length checks.
- **Return Values**: None (constructor).
- **Important Logic**:
  - The `service` field is marked as `final`, ensuring immutability after construction.

---

#### **Method: `greeting(String name)`**
- **Description**:
  Generates a greeting message for the given `name`. If the length of `name` is even, the greeting is returned in uppercase; otherwise, it is returned in lowercase.
- **Parameters**:
  - `String name`: The name to greet. Must not be `null` or blank.
- **Return Values**:
  - `String`: The formatted greeting ("Hello, {name}") in uppercase if the length of `name` is even, otherwise in lowercase.
- **Important Logic**:
  - **Input Validation**:
    - Throws `IllegalArgumentException` if `name` is `null` or blank.
  - **Even/Odd Check**:
    - Uses `service.isEven(name.length())` to determine if the length of `name` is even.
    - Returns the greeting in uppercase if even, otherwise returns it in lowercase (default).
- **Edge Cases**:
  - `name` is `null` → Throws `IllegalArgumentException`.
  - `name` is empty (`""`) → Throws `IllegalArgumentException`.
  - `name` is a single character (odd length) → Returns lowercase greeting.
  - `name` is two characters (even length) → Returns uppercase greeting.

---

### **5. Pseudo Code**

```
// Class: Client

// Constructor: Client(service)
  1. Store the provided `service` in the `service` field (immutable).

// Method: greeting(name)
  1. Validate input:
    - If `name` is `null` or blank:
      - Throw an exception with message: "'name' must not be null or empty".
  2. Check if the length of `name` is even:
    - Use `service.isEven(name.length())` to determine evenness.
  3. Format the greeting:
    - Set `greeting` to "Hello, {name}" (using `name` as a placeholder).
  4. Apply case transformation:
    - If the length is even:
      - Convert `greeting` to uppercase and return it.
    - Otherwise:
      - Return `greeting` as-is (lowercase by default).
```

---

### **6. Dependencies and Libraries**
- **`Service` Class**:
  - Assumed to be a custom or third-party class with a method `isEven(int)`.
  - Equivalent libraries/methods in other languages:
    - **Python**: Use `math.is_even` (not built-in; implement custom) or `num % 2 == 0`.
    - **JavaScript**: Use `num % 2 === 0`.
    - **C++**: Use `num % 2 == 0`.
    - **C#**: Use `num % 2 == 0`.
- **Input Validation**:
  - The `IllegalArgumentException` is Java-specific. Equivalents:
    - **Python**: `raise ValueError("name must not be null or empty")`.
    - **JavaScript**: `throw new Error("name must not be null or empty")`.
    - **C++**: `throw std::invalid_argument("name must not be null or empty");`.

---
### **7. Assumptions**
1. The `Service` class exists and provides a method `isEven(int)` that returns `true` if the input is even, `false` otherwise.
2. The `Service` object is thread-safe or used in a single-threaded context (since no synchronization is shown).
3. The `formatted()` method (Java 15+) is used for string interpolation. Older Java versions would use `String.format("Hello, %s", name)`.