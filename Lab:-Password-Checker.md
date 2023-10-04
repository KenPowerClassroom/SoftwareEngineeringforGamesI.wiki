# Password Checker

Create a function that can be used as a validator for the password field of a user registration form. The validation function takes a string as an input and returns a validation result. The validation result should contain a string indicating if the password is valid or not. An empty string is returned for valid passwords.

**Very important. Before adding any new code to check a password, you must *first write a google test* to check the behaviour of the code you will write**



Requirements

1. In Visual Studio create a **C++GoogleTest** app  called "PasswordTest" (Not on OneDrive, VS can't build projects on OneDrive).

2. In the file `test.cpp`, create a function called `checkPassword`, that takes a string as an argument and returns a string.

1. Write a test to check that a password is at least 8 characters long. If it is not met, then the following error message should be returned: _“Password must be at least 8 characters”_. You code should now look like below:

```
#include "pch.h"

std::string checkPassword(std::string password) {

	return "";
}

//TEST(nameOfFunctionBeingTested, descriptionOfWhatIsBeingTested)
TEST(checkPassword, AtLeast8Chars) {
	EXPECT_EQ("Password must be at least 8 characters", checkPassword("pwd"));
}
```

2. Open TestExplorer, run the tests. Make them pass.

3. Add an extra `EXPECT_EQ` inside the test to check if 8 characters also return the error message (is should return empty string "").

3. The validation function should handle multiple validation errors. i.e. if the password is less than 8 characters and contains less than 2 numbers

2. The password must contain at least 2 numbers. If it is not met, then the following error message should be returned: _“The password must contain at least 2 numbers”_. Write a test for this case, run the test, then make it pass.

For example, “passwd” should have an error message (it has less than 8 chars AND doesn't contain 2 digits):
```
“Password must be at least 8 characters\nThe password must contain at least 2 numbers”
```
 . Write a test for this case, run the test, then make it pass. 

Good, but does the first test pass now? How can we make the first test pass **Without changing the validation function**

4. The password must contain at least one capital letter. If it is not met, then the following error message should be returned: _“password must contain at least one capital letter”_ Write a test for this case, run the test, then make it pass. 
  
5. The password must contain at least one special character one of: +_-*&^%$€!". If it is not met, then the following error message should be returned: _“password must contain at least one special character(+_-*&^%$€!")”_

6. Write a test to check that a password that follows all the rules above, will return an empty string

8. Upload your `test.cpp` file to corresponding Blackboard Labwork assignment. 