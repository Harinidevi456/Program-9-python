n=int(input("Enter the limit "))
s=0
for i in range(1,n+1):
    print("Enter ",i,end='')
    a=int(input("th number : "))
    s=s+a
avg=s/n
print("The sum of entered numbers : ",s)
print("The average of entered numbers : ",avg)

Output:

Enter the limit  10
Enter  1th number : 1
Enter  2th number : 2
Enter  3th number : 3
Enter  4th number : 4
Enter  5th number : 5
Enter  6th number : 6
Enter  7th number : 54
Enter  8th number : 43
Enter  9th number : 2
Enter  10th number : 1
The sum of entered numbers :  121
The average of entered numbers :  12.1

