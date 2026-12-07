

EXP NO 26: C PROGRAM TO DISPLAY STACK ELEMENTS USING LINKED LIST.
Aim:
To write a C program to display stack elements using linked list.

Algorithm:
1.	Define a structure Node with two members: data to store the integer value and next to point to the next node in the linked list.
2.	Declare a global variable head representing the starting node of the linked list.
3.	Define a function display to print the elements of the linked list.
4.	Declare a pointer p and initialize it with the head of the linked list.
5.	Use a while loop to traverse the linked list:
6.	Print the data of the current node.
7.	Move to the next node using the next pointer.
 
Program:

```
#include <stdio.h>
#include <stdlib.h>

typedef struct Node {
    int data;
    struct Node *next;
} Node;

static Node *top;

int push(int value) {
    Node *node = malloc(sizeof *node);
    if (!node) return 0;
    node->data = value;
    node->next = top;
    top = node;
    return 1;
}

void display(void) {
    if (!top) { puts("Stack is empty."); return; }
    for (Node *p = top; p; p = p->next)
        printf("%d%c", p->data, p->next ? ' ' : '\n');
}

void clear(void) {
    while (top) {
        Node *next = top->next;
        free(top);
        top = next;
    }
}

int main(void) {
    int count;
    if (scanf("%d", &count) != 1 || count < 0) return 1;
    for (int i = 0; i < count; ++i) {
        int value;
        if (scanf("%d", &value) != 1 || !push(value)) {
            clear();
            return 1;
        }
    }
    display();
    clear();
    return 0;
}
```

Output:

<img width="755" height="142" alt="image" src="https://github.com/user-attachments/assets/d18a9fb8-b555-4699-9ef5-910075f51896" />



Result:
Thus, the program to display stack elements using linked list is verified successfully. 



EXP.NO 27: C PROGRAM TO POP AN ELEMENT FROM THE GIVEN STACK USING 
LINKED LIST.
Aim:
To write a C program to pop an element from the given stack using liked list.

Algorithm:
1.	Check for Empty Stack
2.	If head is equal to NULL, Print "Stack is empty."
3.	Else Proceed to the next step.
4.	Set head to point to the next node in the stack.
 
Program:
```
#include <stdio.h>
#include <stdlib.h>

typedef struct Node {
    int data;
    struct Node *next;
} Node;

static Node *top;

int push(int value) {
    Node *node = malloc(sizeof *node);
    if (!node) return 0;
    node->data = value;
    node->next = top;
    top = node;
    return 1;
}

int pop(int *value) {
    if (!top) return 0;
    Node *removed = top;
    *value = removed->data;
    top = removed->next;
    free(removed);
    return 1;
}

void display(void) {
    if (!top) { puts("Stack is empty."); return; }
    for (Node *p = top; p; p = p->next)
        printf("%d%c", p->data, p->next ? ' ' : '\n');
}

void clear(void) {
    while (top) {
        Node *next = top->next;
        free(top);
        top = next;
    }
}

int main(void) {
    int count;
    if (scanf("%d", &count) != 1 || count < 0) return 1;
    for (int i = 0; i < count; ++i) {
        int value;
        if (scanf("%d", &value) != 1 || !push(value)) {
            clear();
            return 1;
        }
    }
    int value;
    if (pop(&value)) printf("Popped %d\n", value);
    display();
    clear();
    return 0;
}
```
Output:

<img width="836" height="162" alt="image" src="https://github.com/user-attachments/assets/4bad0bc5-f2f5-4f79-baf2-40defb97304f" />




Result:
Thus, the program to pop an element from the given stack using liked list is verified successfully.

 
EXP NO:28 C PROGRAM TO DISPLAY QUEUE ELEMENTS USING LINKED LIST.
Aim:
To write a C program to display queue elements using linked list.
Algorithm:
1.	Check if Queue is Empty
2.	Display Queue Elements
3.	Print the data of the current node pointed to by front
4.	Update front to point to the next node.
5.	End the display function.
 
Program:
```
#include <stdio.h>
#include <stdlib.h>

typedef struct Node {
    int data;
    struct Node *next;
} Node;

static Node *front;
static Node *rear;

int enqueue(int value) {
    Node *node = malloc(sizeof *node);
    if (!node) return 0;
    node->data = value;
    node->next = NULL;
    if (rear) rear->next = node;
    else front = node;
    rear = node;
    return 1;
}

void display(void) {
    if (!front) { puts("Queue is empty."); return; }
    for (Node *p = front; p; p = p->next)
        printf("%d%c", p->data, p->next ? ' ' : '\n');
}

void clear(void) {
    while (front) {
        Node *next = front->next;
        free(front);
        front = next;
    }
    rear = NULL;
}

int main(void) {
    int count;
    if (scanf("%d", &count) != 1 || count < 0) return 1;
    for (int i = 0; i < count; ++i) {
        int value;
        if (scanf("%d", &value) != 1 || !enqueue(value)) {
            clear();
            return 1;
        }
    }
    display();
    clear();
    return 0;
}
```


Output:
<img width="790" height="152" alt="image" src="https://github.com/user-attachments/assets/011bd34a-7ccd-45e3-82b0-c3f3261c8e18" />



Result:
Thus, the program to display queue elements using linked list is verified successfully.


 
EXP NO:29 C PROGRAM TO INSERT ELEMENTS IN QUEUE USING LINKED LIST

Aim:
To write a C program to insert elements in queue using linked list

Algorithm:
1.	Allocate Memory for New Node
2.	Set Data and Next Pointer
3.	Check if Queue is Empty
4.	Set both front and rear to point to the new node p.
5.	Set the next pointer of the current rear to point to the new node p.
6.	End of Enqueue Operation
 
Program:
```
#include <stdio.h>
#include <stdlib.h>

typedef struct Node {
    int data;
    struct Node *next;
} Node;

static Node *front;
static Node *rear;

int enqueue(int value) {
    Node *node = malloc(sizeof *node);
    if (!node) return 0;
    node->data = value;
    node->next = NULL;
    if (rear) rear->next = node;
    else front = node;
    rear = node;
    return 1;
}

void display(void) {
    if (!front) { puts("Queue is empty."); return; }
    for (Node *p = front; p; p = p->next)
        printf("%d%c", p->data, p->next ? ' ' : '\n');
}

void clear(void) {
    while (front) {
        Node *next = front->next;
        free(front);
        front = next;
    }
    rear = NULL;
}

int main(void) {
    int count;
    if (scanf("%d", &count) != 1 || count < 0) return 1;
    for (int i = 0; i < count; ++i) {
        int value;
        if (scanf("%d", &value) != 1 || !enqueue(value)) {
            clear();
            return 1;
        }
    }
    display();
    clear();
    return 0;
}
```



Output:

<img width="846" height="160" alt="image" src="https://github.com/user-attachments/assets/b0616e9e-cf11-46ec-8413-04ae9998dcff" />


Result:
Thus, the program to insert elements in queue using linked list is verified successfully.



EXP NO:30 C FUNCTION TO FIND THE PEEK OF QUEUE USING LINKED LIST.


Aim:

The aim of this function is to retrieve the "peek" (the front element) of a queue implemented using a linked list

Algorithm:

1.	Check if the queue is empty:
o	If the queue is empty (i.e., the front pointer is NULL), return an error or a message indicating that the queue is empty.
2.	Access the front element:
o	If the queue is not empty, return the data stored in the front node of the linked list (i.e., the element at the head of the queue).

Program:

```
#include <stdio.h>
#include <stdlib.h>

typedef struct Node {
    int data;
    struct Node *next;
} Node;

static Node *front;
static Node *rear;

int enqueue(int value) {
    Node *node = malloc(sizeof *node);
    if (!node) return 0;
    node->data = value;
    node->next = NULL;
    if (rear) rear->next = node;
    else front = node;
    rear = node;
    return 1;
}

int peek(int *value) {
    if (!front) return 0;
    *value = front->data;
    return 1;
}

void clear(void) {
    while (front) {
        Node *next = front->next;
        free(front);
        front = next;
    }
    rear = NULL;
}

int main(void) {
    int count;
    if (scanf("%d", &count) != 1 || count < 0) return 1;
    for (int i = 0; i < count; ++i) {
        int value;
        if (scanf("%d", &value) != 1 || !enqueue(value)) {
            clear();
            return 1;
        }
    }
    int value;
    if (peek(&value)) printf("Front = %d\n", value);
    else puts("Queue is empty.");
    clear();
    return 0;
}
```

Output:
<img width="860" height="122" alt="image" src="https://github.com/user-attachments/assets/cf659ecb-ee0c-4cde-a740-a7b63ef67aa3" />



Result:

Thus, the program to retrieve the "peek" (the front element) of a queue implemented using a linked list is verified successfully.


