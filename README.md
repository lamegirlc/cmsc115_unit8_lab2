# Reflection – AI Number Program Lab

## GitHub Repo

https://github.com/lamegirlc/cmsc115_unit8_lab2

## Iteration 1

**What the AI code does:**
- The code adds all the numbers in the array and returns their sum.

**Tests passed/failed:**
- testBasicArray, testEmptyArray, and testNegativeNumbers failed.

**What surprised you:**
- I was surprised that AI assumed the method should add the numbers because the prompt was not specific enough.

**Commit message:**
- Iteration 1: AI-generated implementation

---

## Iteration 2

**What changed:**
- The method now finds the largest number instead of adding all the numbers together.

**What improved:**
- The basic array and negative number tests now pass.

**What still failed and why:**
- testEmptyArray failed because the method tries to access the first element of an empty array.

**Commit message:**
- Iteration 2: largest value implementation


---

## Iteration 3

**Final behavior:**
- The method returns the largest integer in an array. If the array is empty, it returns Integer.MIN_VALUE.

**What was fixed:**
- An if statement was added to check for an empty array before accessing the first element. All JUnit tests passed.

**What you learned:**
- I learned that checking for special cases is important when writing code.

**Commit message:**
- Iteration 3: final version passing all tests

---

## Final Reflection

**How did AI responses change across prompts?**
- As the prompts became more specific, the AI generated more accurate code that met the program requirements.

**How did testing affect your changes?**
- Testing helped me identify what was wrong with each version and what needed to be improved.

**What did version control help you understand?**
- Git helped me track each version of the program and see how the code improved throughout the three iterations.