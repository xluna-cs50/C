# C

PRACTICAL 1 (Begginer level code) ────୨ৎ────
a.)WAP to print the message as “welcome to C programming for  the academic year 2025-2026”
Code:
#include<stdio.h>
int main(){
	printf("Welcome to C programming for academic year 2025-2026\n");
	return 0;
}

b.)WAP to print numbers from 1 to 5 in same line separated by space, also print the numbers in 5 different lines. 
Code:
#include<stdio.h>
int main(){
	printf("1 2 3 4 5 \n");
	printf("1\n2\n3\n4\n5 \n");
	printf("1");
	printf("2");
	printf("3");
	printf("4");
	printf("5");
	return 0;}
c.WAP to read any 2  numbers and add them together and display the results.
Code:
#include <stdio.h>
int main()
{
	int a,b,c;
	printf("Enter two numbers:");
	scanf("%d%d", &a, &b);
	c=a+b;
	printf("sum of %d & %d is %d",a,b,c);
	return 0;
}

PRACTICAL 2 (ASCII value, square and cube) ────୨ৎ────
a.WAP to read any integer from 0 to 255 and than print its associated character .
Code:
#include<stdio.h>
int main(){
	int i;
	printf("Enter an integer from (0 to 255):");
	scanf("%d",&i);
	if(i>=0 && i<255)
	{
		printf("the character for %d is: %c \n", i, i);
		printf("ASCII value:%d \n",i);
	}else{
		printf("Error: Please enter numbers from 0 to 255 \n");
	}
	return 0;
} 
Details: code uses if, else statement and works with multiple brackets in one code mostly 3-4.

b.WAP to read any character from keyboard than print its associated ASCII value. (easy)
Code:
#include<stdio.h>
int main(){
char ch;
printf("Enter a character:");
scanf("%c", &ch);
printf("The ASCII value of '%c' is %d \n",ch,ch);
return 0;
}
 
c.wap to read any number and than print its square and cube.
Code:
#include <stdio.h>

int main() {
    int num;

    printf("Enter a number: ");
    scanf("%d", &num);

    printf("The square of %d is %d\n", num, num * num);
    printf("The cube of %d is %d\n", num, num * num * num);

    return 0;
}

PRACTICAL 3 (simple has 4 questions) ────୨ৎ────
a.wap to read only two integers characters add their ASCII values and point the character associated wwith added ASCII value.
#include <stdio.h>

int main() {
    char ch1, ch2;
    int sum;

    printf("Enter first character: ");
    scanf(" %c", &ch1);   // space before %c helps ignore leftover newline

    printf("Enter second character: ");
    scanf(" %c", &ch2);

    sum = ch1 + ch2;   // add ASCII values

    printf("ASCII value of '%c' = %d\n", ch1, ch1);
    printf("ASCII value of '%c' = %d\n", ch2, ch2);
    printf("Sum of ASCII values = %d\n", sum);
    printf("Character for sum = '%c'\n", sum);

    return 0;
}


b. wap to illustrate bitwise operators 
code:
#include <stdio.h>

int main() {
    int a = 5;   // Binary: 101
    int b = 3;   // Binary: 011
    
    printf("a = %d (101), b = %d (011)\n\n", a, b);
    
    printf("a & b = %d  (101 & 011 = 001)\n", a & b);
    printf("a | b = %d  (101 | 011 = 111)\n", a | b);
    printf("a ^ b = %d  (101 ^ 011 = 110)\n", a ^ b);
    printf("~a = %d     (~101 = ...11111010)\n", ~a);
    printf("a << 1 = %d (101 << 1 = 1010)\n", a << 1);
    printf("a >> 1 = %d (101 >> 1 = 10)\n", a >> 1);
    
    return 0;
}

c.wap to illustrate conditional operators
code:
#include <stdio.h>

int main() {
    int a, b, greater;

    printf("Enter two numbers: ");
    scanf("%d %d", &a, &b);

    greater = (a > b) ? a : b;  // conditional operator

    printf("The greater number is: %d\n", greater);

    return 0;
}


d.wap top read ab integer use pre and post  increment operator and assigned those values to another variable than print its values.
#include <stdio.h>

int main() {
    int num, a, b;

    printf("Enter a number: ");
    scanf("%d", &num);

    a = ++num;  // pre-increment: increase first, then assign
    printf("After pre-increment: a = %d, num = %d\n", a, num);

    b = num++;  // post-increment: assign first, then increase
    printf("After post-increment: b = %d, num = %d\n", b, num);

    return 0;
}

PRACTICAL 4 (consists of four questions) ────୨ৎ────
a.wap to read a character and then check whether it is an alphabet or any other character.
Code:
#include <stdio.h>

int main() {
    char ch;

    printf("Enter a character: ");
    scanf("%c", &ch);

    if ((ch >= 'A' && ch <= 'Z') || (ch >= 'a' && ch <= 'z')) {
        printf("'%c' is an alphabet.\n", ch);
    } else {
        printf("'%c' is not an alphabet.\n", ch);
    }

    return 0;
}

b. wap to read any sides of a triangle than verify whether triangle can be formed, if it can be formed then check whether  it is equilateral triangle or it is an isosceles triangle.
Code:
#include <stdio.h>

int main() {
    float a, b, c;

    // Read the sides of the triangle
    printf("Enter three sides of a triangle: ");
    scanf("%f %f %f", &a, &b, &c);

    // Check if triangle is valid using triangle inequality theorem
    if ((a + b > c) && (a + c > b) && (b + c > a)) {
        printf("Triangle can be formed.\n");

        // Check the type of triangle
        if (a == b && b == c)
            printf("It is an Equilateral Triangle.\n");
        else if (a == b || b == c || a == c)
            printf("It is an Isosceles Triangle.\n");
        else
            printf("It is a Scalene Triangle.\n");
    } else {
        printf("Triangle cannot be formed with these sides.\n");
    }

    return 0;
}


c.WAP to read an integer and then verify whether it is even or odd and print a proper message weather it is even or odd.
Code:
#include <stdio.h>

int main() {
    int num;
    printf("Enter an integer: ");
    scanf("%d", &num);

    if (num % 2 == 0)
        printf("%d is Even", num);
    else
        printf("%d is Odd", num);

    return 0;
}

d.WAP to read any three numbers and display the greater one.
Code:
#include <stdio.h>

int main() {
    int a, b, c;
    printf("Enter three numbers: ");
    scanf("%d %d %d", &a, &b, &c);

    if (a >= b && a >= c)
        printf("%d is the greatest", a);
    else if (b >= a && b >= c)
        printf("%d is the greatest", b);
    else
        printf("%d is the greatest", c);

    return 0;
}
PRACTICAL NO.5 (4 codes)
a.WAP to read any int from 1 to 9 and display it in words using the switch case in the code.
Code:
#include <stdio.h>

int main() {
    int num;
    printf("Enter a number (1-9): ");
    scanf("%d", &num);

    switch(num) {
        case 1: printf("One"); break;
        case 2: printf("Two"); break;
        case 3: printf("Three"); break;
        case 4: printf("Four"); break;
        case 5: printf("Five"); break;
        case 6: printf("Six"); break;
        case 7: printf("Seven"); break;
        case 8: printf("Eight"); break;
        case 9: printf("Nine"); break;
        default: printf("Invalid input! Please enter a number between 1 and 9.");
    }

    return 0;
}


b.WAP to read any 4-digit numbers and then display all even numbers and than display all even numbers below that 4-digit numbers.
Code:
#include <stdio.h>

int main() {
    int num, temp, digit;
    printf("Enter a 4-digit number: ");
    scanf("%d", &num);

    printf("Even digits in %d are: ", num);
    temp = num;
    while (temp > 0) {
        digit = temp % 10;
        if (digit % 2 == 0)
            printf("%d ", digit);
        temp /= 10;
    }

    printf("\nEven numbers below %d are:\n", num);
    for (int i = num - 1; i >= 0; i--)
        if (i % 2 == 0)
            printf("%d ", i);

    return 0;
}

c.WAP to read any int and then print all the divisors of that int.
code:
#include <stdio.h>

int main() {
    int num;
    printf("Enter an integer: ");
    scanf("%d", &num);

    printf("Divisors of %d are: ", num);
    for (int i = 1; i <= num; i++) {
        if (num % i == 0)
            printf("%d ", i);
    }

    return 0;
}

d.WAP to print the sum of all odd integers upto 2000.

#include <stdio.h>

int main() {
    int sum = 0;

    for (int i = 1; i <= 2000; i += 2)
        sum += i;

    printf("Sum of all odd integers up to 2000 = %d", sum);

    return 0;
}

Practical no.6 ────୨ৎ────
(consist’s of 4 questions)
a.WAP to read any integr from user and check wheather it is odd. Make sure it displays a proper message for it.
Code:
#include <stdio.h>

int main() {
    int num;
    printf("Enter an integer: ");
    scanf("%d", &num);

    if (num % 2 != 0)
        printf("%d is Odd", num);
    else
        printf("%d is Even", num);

    return 0;
}

b.WAP to read an integer and check wheather it is a prime number or not. Let it display the proper message for it. 
Code:
#include <stdio.h>

int main() {
    int num, i, count = 0;
    printf("Enter an integer: ");
    scanf("%d", &num);

    if (num <= 1)
        printf("%d is not a prime number", num);
    else {
        for (i = 1; i <= num; i++) {
            if (num % i == 0)
                count++;
        }

        if (count == 2)
            printf("%d is a Prime number", num);
        else
            printf("%d is not a Prime number", num);
    }

    return 0;
}


c.WAP to calculate any integer raised to the power of int.
code:

#include <stdio.h>
#include <math.h>

int main() {
    int base, exp, result;
    printf("Enter base number: ");
    scanf("%d", &base);
    printf("Enter exponent: ");
    scanf("%d", &exp);

    result = pow(base, exp);

    printf("%d raised to the power %d is %d", base, exp, result);

    return 0;
}

d.WAP to create an integer array of max length of 30 and find out the min, max for that array.
Code:
#include <stdio.h>

int main() {
    int arr[30], n, i, min, max;

    printf("Enter number of elements (max 30): ");
    scanf("%d", &n);

    printf("Enter %d elements:\n", n);
    for (i = 0; i < n; i++)
        scanf("%d", &arr[i]);

    min = max = arr[0];

    for (i = 1; i < n; i++) {
        if (arr[i] < min)
            min = arr[i];
        if (arr[i] > max)
            max = arr[i];
    }

    printf("Minimum value = %d\n", min);
    printf("Maximum value = %d\n", max);

    return 0;
}

Practical no.7 ────୨ৎ────
(consist’s of three questions) 
a.WAP to read an integer array of upto length 25 then sort all the elements in the descending order.

#include <stdio.h>

int main() {
    int arr[25], n, i, j, temp;

    printf("Enter number of elements (max 25): ");
    scanf("%d", &n);

    printf("Enter %d elements:\n", n);
    for (i = 0; i < n; i++)
        scanf("%d", &arr[i]);

    // Sorting in descending order
    for (i = 0; i < n - 1; i++)
        for (j = i + 1; j < n; j++)
            if (arr[i] < arr[j]) {
                temp = arr[i];
                arr[i] = arr[j];
                arr[j] = temp;
            }

    printf("Array elements in descending order:\n");
    for (i = 0; i < n; i++)
        printf("%d ", arr[i]);

    return 0;
}

b.WAP to read a character array length 30 so then print all character from array if it is an alphabet. 
Code:
#include <stdio.h>

int main() {
    char str[30];
    int i;

    printf("Enter a string: ");
    gets(str);  // use gets for quick input (for practical exam)

    printf("Alphabets in the string: ");
    for (i = 0; str[i] != '\0'; i++)
        if ((str[i] >= 'A' && str[i] <= 'Z') || (str[i] >= 'a' && str[i] <= 'z'))
            printf("%c", str[i]);

    return 0;
}

c.WAP to read any two strings and use string function to demonstrate.
#include <stdio.h>
#include <string.h>

int main() {
    char str1[50], str2[50];

    printf("Enter first string: ");
    gets(str1);
    printf("Enter second string: ");
    gets(str2);

    printf("\nLength of first string = %d", strlen(str1));
    printf("\nConcatenated string = %s", strcat(str1, str2));
    printf("\nStrings comparison result = %d", strcmp(str1, str2));

    return 0;
}

PRACTICAL NO.8 ────୨ৎ────
(consist’s of three questions)
a.WAP to read any two matrices at length upto 10x10 , add both matrices into 3rd matrix and display the output  properly.

#include <stdio.h>

int main() {
    int a[10][10], b[10][10], s[10][10], r, c, i, j;

    printf("Enter rows and columns (max 10): ");
    scanf("%d%d", &r, &c);

    printf("Enter elements of first matrix:\n");
    for (i = 0; i < r; i++)
        for (j = 0; j < c; j++)
            scanf("%d", &a[i][j]);

    printf("Enter elements of second matrix:\n");
    for (i = 0; i < r; i++)
        for (j = 0; j < c; j++)
            scanf("%d", &b[i][j]);

    printf("Sum of matrices:\n");
    for (i = 0; i < r; i++) {
        for (j = 0; j < c; j++)
            printf("%d ", s[i][j] = a[i][j] + b[i][j]);
        printf("\n");
    }

    return 0;
}
b.WAP  to define a function swap which uses call by reference values of two variables sent as parameter as main function. 
Code:
#include <stdio.h>

void swap(int *x, int *y) {
    int temp = *x;
    *x = *y;
    *y = temp;
}

int main() {
    int a, b;
    printf("Enter two numbers: ");
    scanf("%d%d", &a, &b);

    printf("Before swap: a = %d, b = %d\n", a, b);
    swap(&a, &b);
    printf("After swap: a = %d, b = %d", a, b);

    return 0;
}

c.WAP to calculate factorial of the given numbers to illustrate recursive function.
#include <stdio.h>

int fact(int n) {
    if (n == 0 || n == 1) return 1;
    return n * fact(n - 1);
}

int main() {
    int num;
    printf("Enter a number: ");
    scanf("%d", &num);
    printf("Factorial of %d = %d", num, fact(num));
    return 0;
}

────୨ৎ──── ────୨ৎ──── ────୨ৎ────
