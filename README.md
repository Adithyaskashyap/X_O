this is an file to add an abc_text
**Summary:** Add two numbers and display the result

**Issue type:** Story  
**Priority:** Medium

**Description**  
As a user, I want to enter two numbers and add them, so that I can get an accurate total without calculating it manually.

**Acceptance criteria**

1. The screen has two input fields and an "Add" button.
2. When both inputs are valid and the user clicks "Add", the system displays their sum.
3. Integers, decimals and negative numbers are accepted.
4. If either field is empty, the system shows "Please enter both numbers" and does not calculate.
5. If either value is not a number, the system shows "Please enter a valid number" and does not calculate.
6. Decimal results are accurate (0.1 + 0.2 displays 0.3).

**Test scenarios**

| Input A | Input B | Expected result |
|---|---|---|
| 2 | 3 | 5 |
| -4 | 10 | 6 |
| 0.1 | 0.2 | 0.3 |
| (empty) | 5 | "Please enter both numbers" |
| abc | 5 | "Please enter a valid number" |

**Out of scope:** Subtraction, multiplication, division and calculation history.

**Assumptions to confirm:** The error message wording and the maximum supported number size are not yet agreed.

If you meant a **bug report** (addition is giving wrong results), send me the inputs, the expected output and the actual output, and I'll rewrite it.
