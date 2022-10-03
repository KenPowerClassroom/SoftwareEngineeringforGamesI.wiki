# Refactoring

Refactoring is a systematic process of improving code
without creating new functionality that can transform
a mess into clean code and simple design.

## Dirty Code

Dirty code is result of inexperience
multiplied by tight deadlines,
mismanagement, and nasty
shortcuts taken during the
development process.

### Technical debt
Everyone does their best to write excellent code from scratch. There probably isn’t a programmer out there who intentionally writes unclean code to the detriment of the project. But at what point does clean code become unclean?

The metaphor of “technical debt” in regards to unclean code was originally suggested by Ward Cunningham.

If you get a loan from a bank, this allows you to make purchases faster. You pay extra for expediting the process - you don’t just pay off the principal, but also the additional interest on the loan. Needless to say, you can even rack up so much interest that the amount of interest exceeds your total income, making full repayment impossible.

The same thing can happen with code. You can temporarily speed up without writing tests for new features or cleaning up the code, but this will gradually slow your progress every day until you eventually pay off the debt by writing tests or cleaning the code.

## Clean Code

Clean code is code that is easy to read,
understand and maintain. Clean code makes
software development predictable
and increases the quality
of a resulting product

*  Clean code is obvious for other programmers.
*  Clean code doesn’t contain duplication.
*  Clean code contains a minimal number of classes and other moving parts.
*  Clean code passes all tests.
*  Clean code is easier and cheaper to maintain!

# Types of refactoring

We will look at these 7 refactoring strategies (although there are [many more](https://refactoring.com/catalog/))

1. Replace Magic Literal
1. Rename
1. Extract Method
1. Extract Explaining Variable
1. Replace Primitive with Object
1. Remove Control Flag
1. Separate Query from Modifier

