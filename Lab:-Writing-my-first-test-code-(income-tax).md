# First Test code

## How income tax is calculated (simplified)

(these rules are for a single person in 2022)

# Tax rates
Income is taxed at 20%, so John, earning €10000 in a year will pay €2,000 in income tax:
` 10,000 x 20% = €2,000`

However, if you earn more than €36,800, the money you earn *above* €36,800 is taxed at 40%, so Mary, earning €50,000,
pays €12,640 income tax.

```50,000 - 36,800 = 13,200

36,800 x 20% = €7,360
13,200 x 40% = €5,280

€7360 + €5280 = €12,640
```

**If someone earns €41,800, how much income tax is paid? [Hover for Answer](## "€9360") **

### Tax credits

A tax credit is an relief that reduces the tax you have to pay. There are may different tax credits for different circumstances. We will consider only one: employee tax credit. if you are an employee (not self employed) you have a tax credit of €1,700.

So if John (income €10,000) is an employee, he should only pay (`2,000 - 1,700 = 300`) €300 income tax.

And if Mary is an employee, she should play `(12,640 - 1,700 = 10,940)` €10,940 income tax.

**Peter (an employee), earns €8,000, how much tax should he pay? [Hover for Answer](## "€0, there is no such thing as negative tax")**

For the purpose of this exercise, you can assume *all users are employees*.

### PRSI

In addition to income tax, there is another income related fee you must pay, called PRSI.

This is 4% of your total income, but only people earning more than €18,304 have to pay it.

So Mary should pay `(50,000 x  4% = 2,000)` €2,000 in PRSI. So Mary's total tax bill would be 

```
income tax 10,940
PRSI        2,000
           ------
          €12,940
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

in summary, the total_tax (income_tax + PRSI) bills for our example workers are

```
      Income    Total_Tax
Peter  €8,000        €0
John  €10,000      €300
Alice €25,000    €4,300
Mary  €50,000   €12,940
```
# Exercise



0. Create a C++ console project called "Lab1-IncomeTax"
1. Write a C++ program that asks the user for their income and then calculate and displays their tax-bill. (assume all users are employees)
2. Check your program with the example incomes from Peter, John, Alice and Mary. Does the program  give the correct answers?
3. *Refactor* the program so that the income tax is calculated in a separate function.
4. You should probably check your program again with the example incomes to make sure the program still works
5. *Refactor* the program so that the PRSI is calculated in a separate function.
6. You should probably check your program again with the example incomes to make sure the program still works.

* Is there any way to automate the checks, so we don't have to manually type in all the examples every time we make a change to the code?
7. Write assertions in your program to automatically check that it correctly calculates the tax bill for  Peter, John, Alice and Mary.

```
int totalTax(int income){
    return incomeTax(income) + PRSI(income);
}
void main(){
    // check that it calculates Peter's tax correctly
    _ASSERTE(0 == totalTax(8000));
    ... other checks for more complicated situations

    ... rest of the code
};


```

When finished, submit your code. Follow these instructions **carefully**:

1. Go to [this assignment](https://blackboard.itcarlow.ie/webapps/assignment/uploadAssignment?content_id=_925999_1&course_id=_27347_1&group_id=&mode=cpview).
2. Ignore the "Create Submission" and "Add Comments" buttons.
3. click "Upload files", then "Browse Local Files"
4. Navigate to your project and select **"Lab1-IncomeTax.cpp"**
5. You submission screen should look like this:
![image](https://github.com/KenPowerClassroom/SoftwareEngineeringforGamesI/assets/105429/82dcaa2e-c3fe-49dd-acf6-46ba629f9b34)
6. Press "Submit"

