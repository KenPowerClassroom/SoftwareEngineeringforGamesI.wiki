# Part 1 – FizzBuzz

FizzBuzz is one of the most famous coding exercises for beginners. It is a simple exercise but an excellent one to start learning the TDD flow with.

Requirements

1. Create a console c++ "Hello World!" app called "FizzBuzz".
1. We are going to write a function “fizzBuzz” function that accepts a number as input and returns it as a string. But before writing the function
you should create an assert to check that the function works correctly when you finish. So put the following check as the first line in your `main()`

```
 _ASSERTE(fizzbuzz(1) == "1");
```

2. Write an empty “fizzBuzz” function that return a empty string. Run the program, did the assert fail (Show error message)? Good, that means that your test works.

3. Modify the function so the test(assert) passes ([hint](https://en.cppreference.com/w/cpp/string/basic_string/to_string)). 

3. add this assert, make sure it passes.

```
 _ASSERTE(fizzbuzz(2) == "2");
```

4. One of the rules of fizzbuzz is that numbers which are multiples of 3 return "fizz". Add the following asserts to test for this behaviour. Then check that the tests fail.

```
 _ASSERTE(fizzbuzz(3) == "fizz");
 _ASSERTE(fizzbuzz(27) == "fizz");

```

5. Modify the function so the new tests pass.

6. The next rule of fizzbuzz is that numbers which are multiples of 5 return "buzz". Add the following asserts to test for this behaviour. Then check that the tests fail.

```
 _ASSERTE(fizzbuzz(5) == "buzz");
 _ASSERTE(fizzbuzz(25) == "buzz");

```

6. Modify the function so the new tests pass.

7.  For numbers that are multiples of both three and five return “fizzbuzz”.

Add the following asserts to test for this behaviour. Then check that the tests fail.

```
 _ASSERTE(fizzbuzz(15) == "fizzbuzz");
 _ASSERTE(fizzbuzz(30) == "fizzbuzz");

```

7. Modify the function so the new tests pass.

8. Add your code file (FizzBuzz.cpp **only one .cpp file to be submitted**) to corresponding Blackboard labwork assignment. 


***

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