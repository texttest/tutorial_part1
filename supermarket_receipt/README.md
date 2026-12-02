# Supermarket Receipt

This is supposed to represent a fragment of a larger system used in a supermarket. It contains the code for calculating the price of a shopping cart full of items, including any discounts. The production code in the `src` folder contains all the business logic.

Supermarket offers are surprisingly fiddly: three for the price of two, ten percent off, two for a fixed price, five for a fixed price... and what happens when you buy four, or six, or sixteen? These are just the kind of rules that are easy to get slightly wrong, and expensive when you do.

## How the tests work

The code here is a library, not a program, so there is a test rig to get you started: `test/test_rig.py`, with a couple more supporting scripts. It reads three csv files from its working folder, containing the product catalog, the special offers and the shopping cart. It calls the production code to check out the cart, then prints the outcome in the form of the receipt.

- `catalog.csv`: name,unit,price - where unit is a `ProductUnit` (`EACH` or `KILO`)
- `offers.csv`: name,offer,argument - where offer is a `SpecialOfferType` (e.g. `TEN_PERCENT_DISCOUNT`)
- `cart.csv`: name,quantity - one item per line

A missing file means "nothing of that kind". Don't worry too much about the argument column in `offers.csv`: it's not always used, but it must have a number in it.

The TextTest config file is set up to use this test rig, and there are samples of the three kinds of csv file in the `test` folder. TextTest copies the nearest of each file into each test's sandbox, so a test folder only needs the files that make its scenario different. The file `test/environment.sr` sets `PYTHONPATH`, so that the test rig finds the production code in `src`.

The config file and the tests are in the `test` folder, so start TextTest from this folder with:

```
texttest -d test
```

## Your task

Write TextTest tests for all the kinds of discount listed in the enum `SpecialOfferType`, in `src/model_objects.py`.

## Understanding test results

Once you have a good set of tests, here's another exercise: what do your tests tell you when the code changes? In this folder there are some variants of the code, `exercise1` to `exercise6`, each with something different about it. Some are bugs, and some might just be changes that someone made on purpose. `exercise0` has all of them together.

Run your tests against one of them in place of the normal code. To do that, change the `PYTHONPATH` in `test/environment.sr` to point at it. For example, for `exercise1`:

```
PYTHONPATH:${TEXTTEST_ROOT}/../exercise1
```

For each one, look at which tests fail, and how. Did the program crash, or did it print a different receipt? Is the difference a bug, or a change that's OK, so you'd approve the new results? What would you ask the person who made the change? Try to decide before you look at the code in `exercise1`. Did your tests catch everything? Compare with what the sample tests on the `with_tests` branch catch.

To go back to the normal code, change `PYTHONPATH` back to `${TEXTTEST_ROOT}/../src`.
