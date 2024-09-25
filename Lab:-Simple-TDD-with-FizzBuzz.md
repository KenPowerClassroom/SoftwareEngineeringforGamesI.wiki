# FizzBuzz

FizzBuzz is one of the most famous coding exercises for beginners. It is a simple exercise but an excellent one to start learning the TDD flow with.

FizzBuzz is a popular programming task where numbers from 1 to 100 are printed. For multiples of 3, "Fizz" is printed instead of the number, and for multiples of 5, "Buzz". For numbers divisible by both 3 and 5, "FizzBuzz" is printed. It's used to teach basic logic and loops.

Requirements

1. Create a console c++ "Hello World!" app called "FizzBuzz". All your code (main(), asserts and fizzbuzz function) should placed be in one file.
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

## When finished, submit your code. Follow these instructions carefully:

1. Go to Lab Submissions in Blackboard, find the corresponding assignment
2. Ignore the "Create Submission" and "Add Comments" buttons.
3. Click "Upload files", then "Browse Local Files"
4. Navigate to your project and select "FizzBuzz.cpp"
5. Add your code file (**only one .cpp file to be submitted**) to corresponding Blackboard lab assignment. 
