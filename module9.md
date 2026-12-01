EXP NO:11 C PROGRAM TO DISPLAY STACK ELEMENTS USING AN ARRAY.

Aim:
To write a C program to display stack elements using an array.
Algorithm:
1.	Include Necessary Header Files
2.	Declare Global Variables
3.	Define the Display Function
4.	Main Function (or Other Relevant Code)
5.	Initialize the stack and top as needed.
6.	Perform stack operations (push, pop, etc.).
7.	Use the display function to visualize the stack's contents
 
Program:
```
#include <stdio.h>
#define MAX 100

int main()
{
    int stack[MAX], n, i, top = -1;

    printf("Enter the number of elements: ");
    scanf("%d", &n);

    printf("Enter the stack elements: ");
    for(i = 0; i < n; i++)
    {
        scanf("%d", &stack[i]);
        top++;
    }

    printf("Stack elements are:\n");
    for(i = top; i >= 0; i--)
    {
        printf("%d\n", stack[i]);
    }

    return 0;
}
```

Output:

<img width="757" height="672" alt="image" src="https://github.com/user-attachments/assets/2e2ccbf9-2d46-47b3-b391-3ed5b5398079" />

Result:
Thus, the program to display stack elements using an array is verified successfully.
 

EXP NO:12  PROGRAM TO PUSH THE GIVEN ELEMENT IN TO A STACK USING ARRAY.
Aim:
To create a C program to push the given element in to a stack using array.
Algorithm:
1.	Declare global variables for the stack size, top index, and the stack itself.
2.	Define the push function to add a floating-point number to the stack.
3.	Initialize the stack size, top index, and the stack itself.
4.	Call the push function as needed.
 
Program:
```
#include <stdio.h>
#define MAX 100

int main()
{
    int stack[MAX], n, top = -1, item, i;

    printf("Enter stack size: ");
    scanf("%d", &n);

    printf("Enter number of elements: ");
    scanf("%d", &item);

    if(top == n - 1)
    {
        printf("Stack Overflow");
    }
    else
    {
        top++;
        stack[top] = item;
        printf("Element pushed successfully\n");
    }

    printf("Stack elements are:\n");

    for(i = top; i >= 0; i--)
    {
        printf("%d\n", stack[i]);
    }

    return 0;
}
```

Output:

<img width="760" height="592" alt="image" src="https://github.com/user-attachments/assets/63bea10f-4d4e-4dfa-8604-fb19aa339463" />



Result:
Thus, the program to push the given element in to a stack using array is verified successfully

EXP NO:13 C PROGRAM TO DISPLAY QUEUE ELEMENTS USING ARRAY.
Aim:
To write a C program to display queue elements using array

Algorithm:
1.	Declare global variables for the queue, rear, front, and iteration.
2.	Define the display function to print the elements of the queue.
3.	Initialize the queue, rear, and front as needed.
4.	Call the display function and perform other queue operations as needed.
 
Program:
```
#include <stdio.h>
#define MAX 100

int main()
{
    int queue[MAX], n, i;
    int front = 0, rear = -1;

    printf("Enter the number of elements: ");
    scanf("%d", &n);

    printf("Enter queue elements: ");
    for(i = 0; i < n; i++)
    {
        scanf("%d", &queue[i]);
        rear++;
    }

    printf("Queue elements are:\n");
    for(i = front; i <= rear; i++)
    {
        printf("%d ", queue[i]);
    }

    return 0;
}
```

Output:

<img width="768" height="610" alt="image" src="https://github.com/user-attachments/assets/27887b2c-e67f-417a-90b0-66455401922e" />

Result:
Thus, the program to display queue elements using array is verified successfully.

EXP NO:14 C PROGRAM TO INSERT ELEMENTS IN QUEUE USING ARRAY.
Aim:
To write a C program to insert elements in queue using array.

Algorithm:
1.	Declare global variables for the size, rear, front, and the queue itself.
2.	Define the enqueue function to add a float to the queue.
3.	Initialize the rear, front, and size of the queue as needed.
4.	Call the enqueue function as needed.

Program:
```
#include <stdio.h>
#define MAX 100

int main()
{
    int queue[MAX], n, i;
    int front = -1, rear = -1;

    printf("Enter number of elements: ");
    scanf("%d", &n);

    for(i = 0; i < n; i++)
    {
        if(rear == MAX - 1)
        {
            printf("Queue Overflow");
            return 0;
        }

        printf("Enter element: ");
        scanf("%d", &queue[i]);

        if(front == -1)
            front = 0;

        rear++;
    }

    printf("Queue elements are:\n");

    for(i = front; i <= rear; i++)
    {
        printf("%d ", queue[i]);
    }

    return 0;
}
```

Output:

<img width="763" height="603" alt="image" src="https://github.com/user-attachments/assets/eaec1459-7808-4c3d-884f-b42e678cc021" />

Result:
Thus, the program to insert elements in queue using array is verified successfully.

EXP NO:15 C FUNCTION TO DELETE ELEMENTS IN QUEUE USING ARRAY

Aim:

To create a function in C that deletes an element from a queue implemented using an array.

Algorithm:

1.	Check if the Queue is Empty
o	If the front pointer is -1, it means the queue is empty, and there are no elements to delete. Print a message indicating that the queue is empty.
2.	Delete the Front Element
o	If the queue is not empty, the element at the front index is deleted.
o	Increment the front pointer by 1 to remove the element and point to the next element in the queue.
3.	Check if the Queue Becomes Empty After Deletion:
o	After deletion, check if the front pointer has passed the rear pointer (front > rear). If this is true, reset both front and rear to -1, indicating that the queue is now empty.
4.	End the Function.

Program:
```
#include <stdio.h>
#define MAX 100

int queue[MAX], front = 0, rear = -1;

void deleteQueue()
{
    if (front > rear)
    {
        printf("Queue Underflow\n");
    }
    else
    {
        printf("Deleted element: %d\n", queue[front]);
        front++;
    }
}

int main()
{
    int n, i;

    printf("Enter number of elements: ");
    scanf("%d", &n);

    for (i = 0; i < n; i++)
    {
        printf("Enter element: ");
        scanf("%d", &queue[++rear]);
    }

    printf("Queue elements are: ");
    for (i = front; i <= rear; i++)
    {
        printf("%d ", queue[i]);
    }

    printf("\n");

    deleteQueue();

    printf("Queue after deletion: ");
    for (i = front; i <= rear; i++)
    {
        printf("%d ", queue[i]);
    }

    return 0;
}
```

Output:
<img width="765" height="545" alt="image" src="https://github.com/user-attachments/assets/5842f82e-59d2-4539-880d-d25dd2bc0ba0" />

Result:
Thus, the program to insert elements in queue using array is verified successfully.
























Result:
Thus, the function that deletes an element from a queue implemented using an array is verified successfully.
