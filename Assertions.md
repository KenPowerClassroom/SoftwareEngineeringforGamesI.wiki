# Assertions

An assertion in code is a test of a condition and if the condition fails the execution of the program halts. 

It is designed to only be when the program is complied as debug. When an [assert()](https://msdn.microsoft.com/en-us/library/9sb57dw4.aspx) is called it is accompanied by a message indicating which expression failed, the line number and module where the assertion took place. In a Windows application the assertion will come in a message box. In a console application it will go to the console screen.

If the expression is true, nothing happens and programme proceeds normally.

## _ASSERTE
In this example, when the program is run in debug mode, the execution halts on line 5 (because the expression is false) and the error message below is shown. 

If the same program is run in release mode mode, the _ASSERTE macro is ignored and "Hello World!" is displayed.

```
#include <iostream>

int main()
{
    _ASSERTE(2+2 == 5);  // line 5

    std::cout << "Hello World!\n";
}
```

![image](https://user-images.githubusercontent.com/105429/189858020-d0b0f57a-6430-432c-89ea-7fcf478aa140.png)

## _ASSERT

Beware there are two similar macros `_ASSERT` & `_ASSERTE`, they have similar behavior, but generally we should use the `_ASSERTE` variant as it shows the expression that failed.

```
#include <iostream>

int main()
{
    _ASSERT(2+2 == 5);

    std::cout << "Hello World!\n";
}
```

![image](https://user-images.githubusercontent.com/105429/189859381-3e6c6474-24f3-4990-b5b5-4ddce1fa3fea.png)

