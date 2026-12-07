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
#define CAPACITY 5

int stack[CAPACITY];
int top = -1;

int push(int value) {
    if (top == CAPACITY - 1) return 0;
    stack[++top] = value;
    return 1;
}

void display(void) {
    if (top == -1) { puts("Stack is empty."); return; }
    for (int i = top; i >= 0; --i)
        printf("%d%c", stack[i], i == 0 ? '\n' : ' ');
}

int main(void) {
    int count;
    if (scanf("%d", &count) != 1 || count < 0) return 1;
    for (int i = 0; i < count; ++i) {
        int value;
        if (scanf("%d", &value) != 1) return 1;
        if (!push(value)) puts("Stack is full.");
    }
    display();
    return 0;
}
```

Output:

<img width="841" height="140" alt="image" src="https://github.com/user-attachments/assets/8ce80318-0bcf-4872-a3b7-b75832f944c0" />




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
#define CAPACITY 5

float stack[CAPACITY];
int top = -1;

int push(float value) {
    if (top == CAPACITY - 1) return 0;
    stack[++top] = value;
    return 1;
}

void display(void) {
    if (top == -1) { puts("Stack is empty."); return; }
    for (int i = top; i >= 0; --i)
        printf("%.2f%c", stack[i], i == 0 ? '\n' : ' ');
}

int main(void) {
    int count;
    if (scanf("%d", &count) != 1 || count < 0) return 1;
    for (int i = 0; i < count; ++i) {
        float value;
        if (scanf("%f", &value) != 1) return 1;
        if (!push(value)) puts("Stack is full.");
    }
    display();
    return 0;
}
```

Output:
<img width="716" height="145" alt="image" src="https://github.com/user-attachments/assets/083e9d0e-dab0-49d3-8488-d5438085eaf1" />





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
#define CAPACITY 5

int queue[CAPACITY];
int front = -1, rear = -1;

int enqueue(int value) {
    if ((rear + 1) % CAPACITY == front) return 0;
    if (front == -1) front = 0;
    rear = (rear + 1) % CAPACITY;
    queue[rear] = value;
    return 1;
}

void display(void) {
    if (front == -1) { puts("Queue is empty."); return; }
    int i = front;
    for (;;) {
        printf("%d%c", queue[i], i == rear ? '\n' : ' ');
        if (i == rear) break;
        i = (i + 1) % CAPACITY;
    }
}

int main(void) {
    int count;
    if (scanf("%d", &count) != 1 || count < 0) return 1;
    for (int i = 0; i < count; ++i) {
        int value;
        if (scanf("%d", &value) != 1) return 1;
        if (!enqueue(value)) puts("Queue is full.");
    }
    display();
    return 0;
}
```

Output:

<img width="820" height="157" alt="image" src="https://github.com/user-attachments/assets/14ba0e76-0249-4de3-be8a-342843cfabc5" />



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
#define CAPACITY 5

float queue[CAPACITY];
int front = -1, rear = -1;

int enqueue(float value) {
    if ((rear + 1) % CAPACITY == front) return 0;
    if (front == -1) front = 0;
    rear = (rear + 1) % CAPACITY;
    queue[rear] = value;
    return 1;
}

void display(void) {
    if (front == -1) { puts("Queue is empty."); return; }
    int i = front;
    for (;;) {
        printf("%.2f%c", queue[i], i == rear ? '\n' : ' ');
        if (i == rear) break;
        i = (i + 1) % CAPACITY;
    }
}

int main(void) {
    int count;
    if (scanf("%d", &count) != 1 || count < 0) return 1;
    for (int i = 0; i < count; ++i) {
        float value;
        if (scanf("%f", &value) != 1) return 1;
        if (!enqueue(value)) puts("Queue is full.");
    }
    display();
    return 0;
}
```

Output:

<img width="831" height="151" alt="image" src="https://github.com/user-attachments/assets/1ffb98fb-7ede-435a-a783-e552537447d9" />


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
#define CAPACITY 5

int queue[CAPACITY];
int front = -1, rear = -1;

int enqueue(int value) {
    if ((rear + 1) % CAPACITY == front) return 0;
    if (front == -1) front = 0;
    rear = (rear + 1) % CAPACITY;
    queue[rear] = value;
    return 1;
}

int dequeue(int *value) {
    if (front == -1) return 0;
    *value = queue[front];
    if (front == rear) front = rear = -1;
    else front = (front + 1) % CAPACITY;
    return 1;
}

void display(void) {
    if (front == -1) { puts("Queue is empty."); return; }
    int i = front;
    for (;;) {
        printf("%d%c", queue[i], i == rear ? '\n' : ' ');
        if (i == rear) break;
        i = (i + 1) % CAPACITY;
    }
}

int main(void) {
    int count;
    if (scanf("%d", &count) != 1 || count < 0) return 1;
    for (int i = 0; i < count; ++i) {
        int value;
        if (scanf("%d", &value) != 1) return 1;
        if (!enqueue(value)) puts("Queue is full.");
    }
    int removed;
    if (dequeue(&removed)) printf("Deleted %d\n", removed);
    display();
    return 0;
}
```


Output:

<img width="832" height="162" alt="image" src="https://github.com/user-attachments/assets/001d3a5a-1e0a-49fa-85db-9aec492fcb63" />

Result:
Thus, the function that deletes an element from a queue implemented using an array is verified successfully.
