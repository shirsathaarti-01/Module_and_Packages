# Python Modules and Higher Order Functions

## Description
In this project, I have learned Python Modules and Higher Order Functions with simple examples.

## Topics Covered

1. **Modules**
   - What is Module?
   - Types of Modules
   - Built-in Modules

2. **Math Module**
   - sqrt()
   - factorial()
   - ceil()
   - floor()
   - pow()
   - pi

3. **Random Module**
   - random()
   - randint()
   - choice()
   - shuffle()
   - sample()

4. **UUID Module**
   - Generate Unique ID using uuid4()

5. **Higher Order Functions**
   - What is Higher Order Function?
   - Function as an Argument

6. **Sort Function**
   - Ascending Order
   - Descending Order
   - Key Parameter

7. **Map Function**
   - Apply function to every element.

8. **Filter Function**
   - Filter elements based on conditions.

## Technologies Used
- Python
- VS Code
- Git & GitHub

## Learning Outcome
I learned how to use Python modules, mathematical functions, random values, UUID, sorting, map(), filter() and higher order functions with practical examples.

## Author
Python Learner

##__name__ and __main__

-->__name__ is a special variable in Python that determines whether a script is being run directly or imported as a module into another script.

* Understanding __name__
-> Every Python script has a built-in variable called __name__.

--> If the script is run directly, __name__ is set to "__main__".

--> If the script is imported as a module, __name__ is set to the module name.

* Using if __name__ == "__main__"

-->This condition ensures that certain code runs only when the script is executed directly, not when imported.

* Why Use if __name__ == "__main__"?
-->  Prevents execution when imported
-->  Useful for testing/debugging scripts
-->  Makes code reusable as both a script and a module

* Summary

--> __name__ is "__main__" when a script is run directly.

--> __name__ is the module name when the script is imported.

--> if __name__ == "__main__" ensures that code runs only when executed directly.s

