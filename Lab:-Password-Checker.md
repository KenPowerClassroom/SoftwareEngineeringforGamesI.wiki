# Password Checker Lab Instructions

**Goal:**  
Create a password validator function and test it using **GoogleTest** in C++. The function will check for multiple validation criteria. You will begin by writing tests, then implement code to pass those tests.


## Steps

### Part 1: Set Up Your Project

1. **Create a C++ GoogleTest Project in Visual Studio**  
   - Project Name: `PasswordTest`
   - **Important**: Do not save the project on OneDrive. Visual Studio cannot build projects stored there.
   - Ensure you have a basic understanding of GoogleTest by reviewing its documentation or examples from class.


### Part 2: Initial Setup and First Test

2. **In the file `test.cpp`, write your password validation function:**  
   - Name: `checkPassword`
   - Input: A string (the password)
   - Output: A string (the validation result, which is empty for a valid password)

   ```cpp
   #include "pch.h"
   #include <string>

   std::string checkPassword(std::string password) {
       return "";
   }

   // Test if password has at least 8 characters
   TEST(checkPassword, AtLeast8Chars) {
       EXPECT_EQ("Password must be at least 8 characters", checkPassword("pwd"));
   }

3. Run Your Test in Test Explorer
   Open the Test Explorer in Visual Studio.
   Run the test and observe that it fails (since the function always returns an empty string). This is expected.

### Part 3: Implement and Pass the First Test

1. Modify checkPassword to pass the first test:

   Add logic to check if the password is at least 8 characters long.
   Return the error message “Password must be at least 8 characters” if this condition is not met.
```cpp
std::string checkPassword(std::string password) {
    if (password.length() < 8) {
        return "Password must be at least 8 characters";
    }
    return "";
}
```

Re-run the test:

Confirm that the test now passes.

### Part 4: Add More Tests

Test for passwords that meet the 8-character requirement:

Write a test for a valid password (with at least 8 characters).
The function should return an empty string.

```cpp
TEST(checkPassword, ValidLength) {
    EXPECT_EQ("", checkPassword("password123"));
}
```

### Part 5: Multiple Validation Errors

Test for multiple validation conditions:

Add a rule: The password must contain at least 2 digits.
Write a new test to check this validation, and run the test.

```cpp
Copy code
TEST(checkPassword, AtLeast2Numbers) {
    EXPECT_EQ("The password must contain at least 2 digit", checkPassword("password"));
    EXPECT_EQ("", checkPassword("pa55word"));

}
```


Modify checkPassword to handle both errors:

The Function should include all warnings in the return message.
If the password is less than 8 characters _AND_contains fewer than 2 digits, return both warnings in a single string in the following format:

```
Password must be at least 8 characters
The password must contain at least 2 numbers
```

Write a test for this

#### Warning! fix this before proceeding

By now your first test might start failing again. Why? 

Refactor the tests to handle multiple conditions. This is tricky, we want to be able to add new rules without changing the existing tests. EXPECT_EQ on it's own is not going to work anymore for this situation. We are going to add more and more rules, and the first test will probably be breaking many of them, so the return value will contain several error messages.

Modify the previous tests to check if the return value *contains* the correct error message, instead of checking for equality


Re-run all tests
Ensure that the function passes the original and new tests before moving onto next test.


### Part 6: Additional Rules

Add more tests and validations:

At least one capital letter:
Error: “Password must contain at least one capital letter”
**Write a test for this case**

Write test and make it pass

At least one special character from the list (+_-*&^%$€!"):
Error: “Password must contain at least one special character (+-*&^%$€!")”_
**Write a test for this**

Write corresponding tests and modify the function to pass them. Example:

Final Test:
Write a test for a password that satisfies all conditions, and ensure it returns an empty string.

```cpp
TEST(checkPassword, ValidPassword) {
    EXPECT_EQ("", checkPassword("Passw0rd!2"));
}
```

## Advanced Steps (Optional)

### Refactor Code for Reusability:

Refactor your validation function into smaller, reusable functions. For example:

```
bool hasAtLeast8Chars(std::string password);
bool hasAtLeast2Numbers(std::string password);
bool hasCapitalLetter(std::string password);
```

### Add More Complexity:

Implement additional password strength rules:
No repeating characters more than 3 times in a row.
Cannot contain common dictionary words (like "password", "123456").
Write tests for these additional rules.

---

Once all tests pass, submit your test.cpp file on Blackboard under the relevant Labwork assignment.

---

## Useful info:

[string::find()](https://cplusplus.com/reference/string/string/find/)

[isUpper(c)](https://cplusplus.com/reference/cctype/isupper/?kw=isUpper)

[isDigit(c)](https://cplusplus.com/reference/cctype/isdigit/)