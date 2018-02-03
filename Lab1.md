## [Link to source code](https://github.com/rmuppala/PythonClass/tree/master/Lab1)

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


# Problem 2:

Accept a sentence of words from user and display the following:

a)	Middle word
b)	Longest word in the sentence
c)	Reverse all the words in sentence 

# Features
split words with space, use len, range fuctions,iterate through array, use array reverse feature from python

# Configuration
Install Python , pyCharm 

# Input:
Spider man movie is Awesome

# Output:  
![](https://github.com/rmuppala/PythonClass/blob/master/Lab1/Documentation/sentense_out.PNG)

# Code Details

1. Define processSentence function
2. Iterate through words print 1 to n-1 Middle words in the sentense
3. Iterate through all the words compare length and set identify index of the long word
4. Iterate through all the words use array ::-1 from python to each word in reverse

![](https://github.com/rmuppala/PythonClass/blob/master/Lab1/Documentation/sentense_code.PNG)

# Explain about the deployment
Just create run/debug configuration

# Limitation
None

# References
Python lesson2  slides, 
Online python tutorial -https://docs.python.org/3/tutorial/

#Problem 2 – Organizing words
Accept a sentence of words from user and display the following:

a)	Middle word
b)	Longest word in the sentence
c)	Reverse all the words in sentence 

#Features
split words with space, use len, range fuctions,iterate through array, use array reverse feature from python

#Configuration
Install Python , pyCharm 

# Input:

12 -5 7 -3 8 9 -2 0 -12 5 4

# Output:  
![](https://github.com/rmuppala/PythonClass/blob/master/Lab1/Documentation/triplets_output.PNG)


1. Define try , exception to handle  char to num conversion error if user not entered number
2. Accept numbers separated by a single space from user
3. Check if minimum 3 numbers entered
4. Convert all the numbers from string to num format
5. Initialize tuple list
6. Go through 3 loops first one i start from 0 go through all numbers, 
   second one j start from i+1 go through all numbers, third one k start from j + 1 go through all numbers
7. Add 3 numbers as tuple to tuple list if sum is zero
8. Print all tuples which got sum zero

![](https://github.com/rmuppala/PythonClass/blob/master/Lab1/Documentation/triplets_code.PNG)

#Explain about the deployment
Just create run/debug configuration

#limitation
None

#References
Python lesson2  slides
Online python tutorial -https://docs.python.org/3/tutorial/





