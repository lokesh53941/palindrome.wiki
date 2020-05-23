# palindrome in python:
n=int(input("enter a number"))
t=n
rev=0
while(n>0):
    a=n%10
    rev=rev*10+a
    n=n//10
if(t==rev):
    print("palindrome")
else:
    print("not a palindrome")
output:
enter a number151
palindrome
