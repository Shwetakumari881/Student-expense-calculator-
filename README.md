# Student-expense-calculator-
Calculated total expenses and remaining pocket money 

print("STUDENT EXPENSE CALCULATOR")

money = float(input("Enter pocket money: "))
food = float(input("Enter food expense: "))
travel = float(input("Enter travel expense: "))
shopping = float(input("Enter shopping expense: "))

total = food + travel + shopping
balance = money - total

print("\n----- EXPENSE REPORT -----")
print("Total Expense:", total)
print("Remaining Money:", balance)
