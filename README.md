# Khushi-Aggarwal
This is my GitHub Account where I store all my coding projects that I have built overtime through my learning experiences and knowledge of the languages. 
<br>
Author - Khushi Aggarwal 

def add(a,b):
   return a+b 
def subtract(a,b):
   return a-b
def multiply(a,b):
   return a*b
def divide (a,b):
   if b == 0:
      return " Division by Zero is not possible"
   else:
      return a/b 

print("========== SIMPLE CALCULATOR ==========")
again = "Yes"
while again[0]=="Y" or again[0] == "y":
   try:  
     num1 = float(input("Enter 1st number = "))
     num2 = float(input("Enter 2nd number = "))
   
   except ValueError :
       print("Invalid Data has been entered , Enter valid numbers instead ")
       continue 
   
   print("Select an operation to perform:")
   print("1.Addition ")
   print("2.Subtraction")
   print("3.Multiplication")
   print("4.Divison")

   while True:
      choice = input("Enter your choice of operation (1-4) :")
      
      if choice in ("1","2","3","4"):
         break 
      else:
         print ("Choose a valid operation")
   
   if choice == "1":
        result = add(num1,num2)
   elif choice == "2":
       result = subtract(num1,num2)       
   elif choice == "3":
          result = multiply(num1,num2)
   elif choice == "4":
       result = divide(num1,num2)
   else:
       result = "Invalid input"

   if choice =="1":
       operator = "+"
   elif choice == "2":
       operator = "-"
   elif choice == "3":
       operator = "*"
   elif choice == "4":
       operator = "/"

   print("Calculations = ", num1, operator , num2)
   print("Result:", result)
   
   again = input("Do you want to continue the calculations ? : Yes or No ")
