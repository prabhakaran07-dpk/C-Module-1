# C module -1
# PROGRAM-1


# Exp no -1(a) Datatypes and Operators
### Name : DEEPAK PRABHAKARAANN VB
### Reference number : 25011420
### Date :  20.12.25
# Aim
Write a program to initialize the value as -20 & display the same value.
# Algorithm
- Start the program.
- Declare a variable (e.g., num).
- Initialize the variable num with the value -20.
- Prepare the output statement to display the value of num.
- Print/Display the value stored in num.
- Stop the program.
## Program
```
#include<stdio.h>
int main()
{
    int num;
    num=-20;
    printf("%d",num);
    return 0;
}
```
## Output

<img width="1222" height="256" alt="image" src="https://github.com/user-attachments/assets/71f2ed34-4fcc-44cb-8f45-da0be19f9aa4" />

# Result
Thus, the program successfully demonstrates initialization and display of the value -20.


# Exp no -1(b) Conditional Statements
### Name : DEEPAK PRABHAKARAANN VB
### Reference number: 25011420
### Date : 20.12.25
# Aim
Write a C Program to take two numbers as input from the user and then calculating the following with nested if statement.
1. check whether the number are equal or not.
2.  find the smallest of two numbers.
# Algorithm
- Start the program.
- Input two numbers from the user (say num1 and num2).
- Check if num1 is equal to num2.
- If equal, display: “Both numbers are equal.”
- Else, go to step 4.
- Within the else block, use a nested if to compare:
- If num1 < num2, display: “num1 is the smallest.”
- Else, display: “num2 is the smallest.”
- End the program.
## Program
```
#include<stdio.h>
int main()
{
    int num1,num2;
    scanf("%d %d",&num1,&num2);
    if(num1!=num2)
    {
        printf("A is not equal to B\n");
        if(num1>num2)
        {
            printf("B is smaller than A\n");
        }
        else
        {
            printf("A is smaller than B");
        }
        
    }
    else
    {
        printf("A is equal to B");
    }
}
```
## Output
<img width="1206" height="547" alt="image" src="https://github.com/user-attachments/assets/d2458426-34f3-4a00-835b-2bf8fdc39840" />

# Result
Thus, this program demonstrates equality check and smallest number identification with nested if statements.


# Exp no -1(c) Operators and expressions
### Name : DEEPAK PRABHAKARAANN VB
## #reference number : 25011420
### Date : 20.12.25
# Aim
Write a C program to perform all arithmetic operations with two given inputs by user.
# Algorithm
- Start the program.
- Input two numbers from the user (say num1 and num2).
- Calculate the sum: sum = num1 + num2.
- Calculate the difference: difference = num1 - num2.
- Calculate the product: product = num1 * num2.
- Calculate the quotient: quotient = num1 / num2 (if num2 != 0).
- Calculate the remainder: remainder = num1 % num2 (if num2 != 0).
- Display all the results (sum, difference, product, quotient, remainder).
- Stop the program.
## Program
```
#include <stdio.h>
int main()
{
    int num1,num2;
    scanf("%d %d",&num1,&num2);
    printf("SUM=%d\n",num1+num2);
    printf("DIFFERENCE=%d\n",num1-num2);
    printf("PRODUCT=%d\n",num1*num2);
    printf("QUOTIENT=%d.00\n",num1/num2);
    printf("MODULUS=%d\n",num1%num2);
}
```
## Output
<img width="1187" height="363" alt="image" src="https://github.com/user-attachments/assets/9b728d59-4caa-495c-9fc5-881ffde7e3a1" />

# Result
Thus, the program successfully demonstrates all arithmetic operations on two user‑given inputs.


# Exp no -1(d)  Conditional statements L2
### Name : DEEPAK PRABHAKARAANN VB
### Reference number : 25011420
### Date : 20.12.25
# Aim
Write a C program to check whether number is  odd number and divisible by 5 or not using nested if.
# Algorithm
- Start the program.
- Input a number from the user (say num).
- Check if the number is odd:
- Condition: num % 2 != 0.
- If true, go to step 4.
- Else, display: “The number is not odd.”
- Within the odd check, use a nested if to test divisibility by 5:
- Condition: num % 5 == 0.
- If true, display: “The number is odd and divisible by 5.”
- Else, display: “The number is odd but not divisible by 5.”
- Stop the program.
## Program
```
#include<stdio.h>
int main()
{
    int n;
    scanf("%d",&n);
    if(n%2!=0)
    {
        printf("The number is odd\n");
    
       if(n%5==0)
       {
           printf("The number is divisible by 5");
       }
    
          else
          {
              printf("The number Not divisible by 5");
          }
    }
        
          
          
    else
    {
        printf("The number is NOT an odd number");
    }
}
```
## Output

<img width="1180" height="392" alt="image" src="https://github.com/user-attachments/assets/5e9bb3ff-7d8f-4155-822e-e53bfab1132f" />

# Result
Thus, this program demonstrates odd number checking and divisibility by 5 with nested if statements.


# Exp no -1(e) Datatypes and Operators
### Name : DEEPAK PRABHAKARAANN VB
### Reference number : 25011420
### Date : 20.12.25
# Aim
Write a C program to read 3 characters one by one and print the characters in a reverse order.
# Agorithm
- Start the program.
- Input the first character from the user and store it in ch1.
- Input the second character from the user and store it in ch2.
- Input the third character from the user and store it in ch3.
- Display the characters in reverse order: first ch3, then ch2, then ch1.
- Stop the program.
## Program
```
#include <stdio.h>
int main()
{
    char char1,char2,char3;
    scanf("%c %c %c",&char1,&char2,&char3);
    printf("The reverse of %c%c%c is %c%c%c",char1,char2,char3,char3,char2,char1);
}
```
## Output

<img width="1207" height="345" alt="image" src="https://github.com/user-attachments/assets/25373738-5214-4fb7-9bad-3cbaac65596d" />

# Result
Thus, this program demonstrates reversing the sequence of three user‑entered characters.











