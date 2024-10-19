**Python:** Python is an interpreted, high level programming language. it was created by Guido Van Rossum, and released in 1991.

### **what can Python Do?**
 **Python can perform various task incuding:**
* Data Science and Analytics
* Web Development
* Automation Scripting
* Game Development

***

### How to print something on console?
* **print("Hello Monishka") ->** Hello Monishka 
* **print "Hello Monishka" ->** you will get syntax error message - missing parenthesis.
* **print("Hello Monishka) ->** you will get syntax error message
* **print() ->** blank line

**Exercise 1: In this you are using 3 print function for printing 3 lines on the console.**
* **print("First Program - python print function")**
* **print("it is declared like this:")**
* **print("print('what to print')")**

`Note: In python we can use both double quotes and single quotes to print string.`

**\n** : is used to print the record in the next line.
* **print("Hello Monishka \n How are you? \n I am good")**

**output:**
> - Hello Monishka
> - How are you?
> - I am good


***


# String Manipulation:

### How to concatenate two string in python?
* **print("Hello" + "Monishka")**
> this will print -> HelloMonishka (with No space).
* **print("Hello " + "Monishka")**
* **print("Hello" + " Monishka")**
* **print("Hello" + " " + "Monishka")**
> this will print -> Hello Monishka (With space)


***

# input() function in python
To take input from the user we will use input() function. by default whatever we enter in the input() function, it is consider as string value.

**syntax :** input("_prompt")

prompt-> is just a message that will display on the console screen before taking the input from the user.

* **input("What is your name?")**
> what is your name?**Monishka** (user needs to be typed here on the console...)

* **print("Hello" + " " input("What is your name?"))**

> what is your name?**Monishka** (user needs to be typed here on the console...)

> Hello Monishka [first print function call input() function then input() function result will concatenate with string.]

***

# Variables in python

Variables are just containers to store some value. There is no need to declare variable in python before it use.

* **name=input("What is your name?")**
* **print(name)**
* **length=len(name)**
* **print(length)**

> What is your name?**Monishka** (user needs to be enter name then it will store in "name" variable)

> Monishka

> 8 

* **a=1**
* **b="Monishka"**
* **print(a)**
* **print(b)**
* **print(a + b)** -> it will throw Type error bcoz "a" is integer value and "b" is String value so we can't concatenate.

> 1

> Monishka


***


### Swap two Nos.
* **a=input("enter the value of a = ")**
* **b=input("enter the value of b = ")**
* **temp=a**
* **a=b**
* **b=temp**
* **print("a = " + a)**
* **print("b = " + b)**

`output:`

> enter the value of a = 3

> enter the value of b = 1

> a = 1

> b = 3


***


### Variable naming rules:

* variable name should be meaning full.
* variable name consist of A-Z, a-z, 0-9, _.
* variable name must start with either letters or _.
* **camal case:** every word other than the first word will start from capital letter. **eg**- myName
* **pascal case:** every word start with capital letter. **eg**- MyName
* **snake case:** each word separated with the underscore(_). **eg**- my_name


***


## Data types in python
In python data types are consider as classes and variables are instance and objects of these classes.

**if you wanted to check the data type of the variable:** we will use **type()** function
* **var_1=3**
* **print(type(var_1))**

`<class,'int'>`

"---------------------------------------------------------------------------------------------------------------------------------------------"
* **var_2=123456789876543212345678987654321**
* **var_3=1.2345678**
* **var_4="Monishka sharma"**
* **print(var_2)**
* **print(var_3)**
* **print(var_4)**

**output:**

`123456789876543212345678987654321`

`1.2345678`

`Monishka sharma`

**if you wanted to print the any character of the string:**

**print(var_4[5])**

`s`

"-------------------------------------------------------------------------------------------------------------------------------------------------"

* **name_1="Monishka"**
* **name_2="sharma"**
* **a=1**
* **print(name_1 + " " + name_2)**
* **Print(name_1 +a)** -> this will give type error bcoz a is integer value.

**output:**

`Monishka sharma`

`type error`


**if you wanted to print word with quotes...** -> you have to be use back slash before that quote.

* **var="Monishka\'s \"Cloud Engineer\""**
* **print(var)**

**output:**

`Monishka's "Cloud Engineer"`

"--------------------------------------------------------------------------------------------------------------------------------"
` **Note:** \n is used to print data in new line`

* **var="Monishka\'s \n \"Cloud Engineer\""**
* **print(var)**
* **print(5*var)** -> print 5 times 

**output:**

`Monishka's`

  `"cloud Engineer"`

`Monishka's`

  `"cloud Engineer"`
`Monishka's`

  `"cloud Engineer"`
`Monishka's`

  `"cloud Engineer"`
`Monishka's`

  `"cloud Engineer"`
`Monishka's`

  `"cloud Engineer"`




***

## Type Casting and Type Conversion
If you want to change one datatype to another datatype.

**Integer**
* x = int(1)   ->  x will be 1
* y = int(2.8) -> y will be 2
* z = int("3") -> z will be 3

**Float**
* x = float(1)     -> x will be 1.0
* y = float(2.8)   -> y will be 2.8
* z = float("3")   -> z will be 3.0
* w = float("4.2") -> w will be 4.2

**String**
* x = str("s1") -> x will be 's1'
* y = str(2)    -> y will be '2'
* z = str(3.0)  -> z will be '3.0'

**len() ->** length function is used to calculate the length of the string.

* **print(len(12345))** 

`type error`




