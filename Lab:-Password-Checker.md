# Part 2: Password Checker

Create a function that can be used as a validator for the password field of a user registration form. The validation function takes a string as an input and returns a validation result. The validation result should contain a string indicating if the password is valid or not. An empty string is returned for valid passwords.

**Very important. Before writing any code to check a password you must first write an assert to test the behaviour of the code you will write**



Requirements

1. Create a console c++ "Hello World!" app.

1. The password must be at least 8 characters long. If it is not met, then the following error message should be returned: _“Password must be at least 8 characters”_

2. The password must contain at least 2 numbers. If it is not met, then the following error message should be returned: _“The password must contain at least 2 numbers”_

3. The validation function should handle multiple validation errors. i.e. if the password is less than 8 characters and contains less than 2 numbers

For example, “passwd” should have an error message:_ “Password must be at least 8 characters\nThe password must contain at least 2 numbers”_ . write an assert for this case.

4. The password must contain at least one capital letter. If it is not met, then the following error message should be returned: _“password must contain at least one capital letter”_

If you've written code for the "at least one capital letter" situation, you will probably have failed the "somepassword" assert you created earlier. Think about how the "somepassword" assert could be written so it does not fail when you add more rules.  

5. The password must contain at least one special character one of: +_-*&^%$€!". If it is not met, then the following error message should be returned: _“password must contain at least one special character(+_-*&^%$€!")”_

8. Upload your code file to corresponding Blackboard Labwork assignment. 