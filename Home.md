## [Link to source code](https://github.com/rmuppala/PythonClass/tree/master/Lab2)

## Author 

Name: Trinada Rajeswari Muppala, Class Id: 32

# Objective:
 Objective:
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

Enter book name  
import sys; print('Python %s on %s' % (sys.version, sys.platform))
sys.path.extend(['C:\\Users\\mraje_000\\Documents\\pythonclass\\Python_Lesson4_SourceCode', 'C:/Users/mraje_000/Documents/pythonclass/Python_Lesson4_SourceCode'])
Java
Enter price : >? 33
Do you want to continue 'Y/N' >? Y
Enter book name  >? Web
Enter price : >? 22
Do you want to continue 'Y/N' >? Y
Enter book name  >? Physics
Enter price : >? 36
Do you want to continue 'Y/N' >? Y
Enter book name  >? Chemistry
Enter price : >? 42
Do you want to continue 'Y/N' >? Y
Enter book name  >? Math
Enter price : >? 66
Do you want to continue 'Y/N' >? N
What is the minimum price you can a buy a book >? 35
What is the maximum price you can a buy a book >? 50
Books Details  {'Chemistry': '42', 'Math': '66', 'Java': '33', 'Web': '22', 'Physics': '36'}
Books can buy in range  35   50   ['Chemistry', 'Physics']
PyDev console: starting.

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



# Explain about the deployment
Just create run/debug configuration

# Limitation:
•	Main program will not execute automatically need to if __name__ == "__main__":
•	Books price, min range, max range are dynamic type if user entered non numeric value will get run time error


# References –Python lesson2  slides, online tutorials
