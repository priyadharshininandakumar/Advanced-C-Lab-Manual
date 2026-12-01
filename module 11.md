

EXP NO:21 C PROGRAM TO CREATE A FUNCTION TO FIND THE GREATEST NUMBER
Aim:
To write a C program to create a function to find the greatest number

Algorithm:
1.	Include the necessary header #include <stdio.h>.
2.	Use a series of if and else if statements to compare the values and return the maximum among them.
3.	Declare variables n1, n2, n3, n4, and greater to store user input and the result.
4.	Use scanf to take four integers as input.
5.	Call the max_of_four function with the input integers and store the result in the greater variable
 
Program:
```
#include <stdio.h>

int greatest(int a, int b, int c)
{
    if(a > b && a > c)
        return a;
    else if(b > c)
        return b;
    else
        return c;
}

int main()
{
    int a, b, c, result;

    printf("Enter three numbers: ");
    scanf("%d %d %d", &a, &b, &c);

    result = greatest(a, b, c);

    printf("Greatest number = %d", result);

    return 0;
}
```
Output:
<img width="772" height="437" alt="image" src="https://github.com/user-attachments/assets/e80352c9-9c54-46ed-b2ab-be639161c6ac" />

Result:
Thus, the program  that create a function to find the greatest number is verified successfully.

 
EXP NO:22 C PROGRAM TO PRINT THE MAXIMUM VALUES FOR THE AND, OR AND  XOR COMPARISONS
Aim:
To write a C program to print the maximum values for the AND, OR and XOR comparisons

Algorithm:
1.	Define a function calculate_the_max that takes two integers n and k as parameters.
2.	Declare variables a, o, and x to store the maximum values for AND, OR, and XOR operations, respectively.
3.	Use nested loops to iterate through pairs of integers (i, j) from 1 to n.
4.	Within the loops, check conditions for AND, OR, and XOR operations and update the corresponding maximum values (a, o, x).
5.	Declare variables n and k to store user input.
6.	Use scanf to take two integers as input.
7.	Call the calculate_the_max function with input values.
 
Program:
```
#include <stdio.h>

int main()
{
    int n, k, i, j;
    int andMax = 0, orMax = 0, xorMax = 0;

    printf("Enter n and k: ");
    scanf("%d %d", &n, &k);

    for(i = 1; i <= n; i++)
    {
        for(j = i + 1; j <= n; j++)
        {
            if((i & j) < k && (i & j) > andMax)
                andMax = i & j;

            if((i | j) < k && (i | j) > orMax)
                orMax = i | j;

            if((i ^ j) < k && (i ^ j) > xorMax)
                xorMax = i ^ j;
        }
    }

    printf("AND: %d\n", andMax);
    printf("OR: %d\n", orMax);
    printf("XOR: %d\n", xorMax);

    return 0;
}
```

Output:
<img width="771" height="487" alt="image" src="https://github.com/user-attachments/assets/85ee0ba3-fcdf-4a05-aea5-5338bd80d094" />

Result:
Thus, the program to print the maximum values for the AND, OR and XOR comparisons
is verified successfully.

 
EXP NO:23 C PROGRAM TO WRITE THE LOGIC FOR THE REQUESTS
Aim:
To write a C program to write the logic for the requests

Algorithm:
1.	Declare variables noshel and noque to store the number of shelves and the number of queries, respectively.
2.	Use scanf to take two integers as input for the number of shelves and queries.
3.	Declare a 2D array shelarr to represent shelves and books, and an array nobookarr to store the number of books on each shelf.
4.	Declare variables k and c to keep track of the book index and the total number of books.
5.	Use a for loop to iterate over the queries.
 
Program:
```
#include <stdio.h>

int main()
{
    int noshel, noque;
    int shelarr[1000][1000];
    int nobookarr[1000] = {0};
    int type, x, y, i;

    printf("Enter number of shelves and queries: ");
    scanf("%d %d", &noshel, &noque);

    for(i = 0; i < noque; i++)
    {
        printf("Enter query type: ");
        scanf("%d", &type);

        if(type == 1)
        {
            printf("Enter shelf number and pages: ");
            scanf("%d %d", &x, &y);

            shelarr[x][nobookarr[x]] = y;
            nobookarr[x]++;
        }
        else if(type == 2)
        {
            printf("Enter shelf number: ");
            scanf("%d", &x);

            printf("Number of books: %d\n", nobookarr[x]);
        }
        else if(type == 3)
        {
            printf("Enter shelf number and book number: ");
            scanf("%d %d", &x, &y);

            printf("Pages in the book: %d\n", shelarr[x][y]);
        }
    }

    return 0;
}
```

Output:
<img width="758" height="580" alt="image" src="https://github.com/user-attachments/assets/8b3cee1d-9b92-4788-8684-ed94dd8738eb" />

Result:
Thus, the program to write the logic for the requests is verified successfully.


 
EXP NO:24 C PROGRAM PRINT THE SUM OF THE INTEGERS IN THE ARRAY.
Aim:
To write a C program print the sum of the integers in the array.

Algorithm:
1.	Declare a variable n to store the number of integers.
2.	Use scanf to take an integer n as input.
3.	Declare an array a of size n to store the integers.
4.	Declare a variable sum and initialize it to zero.
5.	Use a for loop to iterate n times:
6.	Use scanf to input each integer and add it to the sum.
7.	Print the final sum using printf.



Program:
```
#include <stdio.h>

int main()
{
    int n, i, a[100], sum = 0;

    printf("Enter the number of elements: ");
    scanf("%d", &n);

    printf("Enter the elements:\n");

    for(i = 0; i < n; i++)
    {
        scanf("%d", &a[i]);
        sum = sum + a[i];
    }

    printf("Sum of the integers in the array = %d", sum);

    return 0;
}
```

Output:

<img width="756" height="443" alt="image" src="https://github.com/user-attachments/assets/903d8438-1230-4396-b5be-b9b52c2337be" />

 Result:
Thus, the program prints the sum of the integers in the array is verified successfully.

EXP NO 25: C PROGRAM TO COUNT THE NUMBER OF WORDS IN A      SENTENCE

Aim:

To write a C program that counts the number of words in a given sentence.

Algorithm:

1.	Input the sentence: Take a sentence from the user.
2.	Initialize a counter variable: This will keep track of the number of words.
3.	Process each character of the sentence:
o	Iterate through the sentence, checking each character.
o	If a character is not a space, it may belong to a word. If it's the first non-space character after a space or at the start, increment the word count.
4.	Handle spaces and punctuation: Skip over spaces, punctuation marks, and consider each word as a sequence of characters separated by spaces.
5.	Display the result: After processing the sentence, output the total word count.

Program:
```
#include <stdio.h>

int main()
{
    char str[200];
    int i, count = 0, inWord = 0;

    printf("Enter a sentence: ");
    fgets(str, sizeof(str), stdin);

    for(i = 0; str[i] != '\0'; i++)
    {
        if(str[i] == ' ' || str[i] == '\n' || str[i] == '\t')
        {
            inWord = 0;
        }
        else if(inWord == 0)
        {
            count++;
            inWord = 1;
        }
    }

    printf("Number of words = %d", count);

    return 0;
}
```

Output:

<img width="755" height="507" alt="image" src="https://github.com/user-attachments/assets/b8110731-cf8f-44d4-82fc-b3b199c71059" />

Result:

Thus, the program that counts the number of words in a given sentence is verified 
successfully.
