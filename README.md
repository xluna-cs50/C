# C Practical Exercises (2025-2026)

This README contains a cleaned, copy‑paste friendly set of small C programs grouped by practical number. Each exercise has a short description and a ready-to-run code block. I corrected a few small issues (unsafe gets(), inclusive range checks, integer power handling, minor formatting) so you can copy and paste straight into .c files and compile.

---

## Practical 1 — Beginner level

a) Print the message: "Welcome to C programming for the academic year 2025-2026"
```c
#include <stdio.h>

int main(void) {
    printf("Welcome to C programming for academic year 2025-2026\n");
    return 0;
}
```

b) Print numbers 1 to 5 on the same line separated by spaces, then print them on 5 different lines, and finally demonstrate consecutive prints.
```c
#include <stdio.h>

int main(void) {
    /* Same line separated by space */
    printf("1 2 3 4 5\n");

    /* Each number on a new line */
    printf("1\n2\n3\n4\n5\n");

    /* Using multiple printf calls (no newline between them) */
    printf("1");
    printf("2");
    printf("3");
    printf("4");
    printf("5\n"); /* Add newline for cleanliness */
    return 0;
}
```

c) Read two integers, add them, and display the result.
```c
#include <stdio.h>

int main(void) {
    int a, b, sum;
    printf("Enter two numbers: ");
    if (scanf("%d %d", &a, &b) == 2) {
        sum = a + b;
        printf("Sum of %d & %d is %d\n", a, b, sum);
    } else {
        printf("Invalid input.\n");
    }
    return 0;
}
```

---

## Practical 2 — ASCII value, square and cube

a) Read an integer 0–255 and print its associated character and ASCII value.
```c
#include <stdio.h>

int main(void) {
    int i;
    printf("Enter an integer from 0 to 255: ");
    if (scanf("%d", &i) == 1) {
        if (i >= 0 && i <= 255) {
            printf("The character for %d is: '%c'\n", i, (unsigned char)i);
            printf("ASCII value: %d\n", i);
        } else {
            printf("Error: Please enter numbers from 0 to 255.\n");
        }
    }
    return 0;
}
```

b) Read a character and print its ASCII value.
```c
#include <stdio.h>

int main(void) {
    char ch;
    printf("Enter a character: ");
    if (scanf(" %c", &ch) == 1) { /* leading space ignores preceding newline */
        printf("The ASCII value of '%c' is %d\n", ch, (unsigned char)ch);
    }
    return 0;
}
```

c) Read a number and print its square and cube.
```c
#include <stdio.h>

int main(void) {
    int num;
    printf("Enter a number: ");
    if (scanf("%d", &num) == 1) {
        printf("The square of %d is %d\n", num, num * num);
        printf("The cube of %d is %d\n", num, num * num * num);
    }
    return 0;
}
```

---

## Practical 3 — (4 questions)

a) Read two characters, add their ASCII values, and print the resulting character.
```c
#include <stdio.h>

int main(void) {
    char ch1, ch2;
    int sum;
    printf("Enter first character: ");
    if (scanf(" %c", &ch1) != 1) return 0;
    printf("Enter second character: ");
    if (scanf(" %c", &ch2) != 1) return 0;

    sum = (unsigned char)ch1 + (unsigned char)ch2;

    printf("ASCII value of '%c' = %d\n", ch1, (unsigned char)ch1);
    printf("ASCII value of '%c' = %d\n", ch2, (unsigned char)ch2);
    printf("Sum of ASCII values = %d\n", sum);
    printf("Character for sum = '%c'\n", (unsigned char)sum);
    return 0;
}
```

b) Illustrate bitwise operators.
```c
#include <stdio.h>

int main(void) {
    int a = 5; /* Binary: 0101 */
    int b = 3; /* Binary: 0011 */

    printf("a = %d (0101), b = %d (0011)\n\n", a, b);
    printf("a & b = %d  (0101 & 0011 = 0001)\n", a & b);
    printf("a | b = %d  (0101 | 0011 = 0111)\n", a | b);
    printf("a ^ b = %d  (0101 ^ 0011 = 0110)\n", a ^ b);
    printf("~a = %d\n", ~a);
    printf("a << 1 = %d\n", a << 1);
    printf("a >> 1 = %d\n", a >> 1);

    return 0;
}
```

c) Illustrate the conditional (ternary) operator.
```c
#include <stdio.h>

int main(void) {
    int a, b, greater;
    printf("Enter two numbers: ");
    if (scanf("%d %d", &a, &b) == 2) {
        greater = (a > b) ? a : b;
        printf("The greater number is: %d\n", greater);
    }
    return 0;
}
```

d) Demonstrate pre- and post-increment and assignment.
```c
#include <stdio.h>

int main(void) {
    int num, a, b;
    printf("Enter a number: ");
    if (scanf("%d", &num) == 1) {
        a = ++num;  /* pre-increment */
        printf("After pre-increment: a = %d, num = %d\n", a, num);
        b = num++;  /* post-increment */
        printf("After post-increment: b = %d, num = %d\n", b, num);
    }
    return 0;
}
```

---

## Practical 4 — (4 questions)

a) Check whether an input character is an alphabet.
```c
#include <stdio.h>

int main(void) {
    char ch;
    printf("Enter a character: ");
    if (scanf(" %c", &ch) == 1) {
        if ((ch >= 'A' && ch <= 'Z') || (ch >= 'a' && ch <= 'z')) {
            printf("'%c' is an alphabet.\n", ch);
        } else {
            printf("'%c' is not an alphabet.\n", ch);
        }
    }
    return 0;
}
```

b) Read three sides and check triangle validity and type.
```c
#include <stdio.h>

int main(void) {
    float a, b, c;
    printf("Enter three sides of a triangle: ");
    if (scanf("%f %f %f", &a, &b, &c) == 3) {
        if ((a + b > c) && (a + c > b) && (b + c > a)) {
            printf("Triangle can be formed.\n");
            if (a == b && b == c)
                printf("It is an Equilateral Triangle.\n");
            else if (a == b || b == c || a == c)
                printf("It is an Isosceles Triangle.\n");
            else
                printf("It is a Scalene Triangle.\n");
        } else {
            printf("Triangle cannot be formed with these sides.\n");
        }
    }
    return 0;
}
```

c) Check even or odd.
```c
#include <stdio.h>

int main(void) {
    int num;
    printf("Enter an integer: ");
    if (scanf("%d", &num) == 1) {
        if (num % 2 == 0)
            printf("%d is Even\n", num);
        else
            printf("%d is Odd\n", num);
    }
    return 0;
}
```

d) Read three numbers and display the greatest.
```c
#include <stdio.h>

int main(void) {
    int a, b, c;
    printf("Enter three numbers: ");
    if (scanf("%d %d %d", &a, &b, &c) == 3) {
        if (a >= b && a >= c)
            printf("%d is the greatest\n", a);
        else if (b >= a && b >= c)
            printf("%d is the greatest\n", b);
        else
            printf("%d is the greatest\n", c);
    }
    return 0;
}
```

---

## Practical 5 — (4 codes)

a) Read an integer 1–9 and display it in words (switch).
```c
#include <stdio.h>

int main(void) {
    int num;
    printf("Enter a number (1-9): ");
    if (scanf("%d", &num) == 1) {
        switch (num) {
            case 1: printf("One\n"); break;
            case 2: printf("Two\n"); break;
            case 3: printf("Three\n"); break;
            case 4: printf("Four\n"); break;
            case 5: printf("Five\n"); break;
            case 6: printf("Six\n"); break;
            case 7: printf("Seven\n"); break;
            case 8: printf("Eight\n"); break;
            case 9: printf("Nine\n"); break;
            default: printf("Invalid input! Please enter a number between 1 and 9.\n");
        }
    }
    return 0;
}
```

b) Read a 4-digit number and display its even digits, then print even numbers below that number.
```c
#include <stdio.h>

int main(void) {
    int num, temp, digit;
    printf("Enter a 4-digit number: ");
    if (scanf("%d", &num) == 1) {
        printf("Even digits in %d are: ", num);
        temp = num;
        while (temp > 0) {
            digit = temp % 10;
            if (digit % 2 == 0)
                printf("%d ", digit);
            temp /= 10;
        }
        printf("\nEven numbers below %d are:\n", num);
        for (int i = 0; i < num; i++) {
            if (i % 2 == 0)
                printf("%d ", i);
        }
        printf("\n");
    }
    return 0;
}
```

c) Print all divisors of an integer.
```c
#include <stdio.h>

int main(void) {
    int num;
    printf("Enter an integer: ");
    if (scanf("%d", &num) == 1 && num > 0) {
        printf("Divisors of %d are: ", num);
        for (int i = 1; i <= num; i++) {
            if (num % i == 0)
                printf("%d ", i);
        }
        printf("\n");
    }
    return 0;
}
```

d) Print sum of all odd integers up to 2000.
```c
#include <stdio.h>

int main(void) {
    long sum = 0;
    for (int i = 1; i <= 2000; i += 2)
        sum += i;
    printf("Sum of all odd integers up to 2000 = %ld\n", sum);
    return 0;
}
```

---

## Practical 6 — (4 questions)

a) Check whether an integer is odd.
```c
#include <stdio.h>

int main(void) {
    int num;
    printf("Enter an integer: ");
    if (scanf("%d", &num) == 1) {
        if (num % 2 != 0)
            printf("%d is Odd\n", num);
        else
            printf("%d is Even\n", num);
    }
    return 0;
}
```

b) Check whether an integer is prime.
```c
#include <stdio.h>

int main(void) {
    int num;
    printf("Enter an integer: ");
    if (scanf("%d", &num) == 1) {
        if (num <= 1) {
            printf("%d is not a prime number\n", num);
        } else {
            int count = 0;
            for (int i = 1; i <= num; i++) {
                if (num % i == 0) count++;
            }
            if (count == 2)
                printf("%d is a Prime number\n", num);
            else
                printf("%d is not a Prime number\n", num);
        }
    }
    return 0;
}
```

c) Calculate integer power (base^exp). Using an integer power function for exact integer results.
```c
#include <stdio.h>

int int_pow(int base, int exp) {
    int result = 1;
    for (int i = 0; i < exp; i++)
        result *= base;
    return result;
}

int main(void) {
    int base, exp;
    printf("Enter base number: ");
    if (scanf("%d", &base) != 1) return 0;
    printf("Enter exponent: ");
    if (scanf("%d", &exp) != 1) return 0;

    int result = int_pow(base, exp);
    printf("%d raised to the power %d is %d\n", base, exp, result);
    return 0;
}
```

d) Create an integer array (max length 30) and find min and max.
```c
#include <stdio.h>

int main(void) {
    int arr[30], n;
    printf("Enter number of elements (max 30): ");
    if (scanf("%d", &n) != 1 || n < 1 || n > 30) return 0;

    printf("Enter %d elements:\n", n);
    for (int i = 0; i < n; i++)
        scanf("%d", &arr[i]);

    int min = arr[0], max = arr[0];
    for (int i = 1; i < n; i++) {
        if (arr[i] < min) min = arr[i];
        if (arr[i] > max) max = arr[i];
    }
    printf("Minimum value = %d\n", min);
    printf("Maximum value = %d\n", max);
    return 0;
}
```

---

## Practical 7 — (3 questions)

a) Read an integer array up to length 25 and sort in descending order.
```c
#include <stdio.h>

int main(void) {
    int arr[25], n, temp;
    printf("Enter number of elements (max 25): ");
    if (scanf("%d", &n) != 1 || n < 1 || n > 25) return 0;

    printf("Enter %d elements:\n", n);
    for (int i = 0; i < n; i++) scanf("%d", &arr[i]);

    for (int i = 0; i < n - 1; i++)
        for (int j = i + 1; j < n; j++)
            if (arr[i] < arr[j]) {
                temp = arr[i];
                arr[i] = arr[j];
                arr[j] = temp;
            }

    printf("Array elements in descending order:\n");
    for (int i = 0; i < n; i++) printf("%d ", arr[i]);
    printf("\n");
    return 0;
}
```

b) Read a character array (length 30) and print only alphabet characters. (Using fgets safely)
```c
#include <stdio.h>
#include <string.h>

int main(void) {
    char str[31];
    printf("Enter a string: ");
    if (fgets(str, sizeof(str), stdin) == NULL) return 0;
    /* Remove trailing newline if present */
    str[strcspn(str, "\n")] = '\0';

    printf("Alphabets in the string: ");
    for (size_t i = 0; str[i] != '\0'; i++) {
        if ((str[i] >= 'A' && str[i] <= 'Z') || (str[i] >= 'a' && str[i] <= 'z'))
            printf("%c", str[i]);
    }
    printf("\n");
    return 0;
}
```

c) Read two strings and demonstrate string functions (fgets used for safety).
```c
#include <stdio.h>
#include <string.h>

int main(void) {
    char str1[100], str2[100];
    printf("Enter first string: ");
    if (fgets(str1, sizeof(str1), stdin) == NULL) return 0;
    printf("Enter second string: ");
    if (fgets(str2, sizeof(str2), stdin) == NULL) return 0;

    /* Remove trailing newlines */
    str1[strcspn(str1, "\n")] = '\0';
    str2[strcspn(str2, "\n")] = '\0';

    printf("\nLength of first string = %zu\n", strlen(str1));
    printf("Concatenated string = %s\n", strcat(str1, str2)); /* Be cautious of buffer size */
    printf("Strings comparison result = %d\n", strcmp(str1, str2));
    return 0;
}
```

---

## Practical 8 — (3 questions)

a) Add two matrices up to 10x10 and display the result.
```c
#include <stdio.h>

int main(void) {
    int a[10][10], b[10][10], s[10][10];
    int r, c;

    printf("Enter rows and columns (max 10): ");
    if (scanf("%d %d", &r, &c) != 2 || r < 1 || r > 10 || c < 1 || c > 10) return 0;

    printf("Enter elements of first matrix:\n");
    for (int i = 0; i < r; i++)
        for (int j = 0; j < c; j++)
            scanf("%d", &a[i][j]);

    printf("Enter elements of second matrix:\n");
    for (int i = 0; i < r; i++)
        for (int j = 0; j < c; j++)
            scanf("%d", &b[i][j]);

    printf("Sum of matrices:\n");
    for (int i = 0; i < r; i++) {
        for (int j = 0; j < c; j++) {
            s[i][j] = a[i][j] + b[i][j];
            printf("%d ", s[i][j]);
        }
        printf("\n");
    }
    return 0;
}
```

b) Define swap using call by reference (pointers).
```c
#include <stdio.h>

void swap(int *x, int *y) {
    int temp = *x;
    *x = *y;
    *y = temp;
}

int main(void) {
    int a, b;
    printf("Enter two numbers: ");
    if (scanf("%d %d", &a, &b) == 2) {
        printf("Before swap: a = %d, b = %d\n", a, b);
        swap(&a, &b);
        printf("After swap: a = %d, b = %d\n", a, b);
    }
    return 0;
}
```

c) Calculate factorial using recursion.
```c
#include <stdio.h>

long long fact(int n) {
    if (n <= 1) return 1;
    return n * fact(n - 1);
}

int main(void) {
    int num;
    printf("Enter a number: ");
    if (scanf("%d", &num) == 1 && num >= 0)
        printf("Factorial of %d = %lld\n", num, fact(num));
    return 0;
}
```

---

If you want, I can:
- Split each exercise into separate .c files ready to commit.
- Add compile/run instructions for each file (gcc command).
- Convert the README into a shorter index with links to individual files.

Tell me which of the above you'd like next and I will create the files.
