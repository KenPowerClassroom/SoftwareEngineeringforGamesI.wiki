# First Test code

## How income tax is calculated (simplified)

(these rules are for a single person in 2022)

# Tax rates
Your income is taxed at 20%, so John, earning €10000 in a year will pay €2,000 in income tax:
` 10,000 x 20% = €2,000`

However, if you earn more than €36,800, the money you earn *above* €36,800 is taxed at 40%, so Mary, earning €50,000,
pays €12,640 income tax.

```50,000 - 36,800 = 13,200

36,800 x 20% = €7,360
13,200 x 40% = €5,280

€7360 + €5280 = €12,640
```

**If someone earns €41,800, how much income tax is paid**

### Tax credits

A tax credit is an relief that reduces the tax you have to pay. There are may different tax credits for different circumstances. We will consider only one: employee tax credit. if you are an employee (not self employed) you have a tax credit of €1,700.

So if John (income €10,000) is an employee, he should only pay (`2,000 - 1,700 = 300`) €300 income tax.

And if Mary is an employee, she should play `(12,640 - 1,700 = 10,940)` €10,940 income tax.

**Peter (an employee), earns €8,000, how much tax should he pay?**

### PRSI

In addition to income tax, there is another income related fee you must pay, called PRSI.

This is 4% of your total income, but only people earning more than €18,304 have to pay it.

So Mary should pay `(50,000 x  4% = 2,000)` €2,000 in PRSI. So Mary's total tax bill would be 

```
income tax 12,640
PRSI        2,000
           ------
          €14,640
```

Peter and John earn less than €18,304, so do not have to pay PRSI.

Alice earns €25,000. What is Alice's total tax bill (income tax + PRSI)?

```
spoiler below

























Alice earns €25,000
Income tax = 25,000 * 20% = 5000
income tax less tax credit = 5000 - 1700 = 3300
PRSI = 25,000 * 4% = 1000

Tax bill = Income tax + PRSI = 3300 + 1000 = 4300
```

in summary, the tax bills for our example workers are

```
      Income    Tax-bill
Peter  €8,000        €0
John  €10,000      €300
Alice €25,000    €4,300
Mary  €50,000   €14,640
```
# Exercise

1. Write a C++ program that asks the user for their income and then calculate and displays their tax-bill.
2. Check your program with the example incomes from Peter, John, Alice and Mary. Does the program  give the correct answers?
3. *Refactor* the program so that the income tax is calculated in a separate function.
4. You should probably check your program again with the example incomes to make sure the program still works
5. *Refactor* the program so that the PRSI is calculated in a separate function.
6. You should probably check your program again with the example incomes to make sure the program still works.

copy your code, then go to this [blackboard assignment](https://blackboard.itcarlow.ie/webapps/assignment/uploadAssignment?content_id=_805294_1&course_id=_6113_1&group_id=&mode=cpview).

click the "write submission" button and paste there (*do not attach a file*

![image](https://user-images.githubusercontent.com/105429/189952778-28b0c520-8e3a-4c34-abc9-b6f119fbda59.png)


* Is there any way to automate the checks, so we don't have to manually type in all the examples every time we make a change to the code?


## Use assertion

[[Assertions]]

* Write an assertion in your program to automatically check that it correctly calculates the tax bill for  Peter, John, Alice and Mary.

When finished copy and paste your code to [this assignment](https://blackboard.itcarlow.ie/webapps/assignment/uploadAssignment?content_id=_805295_1&course_id=_6113_1&group_id=&mode=cpview).


