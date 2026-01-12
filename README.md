num = int(input("Enter an integer:"))
isprime = 1
for i in range(2,num//2):
  if (num%i==0):
    isprime = 0
    break
if(isprime==1):
  print(num,"is a prime number")
else:
  print(num,"is not a prime number")
OUTPUT:
Enter an integer: 7
7 is a prime number
Enter an integer: 12
12 is not a prime number
