heading = "Simple Mathematical Calculation "
print(heading)
number1 = int(input("Enter The First Number : "))
number2 = int(input("Enter The Second Number : "))

print("1 : Addition")
print("2 : Subtraction")
print("3 : Multiplication")
print("4 : Division")

calculation = int(input("Select the operation : "))

if calculation == 1:
 print(number1+number2)
elif calculation ==2:
    print(number1 - number2)
elif calculation == 3:
    print(number1 * number2)
elif calculation == 4:
    print(number1 / number2)
else:
    print("Invalid Input")
