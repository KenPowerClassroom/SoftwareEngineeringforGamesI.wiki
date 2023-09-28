# Introduction
There are a number of testing frameworks available for c++: e.g. MSNativeC++, Google Test, Boost.Test, and Catch. We will use Google test as it is easy to use, widely adopted and supported by VisualStudio 2019. 

Google Test (gtest) is a unit testing frameworkfor the C++ programming language, based on the xUnit architecture. Once you have experience with gtest, you will quickly be able to use other xUnit frameworks. 

Gtest documentation
[Googletest Primer](https://google.github.io/googletest/)

## What is a testing framework?

Simply stated, they are software tools to support writing and running unit tests, including a foundation on which to build tests and the functionality to execute the tests and report their results. Enabling a test runner to run automated tests embedded in the code, reporting the results.

In a project with 1000's of tests, many of which can be quite complex, a testing framework can help manage that complexity.

## xUnit

xUnit is the collective name for several unit testing frameworks that derive their structure and functionality from Smalltalk's SUnit. SUnit, designed by Kent Beck in 1998, was written in a highly structured object-oriented style, which lent easily to contemporary languages such as Java and C#. (JUnit, PyUnit)

All xUnit frameworks share the following basic component architecture, with some varied implementation details.

* Unit Under Test (UUT) or, more usually, Subject Under Test (SUT). This is the unit (class or method) currently being tested.

* Test runner: A test runner is an executable program that runs tests implemented using an xUnit framework and reports the test results.

* Test case (gtest = Test): A test case is the most elemental class. 

* Test suites (gtest = Test case): A test suite is a set of tests that all share the same unit. The order of the tests shouldn't matter. Often, a suite is simply the collection of unit tests for a class

## Assertions

The assertions come in two different versions that test the same thing but have different effects on the current function. `ASSERT_*` versions generate fatal failures when they fail, and abort the current function. `EXPECT_*` versions generate nonfatal failures, which don't abort the current function. Usually `EXPECT_*` are preferred, as they allow more than one failure to be reported in a test. However, you should use `ASSERT_*` if it doesn't make sense to continue when the assertion in question fails.

### Basic Assertions

These assertions do basic true/false condition testing.

![image](https://user-images.githubusercontent.com/105429/192272817-81ae8719-17f1-4fdb-a764-8980cd68057f.png)

There are also assertions for[ Binary Comparison](https://google.github.io/googletest/reference/assertions.html#boolean) and[ string comparison ](https://google.github.io/googletest/reference/assertions.html#c-strings)and[ floating point numbers](https://google.github.io/googletest/reference/assertions.html#floating-point).


## Add a Google Test project in Visual Studio

In VS select New Project.
Set Language to C++ and type test in the search box. From the results list, choose Google Test Project.
Give the test project a name and click OK.

Make sure the default 'dummy' test is working before you add your own tests.
*  Build menu/Build solution
*  Test menu/Run All Tests

If you don't see the image below, don't proceed until you figure out why not

![image](https://user-images.githubusercontent.com/105429/192782295-49df9818-8051-49da-a4bb-19afee88e6de.png)


### See `gtest` in action

Video: [FizzBuzz Test Driven Development Kata in C++](https://www.youtube.com/watch?v=2hkpC0bsZ8g)








