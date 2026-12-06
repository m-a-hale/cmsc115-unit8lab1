# Lab Reflection: Unit 8 Lab 1 - Git Version Control + Debugging (BuggyProgram)

## Student Name
Mylah Hale

## GitHub Repository URL
Paste your GitHub repository URL here.
https://github.com/m-a-hale/cmsc115-unit8lab1git

---

# Commit 1: Initial Commit

## What did you include in this commit?
-In this commit, I included the base files of the unit8_lab1 folder.

## What was the purpose of this commit?
-The purpose of this commit was to represent the baseline version of my project.

---

# Commit 2: Task 1 (getGrade)

## Which tests in Task1Test were failing before your fix?
-Both testGrades() and testEdges() were failing before fixing the code.

## What was the issue in the code?
-The issue with the code was that the grade categories were reversed, and > was used instead of >=.

## What change did you make to fix it?
-I switched around "Exceeds" and "Meets" to correct the grade categories.
I also changed the comparison operators from > to >=.

## How did the tests help guide your fix?
-The tests helped guide my fix by showing me which scores were receiving the wrong results.
The edge test cases also helped me find where the boundary of one grade category ended and another began.

---

# Commit 3: Task 2 (sumEvenNumbers)

## Which tests in Task2Test were failing before your fix?
-All three: testEmpty(), testOddNumbers(), and testSumEvenNumbers were failing before the fix.

## What was the issue in the code?
-The issue was the method initialized the sum to 1 instead of 0. 
The for loop used the incorrect comparison operator which caused it to try to access an index outside of the array,
an ArrayIndexOutOfBoundsException

## What change did you make to fix it?
-I changed the initial sum to 0. In the for loop, I changed the comparison operator from <= to <.
This made sure the method would correctly process the loop condition and array elements without exceeding the boundary.

## How did the tests help guide your fix?
-The tests helped me by informing me the method was trying to access invalid arrays.
The empty array test showed the loop was trying to access an element even when there were none in the array.

---

# Commit 4: Task 3 (sumRange)

## Which tests in Task3Test were failing before your fix?
-Only one test failed: testSumRangeReverseOrder()

## What was the issue in the code?
-The for loop only counted upward from the starting value to the ending value. 
The loop didn't execute if the start value was greater than the end value.

## What change did you make to fix it?
-I added an if-else statement. I checks whether the start value was greater or lesser compared to the end value.
The method counts upward if the end value is greater and downward if the start value is greater.

## How did the tests help guide your fix?
-The tests helped me by showing me the method should work in increments and decrements based on the start and end 
values. The tests that already passed showed me what already worked, while the test that failed allowed me to see
the issue and resolve it.

---

# Overall Reflection

## Which task was the easiest to fix? Why?
-

## Which task was the most difficult? Why?
-

## How did Git help you track your progress through the debugging process?
-

## Why is it important to make small, frequent commits when debugging code?
-

## What did you learn about using JUnit tests to guide debugging?
-

---

# Commit 5: Final Reflection

## What did you complete or update before making this final commit?
-

## Why is it useful to document your work after completing a programming task?
-