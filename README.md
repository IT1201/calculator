# calculator
# Define a class calculator.
class Calculator:
    def add(self, a, b, c = 0):
        return a + b + c

# Create an instance of class Calculator.
calc = Calculator()

# call add() method using reference variable calcby passing differnt number of
# store the result into variables result1 and result2.
result1 = calc.add(1, 2)     # Calls and with 'c' defaulting tpo 0.
result2 = calc.add(1, 2, 3)   # Calls and with 'c' set to 3.

# Display the results on the console.
print(result1)
print(result2)
