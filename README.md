# 19AI304-Fundamentals-of-C-Programming-2025-Odd-M6
# IAPR-6- Module 6 - FoC
## 11. Implementation of the concept of pointer to function.
## 12. Implementation of programs using structure and union.
## 13. Implementation of programs for different storage classes.
# Ex.No:26
  Develop a C program using static storage class in function with parameter and without return to display the incremental float values as indicated in the following output.
| Input | Output                                       |
|-------|----------------------------------------------|
| 1     | 101.25&nbsp;&nbsp;201.50&nbsp;&nbsp;301.75&nbsp;&nbsp;402.00&nbsp;&nbsp;502.75 |
# Date : 8/12/2026
# Aim:
To develop a C program using the static storage class in a function with a parameter and without a return value to display the required output.
# Algorithm:
### Step 1:
  Start
### Step 2: 
  Include the standard input-output library: #include<stdio.h>.
### Step 3:
  a. Declare an integer variable `input` to store the user’s number.  
  b. Inside the function `display(int n)`, declare a static float variable `base` and initialize it to 100.25.
### Step 4:
  Read an integer from the user and store it in `input`.
### Step 5:
  Call the function `display(input)` five times.
### Step 6:
  Inside the `display` function, for each call:  
  a. Calculate the sum of `base` and `n`.  
  b. Display the value.  
  c. Increase the value of `base` by 100.25.
### Step 7:
  Repeat Step 6 for all function calls.
### Step 8:
  Stop
# Program:
<img width="862" height="607" alt="Screenshot 2026-12-20 134147" src="https://github.com/user-attachments/assets/fcfa1b25-2738-4d40-97de-556c965cd511" />
<img width="853" height="86" alt="Screenshot 2026-12-20 134218" src="https://github.com/user-attachments/assets/281a5278-969a-42a0-9582-2c3354f48b73" />


# Output:
<img width="478" height="111" alt="Screenshot 2026-12-20 140400" src="https://github.com/user-attachments/assets/723fddf4-1ee0-441e-895f-1d1e61a8df5b" />


# Result: 
Thus, the program was implemented and executed successfully, and the required output was obtained.


# 19AI304-Fundamentals-of-C-Programming-2025-Odd-M6
# IAPR-6- Module 6 - FoC
# Ex.No:27
  Implement a C program to perform arithmetic operations (addition, subtraction, multiplication, division) on two integers using function pointers. The user should input two numbers and select the desired operation from a menu.
# Date : 8/12/2026
# Aim:
  To implement a C program that uses function pointers to perform arithmetic operations (add, subtract, multiply, divide) on two integers based on user choice.
# Algorithm:
### Step 1:
  Start
### Step 2: 
  Include the standard input-output library: #include<stdio.h>.
### Step 3:
  Declare four functions to perform arithmetic operations:  
  - `add(int a, int b)`  
  - `subtract(int a, int b)`  
  - `multiply(int a, int b)`  
  - `divide(int a, int b)`
### Step 4:
  Declare a function pointer `int (*operation)(int, int)` to point to any of the arithmetic functions.
### Step 5:
  Input two integers from the user (`num1` and `num2`).
### Step 6:
  Display a menu for the user to choose an operation:  
  - Add  
  - Subtract  
  - Multiply  
  - Divide
### Step 7:
  Read the user’s choice.
### Step 8:
  Use a switch statement to assign the function pointer `operation` to the appropriate function based on the user’s choice.  
  - **Step 8.1:** If the choice is 4 (divide), check if the second number is zero. If yes, display an error and terminate.  
  - **Step 8.2:** If the choice is invalid, display an error and terminate.
### Step 9:
  Call the function using the function pointer and store the result in a variable `result`.
### Step 10:
  Display the result.
### Step 11:
  Stop
# Program:
<img width="861" height="600" alt="Screenshot 2026-12-20 134558" src="https://github.com/user-attachments/assets/8bf045be-86ec-4c45-9b4c-ca39d7d7677e" />
<img width="854" height="550" alt="Screenshot 2026-12-20 134617" src="https://github.com/user-attachments/assets/1dbba7fa-21e4-4102-a7c7-16b6c31ce857" />
<img width="855" height="610" alt="Screenshot 2026-12-20 134637" src="https://github.com/user-attachments/assets/2b6a30c2-24eb-4360-a336-2ae0fe552254" />
<img width="842" height="196" alt="Screenshot 2026-12-20 134648" src="https://github.com/user-attachments/assets/5dd035c8-cfa5-4c2f-a720-6fdc33d19b11" />




# Output:
<img width="336" height="247" alt="Screenshot 2026-12-20 134711" src="https://github.com/user-attachments/assets/35e9be32-4d26-435d-9c1d-2e75463fe08c" />

# Result: 
Thus, the program was implemented and executed successfully, and the required output was obtained.

# 19AI304-Fundamentals-of-C-Programming-2025-Odd-M6
# IAPR-6- Module 6 - FoC
# Ex.No:28
  Develop a C program to store details of n employees (employee number, name, and salary) using structures, and display the employee(s) with the highest salary.
# Date : 8/12/2026
# Aim:
  To develop and implement a C program that uses a structure to store employee details (employee number, name, and salary) and determine the employee(s) with the highest salary.
# Algorithm:
### Step 1:
  Start
### Step 2: 
  Include the standard input-output library: #include<stdio.h>.
### Step 3:
  Define a structure `employee` with the following members:  
  - `eno` (employee number)  
  - `ename` (employee name)  
  - `salary` (employee salary)
### Step 4:
  Declare an array of structures to store details of multiple employees.
### Step 5:
  Input the number of employees, `n`.
### Step 6:
  For each employee (`i = 0` to `n-1`), do the following:  
  - **Step 6.1:** Input employee number.  
  - **Step 6.2:** Input employee name (allow spaces).  
  - **Step 6.3:** Input employee salary.  
  - **Step 6.4 (Optional):** Print the entered details for verification.
### Step 7:
  Initialize a variable `high` with the salary of the first employee.
### Step 8:
  For each employee (`i = 1` to `n-1`), do the following:  
  - **Step 8.1:** Compare employee salary with `high`.  
  - **Step 8.2:** If the salary is greater than `high`, update `high` with this salary.
### Step 9:
  Print the details of employee(s) whose salary matches `high`:  
  - **Step 9.1:** Loop through all employees.  
  - **Step 9.2:** If employee salary equals `high`, print employee number, name, and salary.
### Step 10:
  Stop
# Program:
<img width="869" height="628" alt="Screenshot 2026-12-20 135149" src="https://github.com/user-attachments/assets/8b848048-7508-4c3d-9eca-962196057034" />
<img width="851" height="604" alt="Screenshot 2026-12-20 135210" src="https://github.com/user-attachments/assets/668f3419-e923-48c1-ad4f-16aaedee39b0" />
<img width="865" height="407" alt="Screenshot 2026-12-20 135222" src="https://github.com/user-attachments/assets/c1992de2-3a98-45de-b854-9ac164b4d62a" />



# Output:
<img width="411" height="463" alt="Screenshot 2026-12-20 135232" src="https://github.com/user-attachments/assets/9f6406d4-8b5b-4b11-9957-aa87e82ec6e3" />

# Result: 
Thus, the program was implemented and executed successfully, and the required output was obtained.


# 19AI304-Fundamentals-of-C-Programming-2025-Odd-M6
# IAPR-6- Module 6 - FoC
# Ex.No:29
  Create the C program to calculate the present age of a person by passing structure as a reference.
# Date : 8/12/2026
# Aim:
  To create a C program that uses a structure to store the current date and birth date, and to calculate the person’s present age in years, months, and days by passing the structure as a reference.
# Algorithm:
### Step 1:
  Start
### Step 2: 
  Include the standard input-output library: #include<stdio.h>.
### Step 3:
  Define a structure named `date` with members to store:  
  - Current date (`c_date`, `c_month`, `c_year`)  
  - Birth date (`b_date`, `b_month`, `b_year`)  
  - Calculated age (`cal_date`, `cal_month`, `cal_year`)
### Step 4:
  Initialize a structure variable with the current date and birth date values.
### Step 5:
  Pass the structure variable to a function `findAge()` by reference.
### Step 6:
  Inside `findAge()`:  
  - a. Declare an integer array `month[]` to store the number of days in each month.  
  - b. If the birth date is greater than the current date:  
     - Add the number of days of the previous month to the current date.  
     - Decrease the current month by 1.  
  - c. If the birth month is greater than the current month:  
     - Decrease the current year by 1.  
     - Add 12 to the current month.  
  - d. Calculate the age in days, months, and years by subtracting the corresponding birth values from the current values.
### Step 7:
  Return the structure pointer containing the calculated age.
### Step 8:
  Display the calculated age (years, months, and days) in the `main` function.
### Step 9:
  Stop
# Program:
<img width="859" height="613" alt="Screenshot 2026-12-20 135610" src="https://github.com/user-attachments/assets/34494549-be1b-42be-ad0a-2001da5b5699" />
<img width="847" height="606" alt="Screenshot 2026-12-20 135627" src="https://github.com/user-attachments/assets/2c93741c-b74c-4e1a-b801-8b221bd5c85b" />
<img width="849" height="193" alt="Screenshot 2026-12-20 135638" src="https://github.com/user-attachments/assets/9c55a168-b1b6-4fcc-9f0a-d59e2fd9394d" />



# Output:
<img width="602" height="213" alt="Screenshot 2026-12-20 135654" src="https://github.com/user-attachments/assets/6c61aa32-fa60-4103-ad56-5220b03a9a08" />

# Result: 
Thus, the program was implemented and executed successfully, and the required output was obtained.


# 19AI304-Fundamentals-of-C-Programming-2025-Odd-M6
# IAPR-6- Module 6 - FoC
# Ex.No:30
  Build a C program to demonstrate the use of a pointer to a union. Store an integer value in a union, access it using a union pointer, and display it as both an integer and a character.
# Date : 8/12/2026
# Aim:
  To build a program in C that uses a pointer to a union to store an integer value and display it in both integer and character format.
# Algorithm:
### Step 1:
  Start
### Step 2: 
  Include the standard input-output library: #include<stdio.h>.
### Step 3:
  Define a union `abc` with the following members:  
  - `int a`  
  - `char b`
### Step 4:
  Declare a union variable `var` of type `abc`.
### Step 5:
  Declare a pointer `ptr` of type `union abc*`.
### Step 6:
  Assign the address of `var` to `ptr`.
### Step 7:
  Store an integer value (e.g., 90) in `var.a`.
### Step 8:
  Access and print the value of `a` using the pointer `ptr` in integer format.
### Step 9:
  Access and print the same value using the pointer `ptr` in character format.
### Step 10:
  Stop
# Program:
<img width="862" height="592" alt="Screenshot 2026-12-20 140110" src="https://github.com/user-attachments/assets/6483bded-049d-48e0-88af-92092d2b7217" />

# Output:
<img width="405" height="113" alt="Screenshot 2026-12-20 140116" src="https://github.com/user-attachments/assets/f1bf799a-f764-40a2-9bb9-1a0caadf0b95" />

# Result: 
Thus, the program was implemented and executed successfully, and the required output was obtained.


