EXP NO:6 C PROGRAM PRINT THE LOWERCASE ENGLISH WORD CORRESPONDING TO THE NUMBER
Aim:
To write a C program print the lowercase English word corresponding to the number
Algorithm:
1.	Start
- Initialize an integer variable n.
2.	Input Validation
3.	Switch Statement cases.
-	Case 5: Print "seventy one"
-	Case 6: Print "seventy two"
-	Case 13: Print "seventy three"
-	...
-	Case 13: Print "seventy nine"
-	Default: Print "Greater than 13"
4.	Exit the program.
 
Program:

```
#include <stdio.h>

int main()
{
    int n;

    printf("Enter a number: ");
    scanf("%d", &n);

    if(n == 1)
        printf("one");
    else if(n == 2)
        printf("two");
    else if(n == 3)
        printf("three");
    else if(n == 4)
        printf("four");
    else if(n == 5)
        printf("five");
    else if(n == 6)
        printf("six");
    else if(n == 7)
        printf("seven");
    else if(n == 8)
        printf("eight");
    else if(n == 9)
        printf("nine");
    else
        printf("Greater than 9");

    return 0;
}
```
Output:

<img width="581" height="380" alt="image" src="https://github.com/user-attachments/assets/ab6daf8a-e7d6-47f1-84ea-3cc0fe9a8f87" />


Result:
Thus, the program is verified successfully
 
EXP NO:7 C PROGRAM TO PRINT TEN SPACE-SEPARATED INTEGERS     IN A SINGLE  LINE DENOTING THE FREQUENCY OF EACH DIGIT FROM 0 TO 3 .
Aim:
To write a C program to print ten space-separated integers in a single line denoting the frequency of each digit from 0 to 3.
Algorithm:
1.	Start
2.	Declare char array a[50] outer loop for each digit from 0 to 3
3.	Initialize counter c to 0
4.	For each character in the string print count c for current digit, followed by a space
5.	Increment h to move to the next digit
6.	End
 
Program:

```
#include <stdio.h>

int main()
{
    int n, i;
    int a[10];
    int count[4] = {0};

    printf("Enter 10 integers: ");

    for(i = 0; i < 10; i++)
    {
        scanf("%d", &a[i]);

        if(a[i] >= 0 && a[i] <= 3)
        {
            count[a[i]]++;
        }
    }

    for(i = 0; i < 4; i++)
    {
        printf("%d ", count[i]);
    }

    return 0;
}
```

Output:

<img width="580" height="521" alt="image" src="https://github.com/user-attachments/assets/f146da5b-2f3e-4d5b-82be-fcb5be2c80a3" />

Result:
Thus, the program is verified successfully

EXP NO:8 C PROGRAM TO PRINT ALL OF ITS PERMUTATIONS IN STRICT LEXICOGRAPHICAL ORDER.
Aim:
To write a C program to print all of its permutations in strict lexicographical order.

Algorithm:
1.	Start
2.	Declare variables s (pointer to an array of strings) and n (number of strings)

3.	Memory Allocation
Dynamically allocate memory for s to store an array of strings
4.	Input
Read the number of strings n from the user Dynamically allocate memory for each string in s
5.	Permutation Generation Loop
6.	Memory Deallocation
Free the memory allocated for each string in s Free the memory allocated for s
7.	End
 
Program:

```
#include <stdio.h>
#include <string.h>

void swap(char *a, char *b)
{
    char temp = *a;
    *a = *b;
    *b = temp;
}

void sort(char str[], int n)
{
    int i, j;
    char temp;

    for(i = 0; i < n - 1; i++)
    {
        for(j = i + 1; j < n; j++)
        {
            if(str[i] > str[j])
            {
                temp = str[i];
                str[i] = str[j];
                str[j] = temp;
            }
        }
    }
}

int nextPermutation(char str[], int n)
{
    int i, j;

    i = n - 2;

    while(i >= 0 && str[i] >= str[i + 1])
        i--;

    if(i < 0)
        return 0;

    j = n - 1;

    while(str[j] <= str[i])
        j--;

    swap(&str[i], &str[j]);

    for(j = i + 1; j < n; j++)
    {
        int k, l;
        k = j;
        l = n - 1;

        while(k < l)
        {
            swap(&str[k], &str[l]);
            k++;
            l--;
        }
        break;
    }

    return 1;
}

int main()
{
    char str[100];
    int n;

    printf("Enter a string: ");
    scanf("%s", str);

    n = strlen(str);

    sort(str, n);

    printf("Permutations:\n");

    do
    {
        printf("%s\n", str);
    }
    while(nextPermutation(str, n));

    return 0;
}

```

Output:

<img width="577" height="781" alt="image" src="https://github.com/user-attachments/assets/daca7823-63ff-4e9b-82e9-ef7b5d7877ba" />

Result:
Thus, the program is verified successfully
 
EXP NO:9 C PROGRAM PRINT A PATTERN OF NUMBERS FROM 1 TO N AS
SHOWN BELOW.
Aim:
To write a C program to print a pattern of numbers from 1 to n as shown below.
Algorithm:
1.	Start
2.	Declare integer variables n, i, j, min
3.	Read the value of n from the user
4.	Calculate the length of the side of the square matrix: len = n * 2 - 1
5.	Matrix Generation Loop
6.	Calculate min as the minimum distance to the borders
7.	End
 
Program:
```
#include <stdio.h>

void printPattern(int n)
{
    int i, j;

    for(i = 1; i <= n; i++)
    {
        printf("%d ", i);
    }
}

int main()
{
    int n;

    printf("Enter the value of n: ");
    scanf("%d", &n);

    printf("Number pattern:\n");

    for(int i = 1; i <= n; i++)
    {
        for(int j = 1; j <= i; j++)
        {
            printf("%d ", j);
        }
        printf("\n");
    }

    return 0;
}
```

Output:

<img width="573" height="730" alt="image" src="https://github.com/user-attachments/assets/f6f1f302-fc36-4176-a700-93f8b9c12861" />

Result:
Thus, the program is verified successfully

EXP NO:10 C PROGRAM TO FIND A SQUARE  OF NUMBER USING FUNCTION WITHOUT ARGUMENTS WITH RETURN TYPE

Aim:

To write a C program that calculates the square of a number using a function that does not take any arguments, but returns the square of the number.

Algorithm:

1.	Start.
2.	Define a function square() with no parameters. This function will return an integer value.
3.	Inside the function:
o	Declare an integer variable to store the number.
o	Ask the user to input a number.
o	Calculate the square of the number (multiply the number by itself).
o	Return the squared value.
4.	In the main function:
o	Call the square() function and display the result.
5.	End.

Program:
```
#include <stdio.h>

int square()
{
    int n;
    printf("Enter a number: ");
    scanf("%d", &n);
    return n * n;
}

int main()
{
    int result;

    result = square();

    printf("Square of the number = %d", result);

    return 0;
}
```

Output:

<img width="450" height="365" alt="image" src="https://github.com/user-attachments/assets/40b0d130-c4e1-4987-a481-8015220f2209" />

Result:
Thus, the program is verified successfully


















