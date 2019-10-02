# Contribution Guideline

There are so many things to do and to improve in the konbata project!
And you are warm welcomed to participate!
 

Because this project is still under progress, the guidline for contribution is slightly shorter than in other projects. In return, the difficulty to participate in the project is very easy. If you like to code, design or write there is plenty to do.


_I would also look forward to get in contact with others and maybe found a platform to push the project together._

## Contribute

An explicit guide will follow. (TODO)

But, for first timers I can recommend the following guide:
[https://opensource.guide/how-to-contribute/](https://opensource.guide/how-to-contribute/)

## Before you submit code
Before you submit your code to the project, you should at least do the following.

1. Write test cases for the code you want to contribute
    * For now all tests use [unittests](https://docs.python.org/3/library/unittest.html) and are placed in the 
      Tests/test_basic.py file.
    * Tests are essential and even if theres no version 1.0, every test case is necessary, even if 
      not every test succeed.

2. Check if flake8 likes your code
    * Run the following command and try to fix all errors.
    * `make run-flake8`
    * This step ensures the style guide enforcement.


***

Because the project is still in progress, the following steps are (for now) optional. 
1. Run test cases and try to fix errors
    * `make run-code-coverage`
2. Check code coverage and try to increase code coverage of the test cases
    * `make run-display-code-coverage`


***

**You did it!**

Congratulations on contribute to the konbata project. No matter the outcome, working in this project is a gift for me. With every commit, comment, and pull request, you’re creating opportunities for yourself and for others to learn and grow. Thank you very much.
 