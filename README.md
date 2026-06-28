num = int(input("Enter a number: "))

# count digits
n = str(num))

# add each digit raised to power n
sum = 0
temp = num
while temp > 0:
    digit = temp % 10
    sum = sum + digit ** n
    temp = temp // 10

# check
if num == sum:
    print(num, "is an Armstrong number")
else:
    print(num, "is not an Armstrong number")
