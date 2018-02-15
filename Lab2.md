[Link to source Code](https://github.com/rmuppala/PythonClass/tree/master/Lab2/src)

## Author 

Name: Trinada Rajeswari Muppala, Class Id: 32

# Objective:
Problem 1 – Identify the books can buy with in range

# Features
Functions, main, dictionary, int

# Configuration
Install Python , pyCharm

# Input
Prompt user to enter the books , use for look exit when user entered ‘N’ to continue

{'Chemistry': '42', 'Math': '66', 'Java': '33', 'Web': '22', 'Physics': '36'}

# Output 

Books can buy in range  35   50   ['Chemistry', 'Physics']

# Full output

![](https://github.com/rmuppala/PythonClass/blob/master/Lab2/Documentation/Lab2_1output.PNG)


# Explain the code:

1.Define function pass books details , min , max range and get books has price within the range of min and max value, return books list fall in that range

   def bookscanbuy( books , minRange, maxRange):
   
    bookslist = []
    
    print("Books Details " , books)
    
    for bookname in books.keys() :
    
        bookvalue = books[bookname]
        
        if ( bookvalue >= minRange and bookvalue <=  maxRange):
        
          bookslist.append(bookname)
          
    return bookslist

2.Create main 

3.Start with cont is ‘Y’

4.Define dictionary

5.Use while loop to read book name, price continue the loop until user entered ‘N’

    def main():
    
    cont='Y'
    
    books = dict()
    
    while cont == 'Y':   #Continue read book until user say 'N'
    
        book = input("Enter book name  " )
        
        price = input("Enter price : " )
        
        books[book] = price  #Create books dictionary
        
        cont = input("Do you want to continue 'Y/N' ")


5.Prompt user to provide min range and max range

     min = input("What is the minimum price you can a buy a book ")
     
     max = input("What is the maximum price you can a buy a book ")

6.Get books names got price with in min , max range by calling bookscanbuy function and print books fall in that range

  blist = bookscanbuy(books, min,max)
  
  print("Books can buy in range " ,  min, " " , max , " ", blist)

![](https://github.com/rmuppala/PythonClass/blob/master/Lab2/Documentation/Lab2_1code.PNG)

# Explain about the deployment

Just create run/debug configuration

# Limitation:
•	Main program will not execute automatically need to if __name__ == "__main__":

•	Books price, min range, max range are dynamic type if user entered non numeric value will get run time error


# References 
Python lesson2  slides, 
online tutorials

# Problem 2 – Modify contact number for one user

# Features
Functions, main, dictionary, len

# Configuration
Install Python , pyCharm

#Input
Users details :  

[{'name': 'Mary', 'email': 'mary@gmail.com', 'number': '9875674322'}, {'name': 'Tania', 'email': 'tania@mail.umkc.edu', 'number': '8889765431'}, {**'name': 'Robert', 'email': 'robert@hotmail.com', 'number': '7654321890'**}, {'name': 'Bill', 'email': 'bill@hotmail.com', 'number': '9345678291'}]


# Output 
User provided user name Robert to change contact number and new contact number

Robert phone number changed from 7654321890 to 9845676544

[{'name': 'Mary', 'email': 'mary@gmail.com', 'number': '9875674322'}, {'name': 'Tania', 'email': 'tania@mail.umkc.edu', 'number': '8889765431'}, {'**name': 'Robert', 'email': 'robert@hotmail.com', 'number': '9845676544'**}, {'name': 'Bill', 'email': 'bill@hotmail.com', 'number': '9345678291'}]

 Full output

![](https://github.com/rmuppala/PythonClass/blob/master/Lab2/Documentation/Lab2_2output.PNG)
![](https://github.com/rmuppala/PythonClass/blob/master/Lab2/Documentation/Lab2_2output2.PNG)


# Explain the code:

1. Define function pass users list, name of the user contact to change and contact number

   def modifyContact(contList, name, phno):
   
    for cont in contList:
    
        if(cont["name"] == name):
        
            cont["number"] = phno
            
2.	Create main 

3.	Start with cont is ‘Y’

4.	Use while loop and get all user details name, number, email continue the loop until user entered ‘N’.  Each user details create as dictionary and add to users list

    def main():
    
    cont='Y'
    
    contList = list()

    while cont == 'Y':   #Read user details
    
        contDetl = dict() #each user details
        
        name = input("Enter username  " )
        
        phno = input("Enter contat number : " )
        
        if(len(phno) != 10): #exit if phone number is not 10 digits
        
            print("Phone number should be 10 digit")
            
            exit()
        email = input("Enter email id")
        
        contDetl["name"] = name
        
        contDetl["number"] = phno
        
        contDetl["email"] = email
        
        contList.append(contDetl) #create users list
        
        cont = input("Do you want to continue 'Y/N' ")

5.   Get the name of the user and contact number to modify

     contName = input("Enter contact name to modify contact number")
     
      newph = input("Enter new contact number for " + contName)

6.  Print users list, Update user contact by calling the function modifyContact  and print the new contacts list

	print("Users details : " , contList)

	modifyContact(contList, contName, newph)

	print("New user details after modifying phone number : " , contList)

![](https://github.com/rmuppala/PythonClass/blob/master/Lab2/Documentation/Lab2_2code.PNG)

# Explain about the deployment
Just create run/debug configuration

# Limitation:
•	Main program will not execute automatically need to if __name__ == "__main__":

•	Python function argument is call by Reference, needs to be careful. Original list is getting modified 

# References 
online tutorials, python class slides


# Problem 4 

 Create 15 random numbers between 0 to 20 and print most frequest number in the list

# Features : numpy

# Configuration:  Install Python , pyCharm

# Input

   Random numbers generated using numpy
   [ 7  8  5  8 17 16 19  0 15  8 16  6  7 18 12]

# Output 

    Frequest number in the list:
    8

![](https://github.com/rmuppala/PythonClass/blob/master/Lab2/Documentation/Lab2_4output.PNG)

# Explain the code

1.	Import numpy, and generate random integer numbers

import numpy as npy

rnums = npy.random.randint(0, 20, 15)

print("Numbers List:")

print(rnums)

2.	Call numpy bincount method Counts number of occurrences of each value in array, call argmax which provides the maximum value which number occurs the most

print("Frequest number in the list:")

print(npy.bincount(rnums).argmax())

![](https://github.com/rmuppala/PythonClass/blob/master/Lab2/Documentation/Lab2_4code.PNG)

# Explain about the deployment

Just create run/debug configuration

# Limitation:

   Just learning numpy don’t know much limitation. 

# References 
online tutorials, python class slides