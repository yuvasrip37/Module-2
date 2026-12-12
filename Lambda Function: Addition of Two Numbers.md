# Lambda Function in Python: Addition of Two Numbers

## 🎯 Aim
To write a Python program that defines a **lambda function** which takes two arguments `a` and `b`, and returns their sum.

## 🧠 Algorithm
1. Get two integer inputs from the user.
2. Use a **lambda function** to define a function `f` that returns `a + b`.
3. Call the function with the user inputs and print the result.

## 🧾 Program
a = int(input("Enter first number: "))
b = int(input("Enter second number: "))

f = lambda a, b: a + b

print("Sum:", f(a, b))

## Output
Enter first number: 8
Enter second number: 12
Sum: 20

## Result
Thus, a Python program defining a `lambda` function `f` to compute the sum (`a + b`) of two user-entered integers and print the result was written and executed successfully, and the output was verified.
