&#x20;                                                 **python programs unit 2**



**1.# Program to find squares of numbers using map()**



numbers = \[1, 2, 3, 4, 5]

squares = list(map(lambda x: x\*\*2, numbers))



print("Original List:", numbers)

print("Squares:", squares)



Output:



Original List: \[1, 2, 3, 4, 5]

Squares: \[1, 4, 9, 16, 25]



**2.# Program to filter even numbers using filter()**



numbers = \[1, 2, 3, 4, 5, 6, 7, 8]

even\_numbers = list(filter(lambda x: x % 2 == 0, numbers))



print("Even Numbers:", even\_numbers)



Output:



Even Numbers: \[2, 4, 6, 8]



**3.# Program to find the sum of list elements using reduce()**



from functools import reduce



numbers = \[1, 2, 3, 4, 5]

sum\_of\_numbers = reduce(lambda x, y: x + y, numbers)



print("Sum:", sum\_of\_numbers)



Output:



Sum: 15



**4.# Program to sort a list of tuples based on the second element**



data = \[(1, 3), (4, 1), (2, 2), (5, 0)]

sorted\_data = sorted(data, key=lambda x: x\[1])



print("Sorted Data:", sorted\_data)



Output:



Sorted Data: \[(5, 0), (4, 1), (2, 2), (1, 3)]



**5.# Program to calculate factorial using recursion**



def factorial(n):

&#x20;   if n == 0 or n == 1:

&#x20;       return 1

&#x20;   return n \* factorial(n - 1)



num = 5

print(f"Factorial of {num}:", factorial(num))



Output



Factorial of 5: 120





**6.#Write a Python program to read a student’s name, age, and course from the user and display the information in a formatted manner.**



Read student details from user

name = input("Enter student's name: ")

age = input("Enter student's age: ")

course = input("Enter student's course: ")

Display the information in formatted manner

print("\\n--- Student Details ---")

print(f"Name : {name}")

print(f"Age : {age}")

print(f"Course : {course}")



output:Enter student's name: Rahul

Enter student's age: 20

Enter student's course: Computer Science



\--- Student Details ---

Name : Rahul

Age : 20

Course : Computer Science



**7.#Write a Python program to check whether a given year is a leap year.**

**Read year from user**



year = int(input("Enter a year: "))

Check leap year condition

if (year % 4 == 0 and year % 100 != 0) or (year % 400 == 0):

print(f"{year} is a Leap Year")

else:

print(f"{year} is Not a Leap Year")



output: Enter a year: 2024

2024 is a Leap Year



**8.#Write a Python program to display the multiplication table of a given number**.



num = int(input("Enter a number: "))

Display multiplication table

print(f"\\nMultiplication Table of {num}:")

for i in range(1, 11):

print(f"{num} x {i} = {num \* i}")



output:Enter a number: 5



Multiplication Table of 5:

5 x 1 = 5

5 x 2 = 10

5 x 3 = 15

5 x 4 = 20

5 x 5 = 25

5 x 6 = 30

5 x 7 = 35

5 x 8 = 40

5 x 9 = 45

5 x 10 = 50



**9.#Write a Python program to define a function that accepts two numbers and returns their greatest common divisor (GCD).**



def find\_gcd(a, b):

while b != 0:

a, b = b, a % b

return a

Read inputs from user

num1 = int(input("Enter first number: "))

num2 = int(input("Enter second number: "))

Call function and display result

gcd = find\_gcd(num1, num2)

print(f"The GCD of {num1} and {num2} is {gcd}")



output:Enter first number: 24

Enter second number: 36

The GCD of 24 and 36 is 12



**10.#Write a Python program that handles the following exceptions:**



**Division by zero.** 

Invalid input (non-numeric values).

Use try, except, else, and finally blocks.

try:

**# Taking input from user**

num1 = float(input("Enter first number: "))

num2 = float(input("Enter second number: "))

**# Performing division**

result = num1 / num2

except ValueError:

print("Error: Invalid input! Please enter numeric values.")

except ZeroDivisionError:

print("Error: Division by zero is not allowed.")

else:

print(f"Result of division: {result}")

finally:

print("Program execution completed.")



output:

Enter first number: 20

Enter second number: 4

Result of division: 5.0

Program execution completed.



Enter first number: 10

Enter second number: 0

Error: Division by zero is not allowed.

Program execution completed.



Enter first number: abc

Error: Invalid input! Please enter numeric values.

Program execution completed.



**11.#Write a Python program demonstrating single inheritance using a base class Person and a derived class Student.**



**Base class**

**class Person:**

def init(self, name, age):

self.name = name

self.age = age

def display\_person(self):

&#x20;   print(f"Name: {self.name}")

&#x20;   print(f"Age: {self.age}")

Derived class (inherits from Person)

**class Student(Person):**

def init(self, name, age, course):

\# Calling the base class constructor

super().init(name, age)

self.course = course

def display\_student(self):

&#x20;   self.display\_person()

&#x20;   print(f"Course: {self.course}")

**Creating object of Student class**

name = input("Enter name: ")

age = int(input("Enter age: "))

course = input("Enter course: ")

student = Student(name, age, course)

**Display details**

print("\\n--- Student Details ---")

student.display\_student()



output:

Enter name: Ravi

Enter age: 21

Enter course: BCA



\--- Student Details ---

Name: Ravi

Age: 21

Course: BCA



**12.#To perform basic operations on Python lists.**

**Program:**

**# List Operations**



numbers = \[10, 20, 30, 40]



print("Original List:", numbers)



numbers.append(50)

print("After Append:", numbers)



numbers.insert(2, 25)

print("After Insert:", numbers)



numbers.remove(30)

print("After Remove:", numbers)



print("Length of List:", len(numbers))



print("List Elements:")

for item in numbers:

&#x20;   print(item)

Output:

Original List: \[10, 20, 30, 40]

After Append: \[10, 20, 30, 40, 50]

After Insert: \[10, 20, 25, 30, 40, 50]

After Remove: \[10, 20, 25, 40, 50]

Length of List: 5



**13.#To demonstrate tuple operations in Python.**

**Program:**



fruits = ("Apple", "Banana", "Mango", "Orange")



print("Tuple Elements:", fruits)

print("First Element:", fruits\[0])

print("Length of Tuple:", len(fruits))



for item in fruits:

&#x20;   print(item)



Output:

Tuple Elements: ('Apple', 'Banana', 'Mango', 'Orange')

First Element: Apple

Length of Tuple: 4



**14.#To perform basic set operations.**

**Program:**



set1 = {10, 20, 30, 40}

set2 = {30, 40, 50, 60}



print("Union:", set1.union(set2))

print("Intersection:", set1.intersection(set2))

print("Difference:", set1.difference(set2))



set1.add(70)

print("Updated Set:", set1)



Output:

Union: {50, 20, 40, 10, 60, 30}

Intersection: {40, 30}

Difference: {10, 20}





**15.#To perform dictionary operations.**

**Program:**



student = {

&#x20;   "Name": "Priya",

&#x20;   "Age": 20,

&#x20;   "Department": "CSE"

}



print(student)



student\["Marks"] = 85



for key, value in student.items():

&#x20;   print(key, ":", value)



Output:

{'Name': 'Priya', 'Age': 20, 'Department': 'CSE'}

Name : Priya

Age : 20

Department : CSE

Marks : 85



**16.#To perform string operations.**

**Program:**

text = "Python Programming"



print(text.upper())

print(text.lower())

print(len(text))

print(text.replace("Python", "Java"))



Output:

PYTHON PROGRAMMING

python programming

18

Java Programming



**17.#To find the largest element in a list.**

**Program:**



numbers = \[12, 45, 67, 23, 89, 34]



largest = max(numbers)



print("List:", numbers)

print("Largest Element:", largest)



Output:

List: \[12, 45, 67, 23, 89, 34]

Largest Element: 89



**18.#To count the frequency of characters in a string.**

**Program:**



text = "python"



frequency = {}



for ch in text:

&#x20;   if ch in frequency:

&#x20;       frequency\[ch] += 1

&#x20;   else:

&#x20;       frequency\[ch] = 1



print(frequency)



Output:

{'p': 1, 'y': 1, 't': 1, 'h': 1, 'o': 1, 'n': 1}



**19.#To remove duplicate elements from a list.**

**Program:**



numbers = \[10, 20, 30, 20, 40, 10, 50]



unique\_numbers = list(set(numbers))



print("Original List:", numbers)

print("Unique List:", unique\_numbers)



Output:

Original List: \[10, 20, 30, 20, 40, 10, 50]

Unique List: \[40, 10, 50, 20, 30]



**20.#To reverse a string using slicing.**

**Program:**

text = "Engineering"



reversed\_text = text\[::-1]



print("Original String:", text)

print("Reversed String:", reversed\_text)



Output:

Original String: Engineering

Reversed String: gnireenignE





**21.#To merge two dictionaries.**

**Program:**



dict1 = {"A": 1, "B": 2}

dict2 = {"C": 3, "D": 4}



merged\_dict = dict1 | dict2



print("Dictionary 1:", dict1)

print("Dictionary 2:", dict2)

print("Merged Dictionary:", merged\_dict)



Output:

Dictionary 1: {'A': 1, 'B': 2}

Dictionary 2: {'C': 3, 'D': 4}

Merged Dictionary: {'A': 1, 'B': 2, 'C': 3, 'D': 4}



**22. #To find the sum of two numbers using a user-defined function.**

**Program:**

def add(a, b):

&#x20;   return a + b



result = add(10, 20)



print("Sum =", result)



Output:

Sum = 30



**23.#To check whether a number is even or odd using function.**

**Program:**

def check\_even\_odd(num):



&#x20;   if num % 2 == 0:

&#x20;       print(num, "is Even Number")

&#x20;   else:

&#x20;       print(num, "is Odd Number")



check\_even\_odd(15)



Output:

15 is Odd Number



**24.#To calculate sum of list elements using function.**

**Program:**

def list\_sum(numbers):

&#x20;   return sum(numbers)



data = \[10, 20, 30, 40]



print("Sum =", list\_sum(data))



Output:

Sum = 100



**25.#To find the largest among three numbers without using max() function.**

**Program:**

def maximum(a, b, c):



&#x20;   if a >= b and a >= c:

&#x20;       return a

&#x20;   elif b >= a and b >= c:

&#x20;       return b

&#x20;   else:

&#x20;       return c



result = maximum(25, 40, 15)



print("Largest Number =", result)



Output:

Largest Number = 40



**26.#To calculate factorial of a number using recursion.**

**Program:**

def factorial(n):

&#x20;   if n == 0 or n == 1:

&#x20;       return 1

&#x20;   else:

&#x20;       return n \* factorial(n - 1)



num = 5



print("Factorial =", factorial(num))



Output:

Factorial = 120



**27.#To check whether a string is palindrome using recursion.**

**Program:**

def palindrome(text):



&#x20;   if len(text) <= 1:

&#x20;       return True



&#x20;   if text\[0] == text\[-1]:

&#x20;       return palindrome(text\[1:-1])

&#x20;   else:

&#x20;       return False



word = "madam"



if palindrome(word):

&#x20;   print(word, "is Palindrome")

else:

&#x20;   print(word, "is Not Palindrome")



Output:

madam is Palindrome



**28.# To generate Fibonacci series using iterative method.**

**Program:**

n = 6



a = 0

b = 1



print("Fibonacci Series:")



for i in range(n):

&#x20;   print(a, end=" ")

&#x20;   

&#x20;   c = a + b

&#x20;   a = b

&#x20;   b = c



Output:

Fibonacci Series:

0 1 1 2 3 5



**29.#To demonstrate the use of lambda function.**

**Program:**

square = lambda x: x \* x



print("Square =", square(5))



Output:

Square = 25



**30.#To demonstrate callback function in Python.**

**Program:**

def display(message):

&#x20;   print("Message:", message)



def callback\_function(func):

&#x20;   func("Welcome to Python")



callback\_function(display)



Output:

Message: Welcome to Python



**31.#To reverse a string using recursion.**

**Program:**

def reverse\_string(text):

&#x20;   if len(text) == 0:

&#x20;       return text

&#x20;   else:

&#x20;       return reverse\_string(text\[1:]) + text\[0]



print(reverse\_string("Python"))



Output:

nohtyP



