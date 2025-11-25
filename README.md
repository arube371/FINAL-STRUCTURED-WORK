# FINAL-STRUCTURED-WORK
[Basics.py](https://github.com/user-attachments/files/23743561/Basics.py)
# (- single line comment)
"""
Muti line comment

this is another commented line
"""


# print("this is my name")

# pythion codiong case (snake case)
"""
first_name
mukisa_dan
pops_sky

"""

# Indent
first_name ="chales"
print(first_name)
def investigation_scene():
    print("you arrive at a dimly lit room with clues scatterd around.")
    if flashlight_available:
      print("you can you see bettre with your flashlight.")
    print("you find a note on the table.")
    if flashlight_available:
       print("The note reads, 'the code to the safe is 4732.'")
    else:
      print("the note reads, 'you need to find the flashlight first.'")

def open_safe(code):
    if code == 4732:
     print("The safe opens, revealing a hedden treasure.")
     print("congratulations! you solved the mystery.")
    else:
        print("The safe emains locked. Try again.")
flashlight_available = True

investigation_scene()
safe_code =4732
open_safe(safe_code) 

def display_student_info(name, age):
    print("students Name:", name)
    print("student Age:", age)
    if age < 18:
       print("status: Minor")
    else:
       print("status: Adult") 
       return
    
student_name = "Alice"
student_age = 20    

display_student_info(student_name, student_age)

def calculate_average(numbers):
    sum = 0
    for number in numbers:
        sum+= number
    average =sum / len(numbers)
    return average
    
numbers = [12,8,16,4,20]
average = calculate_average(numbers)
print("Average:", average)
[Bsit- Advent 2025.py](https://github.com/user-attachments/files/23743572/Bsit-.Advent.2025.py)
"""
A fuction is block of code what contains specific logic for our program

## structure
def name(param1, param2, ...):
    logic

Types of functions:
    built-in function
    user_defined functions
    Anoymous functions
    Recursive function
    Higher order function
    pure function
    Impure function
    Callback function
    Method function
    Generater function
"""
 
## user defined fnctions
"""
   returning functions
   void functions

"""
## Returning functions
"""
##  structure of returnning function
def name(param1, param2, ...):
     logic
     return value
"""
## void functions
"""
## structure of void function
def name(param1, param2, ...):
    logic
"""

def addition(number_one, number_two):
    sum = number_one + number_two
    print(sum)

addition(67,9)    
[control_structure.py](https://github.com/user-attachments/files/23743581/control_structure.py)
print("welcome to number teller!")
number =int(input("please enter a number between 1 and 9"))
if number ==1:
    print ("you have entered number_one")
elif number ==2:
    print("you have entered number_two")
elif number ==3:
    print("yuo have entered number_three")
elif number ==4:
    print("you have entered number_four")
elif number ==5:
    print("you have entered numberFive")
elif number ==6:
    print("you have entered number_six")
elif number ==7:
    print("you hav entered number_seven")
elif number ==8:
    print("you have eneted number_eight")
elif number ==9:
    print ("you have entered number_nine")                
else:
    print("lnvalid,please enter anumber between 1 and 9")

    #TODO
    '''
    With the use of the if sentences, write a python that allows an instractor to enter a mark strictly between 0 and 100.

    on reciving the mark, the program has to be asssign a greade basae on you defined clusters ie 80-90 is 91_100 A+ etc. 
    '''  
       
          
print("wellocame to ucu grading  scale")
marks = int(input("please enter marks between 0 and 100"))
if marks >= 91 and marks <= 100:
    print("A+")
elif marks >=81 and marks <=90:
    print("A")
elif marks >=71 and marks <=80:
    print("B+")
elif marks >=61 and marks <=70:
    print("B")
elif marks >=51 and marks <=60:
    print("C+")
elif marks >=41 and marks <=50:
    print("C")
elif marks >=31 and marks <=40:
     print("D+")
elif marks >=21 and marks <=30:
    print("D")
elif marks >=11 and marks <=20:
    print("E")
elif marks >=0 and marks <=10:
    print("fail")
else:
     print("lnvalid please enter a mark between 0 and 100")                    
[course work 2025.py](https://github.com/user-attachments/files/23743584/course.work.2025.py)
  ## difference between Assigning and declaring variables giving a pratical Examples of Each
"Assigning a variable means giving it a value, while declaring a variable means defining its type without assigning a value."
"Examples of assignig and declaring a variable"
"Assigning examples" 
my_variable = 10
"declaring a variable"
my_variable = None 


## convert the variables from sting to integer
age = "8" ## convert to integer
string_int = "8"
string_int = int(string_int)
print(string_int)

length ="56.90" ## convret to lnteger
lenght_str ="56.90"
lenght_flaot = float(lenght_str)
lenght_int = int(lenght_flaot)
print(lenght_int)

height ="34.09944" ## convert to integer
height_str = "34.09944"
height_float = float(height_str)
height_int = int(height_float)
print(height_int)

print("wellocame to ucu grading  scale")
marks = int(input("please enter marks between 0 and 100"))
if marks >= 91 and marks <= 100:
    print("A+")
elif marks >=81 and marks <=90:
    print("A") 
elif marks >=71 and marks <=80:
    print("B+")
elif marks >=61 and marks <=70:
    print("B")
elif marks >=51 and marks <=60:
    print("C+")
elif marks >=41 and marks <=50:
    print("C")
elif marks >=31 and marks <=40:
     print("D+")
elif marks >=21 and marks <=30:
    print("D")
elif marks >=11 and marks <=20:
    print("E")
elif marks >=0 and marks <=10:
    print("fail")
else:
     print("lnvalid please enter a mark between 0 and 100") 
                    

[dictionary.py](https://github.com/user-attachments/files/23743587/dictionary.py)
## way of naming variables
#1 snake_case = "Hello_world"
my_variable = "hello world"
this_is_a_very_long_variable_name = 48

#2 camelcasse = "helloworld"
myVariable = "hello_world"
studentsOfMukonoDistrict = 100

#3 pascalcase = "helloword"
MyVariable = "hellow world"
ThisIsAVeryLongvariableName = 176

#4 kebab_case = "hello_world"
my_variable = "hello_world"
this_is_a_very_long_variable_name =127

#5 screaming snake case = "HELLO_WORLD"
MY_VARIABEL = "HELLO_WORLD"
STUDENTS_OF_MUKONO_DISTICT = 1000

#6 Hungarian notation = "strHelloworld"
strHelloworld = "hello World"
intNumber =100
floatNumber = 100.5

#7 descriptive variable names
def calculate_area_of_circle(radius):
    """calculate the area of a circle given its radius"""
    pi =3.14
    area =pi * (radius ** 2)
    return area

def calculate_area_of_rectangle(lenght, width):
    """calculate rhw area of a rectangle given its lenght and width"""
    area = lenght * width
    return area

def calculate_area_of_square(side):
    """calculate the area of a square given its side lenght"""
    area = side ** 2
    return area

def calculate_area_of_triangle(base,height):
    """calculate the area of a triangle given its base and height"""
    area = 0.6 * base * height
    return area

def calaulate_area_of_trapizoid(base1, base2, height):
    """calaulate the area of a trapizoid given its base1, base2 and height"""
    area =0.5 * (base1 + base2) * height
    return area

def calculate_area_of_parallelogram(base, height):
    """calculate the area of a parallelogram given its base and height"""
    area = base * height
    return area
[final work 20.py](https://github.com/user-attachments/files/23743591/final.work.20.py)
# integers. these are represented with whole numbers which can be postive and negative. like 5,-13
# strigs. these are represented with sequences of characters. like "hello", 'world', """yes"""

# Assign a value 19 to a variable "age"
age = 19
print(f"the valu of age is: {age}")

# Assign the string "python" to a variable "lunguage"
lunguage = "python"
print(f"The value of lunguage is: {lunguage}")


# if and else statements
x= 10 
if x > 5:
    print("x is greater than 5")
else:
    print("X is not greater than 5")

    # if and else statements 
    x = 3 
    if x < 5:
        print("x is less than 5")
    else:
        print("x is notless than 5")

# favorite color
favorite_color = input("what is your favorite color?")
print(f"That's a great color! {favorite_color} is a beatiful color.")
#  covert it to an integer.
number = int(input("please enter a number:"))
if number % 5 == 0:
    print(f"{number} is divisible by 5")
else:
    print(f"{number} is not divisible by 5")
# sum and product of two numbers
a = int(input("Enter number a:"))
b = int(input("Enter number b:"))
print(f"sum = {a+b}")
print(f"product ={a*b}")
[function.py](https://github.com/user-attachments/files/23743597/function.py)
## write a program to print the first 100 numbers 
# for
for number in range(1,201):
    if number%2 == 0:
        if number < 10:
            print(number)

# option 2:
for number in range (0, 201, 2):
    print(number)


## while loop
"""
## syntax
count
while condition
      logic
      increment
"""

number = 0
while number < 2001:
    print(number)
    number +=2
[loops.py](https://github.com/user-attachments/files/23743602/loops.py)
system_email= "charles@gmail.com"
system_password = "password@123"

email = input("Enter an email")
password = input("Enter the password")

if email == system_email:
    if password == system_password:
        print("Login successfull")
        print(f"welcame, {email}")
    else:
        print("Invalid password!")
else:
    print("user doesnot exist")
[Menu.py](https://github.com/user-attachments/files/23743606/Menu.py)
# concession stand program of Skys menu


menu = {"pizza": 4.50,
        "soshi": 3.30,
        "chips": 1.00,
        "soda": 3.00,
        "barger": 3.10,
        "popcorn": 4.00,
        "salad": 1.50,
        "rice": 3.20}

cart =[]
total = 0

print("--------MENU--------")
for key, value in menu.items():
    print(F"{key:10}: ${value:.2f}")
print("------------------------------")

while True:
    food =input("select an item (p to quit): ").lower()
    if food  == "p":
       break
    elif menu.get(food) is not None:
        cart.append(food)

print("-----------YOUR ORDER------------")
for food in cart:
    total += menu.get(food)
    print(food, end=" ")

print()
print(f"total is: ${total:.2f}")
[param.py](https://github.com/user-attachments/files/23743613/param.py)
"""
using a fuction to come up with a simple men

"""
def menu():
    print("1. breakfast")
    print("2. lunch")

def handle_selection(selected_value):
    if selected_value == 1:
        print("you have selected Breakfast")
    elif selected_value == 2:     
        print("you have selected lunch")
    else:
        print("please enter the correct selection")
def main():
    menu()
    selected_value = int(input("please make achoice:"))
    handle_selection(selected_value)
main()        
[practice.py](https://github.com/user-attachments/files/23743615/practice.py)
## data types
"""
Int
string
flaot
boolen
"""

number_one =30 # int
number_two ="79" # str
number_three =56.3 # flaot
number_four =1j # complex
number_five =range(6) # range
number_six =b"Hello" # bytes
number_seven =True # bool
is_present = False
is_attentive = True

## checking for datatype
print(type(number_one))
print(type(number_two))
print(type(number_three))
print(type(number_four))
print(type(number_five))
print(type(number_six))
print(type(number_seven))

## coversion
new_number_two = int(number_two)
print(f"lnteger: {new_number_two} datatype: {type(number_two)}")
age ="7" ## coversion 
string_int ="7"
string_int = int(string_int)
print(string_int)
[practise one.py](https://github.com/user-attachments/files/23743625/practise.one.py)
# M25B13/010,MAWUBA BLAIR
def main():
    print("welcome to the lndentation Race!")
for i in range(5):
    print("current number:", i)
if i % 2 == 0:
    print("Even number.")
else:
    print("old number.")
    print("Race completed!")
main()

def calculate_total_price(item_price, quantity):
    item_total = item_price * quantity
    tax_rate = 0.07
    tax_amount = item_total * tax_rate
    total_price = item_total + tax_amount
    
    discount =0.1
    discount_price = total_price - (total_price * discount)
    return discount_price

item_price = 25.0
quantity =4
print("Total Price:", calculate_total_price(item_price, quantity))


def calculate_average(numbers):
    total = 0
    for number in numbers:
        total +=number
    average = total / len(numbers)
    return average

def classify_average(average):
    if average >= 90:
        return "A"
    elif average >= 80:
          return "B"
    elif average >= 70:
        return "C"
    elif average >= 60:
        return "D"
    return "F"

student_scores =[95,88,72,65,79]
average_score = calculate_average(student_scores)
letter_grade = classify_average(average_score)
print("Average Score:", average_score)
print("Letter Grade!", letter_grade)


def investigation_scene():
    print("you arrive at a dimly lit room with clues scatterd around.")
    if flashlight_available:
      print("you can you see bettre with your flashlight.")
    print("you find a note on the table.")
    if flashlight_available:
       print("The note reads, 'the code to the safe is 4732.'")
    else:
      print("the note reads, 'you need to find the flashlight first.'")

def open_safe(code):
    if code == 4732:
     print("The safe opens, revealing a hedden treasure.")
     print("congratulations! you solved the mystery.")
    else:
        print("The safe emains locked. Try again.")
flashlight_available = True

investigation_scene()
safe_code =4732
open_safe(safe_code) 

def display_student_info(name, age):
    print("students Name:", name)
    print("student Age:", age)
    if age < 18:
       print("status: Minor")
    else:
       print("status: Adult") 
       return
    
student_name = "Alice"
student_age = 20    

display_student_info(student_name, student_age)

def calculate_average(numbers):
    sum = 0
    for number in numbers:
        sum+= number
    average =sum / len(numbers)
    return average
    
numbers = [12,8,16,4,20]
average = calculate_average(numbers)
print("Average:", average)
[README.md](https://github.com/user-attachments/files/23743635/README.md)
# final-work
[variables.py](https://github.com/user-attachments/files/23743639/variables.py)
## Assigning  (differentiate between Assigning and declarin)
## declaring

## value

## data types
"""
Int
strings/characters
flaot
boolen
"""

number_one =30 # int
number_two = 3.27 # flaot
number_three ='5' # str
is_attentive = False
is_present = True

## checking for datatype
print(type(number_one))
print(type(number_two))
print(type(number_three))
print(type(is_attentive))
print(type(is_present))

## coversions
new_number_two = int(number_two)
print(f"integer: {new_number_two} datatype: {type(number_two)}")
age ="8" ##convert to integer
string_int = "8"
string_int = int(string_int)
print(string_int)
