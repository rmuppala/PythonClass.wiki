[Link to source Code](https://github.com/rmuppala/PythonClass/tree/master/Lab2/src)

## Author 

Name: Trinada Rajeswari Muppala, Class Id: 32

# Objective:
# Problem 1 - Password Validation
Create validation password program , check following critiria
a)	The password length should be in range 6-16 characters
b)	Should have atleast one number
c)	Should have atleast  one special character in [$@!*] 
d)	Should have atleast  one lowercase and atleast  one uppercase character

# Features
String operations, use string functions len, isnumeric, islower, isupper
Go through Array to check special char

# Configuration
Install Python , pyCharm 

# Input:
Invalid password - m56&ypg, 
Valid password  - superB0wl$reat


# Output:  
# Invalid Password
![](https://github.com/rmuppala/PythonClass/blob/master/Lab1/Documentation/passwd_output1.PNG)

# Valid Password
![](https://github.com/rmuppala/PythonClass/blob/master/Lab1/Documentation/passwd_output2.PNG)

# Code Details
Explain the code
1. Accept password from user

2. Get length of password

3. Define boolean variables and set all the boolean variables to false
4. Check length if length invalid set invalidLength true
5. Check if char is numeric, set digityes to True
6. Check if char is lower, set loweryes to True
7. Check if char is upper, set upperyes to True
8. Check if any char is special char $@!* , set specialChar  to True
9. Any one bollean value is False then print password is invalid

![](https://github.com/rmuppala/PythonClass/blob/master/Lab1/Documentation/password_code.PNG)

# Deployment Details

Just create run/debug configuration

# Limitation

Already working in Java first thought of putting regExp

# References
Python lesson2  slides 
Online python tutorial -https://docs.python.org/3/tutorial/