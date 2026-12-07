EXP NO:16 C PROGRAM TO SEARCH A GIVEN ELEMENT IN THE GIVEN LINKED LIST.
Aim:
To write a C program to search a given element in the given linked list.

Algorithm:
1.	Define the structure for a node in a linked list.
2.	Define the search function to find a specific character in the linked list.
3.	Initialize the head of the linked list as needed.
4.	Call the search function and perform other linked list operations as needed.
 
Program:

```
#include <stdio.h>
#include <stdlib.h>

typedef struct Node {
    char data;
    struct Node *next;
} Node;

static Node *head;
static Node *tail;

int append(char value) {
    Node *node = malloc(sizeof *node);
    if (!node) return 0;
    node->data = value;
    node->next = NULL;
    if (tail) tail->next = node;
    else head = node;
    tail = node;
    return 1;
}

int search(char target) {
    int position = 1;
    for (Node *p = head; p; p = p->next, ++position)
        if (p->data == target) return position;
    return 0;
}

void clear(void) {
    while (head) {
        Node *next = head->next;
        free(head);
        head = next;
    }
    tail = NULL;
}

int main(void) {
    int count;
    if (scanf("%d", &count) != 1 || count < 0) return 1;
    for (int i = 0; i < count; ++i) {
        char value;
        if (scanf(" %c", &value) != 1 || !append(value)) {
            clear();
            return 1;
        }
    }
    char target;
    if (scanf(" %c", &target) != 1) { clear(); return 1; }
    int position = search(target);
    if (position) printf("Found at position %d\n", position);
    else puts("Element not found.");
    clear();
    return 0;
}
```

Output:
<img width="982" height="196" alt="image" src="https://github.com/user-attachments/assets/52452399-38c0-4c63-a17a-3874e73a3e89" />




Result:
Thus, the program to search a given element in the given linked list is verified successfully.


 
EXP NO:17  PROGRAM TO INSERT A NODE IN A LINKED LIST.
Aim:
To write a C program to insert a node in a linked list.
Algorithm:
1.	Define the structure for a node in a linked list
2.	Define the insert function to insert a new node with character data at the end of the linked list.
3.	Initialize the head of the linked list as needed.
4.	Call the insert function and perform other linked list operations as needed.
 
Program:
```
#include <stdio.h>
#include <stdlib.h>

typedef struct Node {
    char data;
    struct Node *next;
} Node;

static Node *head;
static Node *tail;

int append(char value) {
    Node *node = malloc(sizeof *node);
    if (!node) return 0;
    node->data = value;
    node->next = NULL;
    if (tail) tail->next = node;
    else head = node;
    tail = node;
    return 1;
}

void display(void) {
    if (!head) { puts("List is empty."); return; }
    for (Node *p = head; p; p = p->next)
        printf("%c%c", p->data, p->next ? ' ' : '\n');
}

void clear(void) {
    while (head) {
        Node *next = head->next;
        free(head);
        head = next;
    }
    tail = NULL;
}

int main(void) {
    int count;
    if (scanf("%d", &count) != 1 || count < 0) return 1;
    for (int i = 0; i < count; ++i) {
        char value;
        if (scanf(" %c", &value) != 1 || !append(value)) {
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

<img width="1008" height="172" alt="image" src="https://github.com/user-attachments/assets/fa4df9ec-5f07-4550-8df0-0c9951a11977" />


 
Result:
Thus, the program to insert a node in a linked list is verified successfully.


 
EXP NO:18 C PROGRAM TO TRAVERSE A DOUBLY LINKED LIST
Aim:
To write a C program to traverse a doubly linked list.

Algorithm:
1.	Initialize a temporary pointer (temp) to the head of the list.
2.	Use a while loop to traverse the list until the end (temp == NULL) is reached.
3.	Inside the loop, print the data of the current node.
4.	Move to the next node by updating the temp pointer to point to the next node (temp = temp->next).
 
Program:

```
#include <stdio.h>
#include <stdlib.h>

typedef struct Node {
    int data;
    struct Node *next;
    struct Node *prev;
} Node;

static Node *head;
static Node *tail;

int append(int value) {
    Node *node = malloc(sizeof *node);
    if (!node) return 0;
    node->data = value;
    node->next = NULL;
    node->prev = tail;
    if (tail) tail->next = node;
    else head = node;
    tail = node;
    return 1;
}

void display(void) {
    if (!head) { puts("List is empty."); return; }
    for (Node *p = head; p; p = p->next)
        printf("%d%c", p->data, p->next ? ' ' : '\n');
    for (Node *p = tail; p; p = p->prev)
        printf("%d%c", p->data, p->prev ? ' ' : '\n');
}

void clear(void) {
    while (head) {
        Node *next = head->next;
        free(head);
        head = next;
    }
    tail = NULL;
}

int main(void) {
    int count;
    if (scanf("%d", &count) != 1 || count < 0) return 1;
    for (int i = 0; i < count; ++i) {
        int value;
        if (scanf("%d", &value) != 1 || !append(value)) {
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
<img width="952" height="173" alt="image" src="https://github.com/user-attachments/assets/1dedb6b5-1aa2-4a38-b4d7-e69a5be5e484" />



Result:
Thus, the program to traverse a doubly linked list is verified successfully. 



EXP NO:19 C PROGRAM TO INSERT AN ELEMENT IN DOUBLY LINKED LIST
Aim:
To write a C program to insert an element in doubly linked list

Algorithm:
1.	Create a new node (newNode) and allocate memory for it.
2.	Set the data of the new node to the provided value.
3.	If the list is empty, set the new node as the head.
4.	If the list is not empty, traverse the list to find the last node.
5.	Set the new node's prev pointer to the last node and update the last node's next pointer to the new node.
 
Program:
```
#include <stdio.h>
#include <stdlib.h>

typedef struct Node {
    int data;
    struct Node *next;
    struct Node *prev;
} Node;

static Node *head;
static Node *tail;

int append(int value) {
    Node *node = malloc(sizeof *node);
    if (!node) return 0;
    node->data = value;
    node->next = NULL;
    node->prev = tail;
    if (tail) tail->next = node;
    else head = node;
    tail = node;
    return 1;
}

void display(void) {
    if (!head) { puts("List is empty."); return; }
    for (Node *p = head; p; p = p->next)
        printf("%d%c", p->data, p->next ? ' ' : '\n');
}

void clear(void) {
    while (head) {
        Node *next = head->next;
        free(head);
        head = next;
    }
    tail = NULL;
}

int main(void) {
    int count;
    if (scanf("%d", &count) != 1 || count < 0) return 1;
    for (int i = 0; i < count; ++i) {
        int value;
        if (scanf("%d", &value) != 1 || !append(value)) {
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
<img width="922" height="182" alt="image" src="https://github.com/user-attachments/assets/cfb94291-a0d5-4e3d-937c-9e6b7bd686e0" />



Result:
Thus, the program to insert an element in doubly linked list is verified successfully.




EXP NO:20 C FUNCTION TO DELETE A GIVEN ELEMENT IN THE GIVEN LINKED LIST




Aim:
To write a C function that deletes a given element from a linked list.

Algorithm:
1.	Check if the Linked List is Empty:
o	If the head of the linked list is NULL, print a message indicating the list is empty and exit the function.
2.	Traverse the Linked List:
o	Start from the head node and iterate through the list to find the node that contains the given element (data).
3.	Handle Deletion of the First Node:
o	If the element to be deleted is found in the head node:
	Update the head of the linked list to point to the next node (i.e., head = head->next).
	Free the memory allocated to the node to be deleted.
	Exit the function.
4.	Traverse and Delete from the Middle or End:
o	If the element is not in the head node, continue traversing the list by checking each node’s next pointer.
o	When the node with the element is found, update the previous node’s next pointer to point to the next node of the node to be deleted (prev->next = current->next).
o	Free the memory allocated to the node to be deleted.
5.	Handle the Case when the Element is Not Found:
o	If the element is not found in any node, print a message indicating the element is not present in the list.
6.	End the Function.


Program:
```
#include <stdio.h>
#include <stdlib.h>

typedef struct Node {
    int data;
    struct Node *next;
} Node;

static Node *head;
static Node *tail;

int append(int value) {
    Node *node = malloc(sizeof *node);
    if (!node) return 0;
    node->data = value;
    node->next = NULL;
    if (tail) tail->next = node;
    else head = node;
    tail = node;
    return 1;
}

void delete_first(int target) {
    if (!head) { puts("List is empty."); return; }
    Node *previous = NULL;
    Node *current = head;
    while (current && current->data != target) {
        previous = current;
        current = current->next;
    }
    if (!current) { puts("Element not found."); return; }
    if (previous) previous->next = current->next;
    else head = current->next;
    if (tail == current) tail = previous;
    free(current);
    printf("Deleted %d\n", target);
}

void display(void) {
    if (!head) { puts("List is empty."); return; }
    for (Node *p = head; p; p = p->next)
        printf("%d%c", p->data, p->next ? ' ' : '\n');
}

void clear(void) {
    while (head) {
        Node *next = head->next;
        free(head);
        head = next;
    }
    tail = NULL;
}

int main(void) {
    int count;
    if (scanf("%d", &count) != 1 || count < 0) return 1;
    for (int i = 0; i < count; ++i) {
        int value;
        if (scanf("%d", &value) != 1 || !append(value)) {
            clear();
            return 1;
        }
    }
    int target;
    if (scanf("%d", &target) != 1) { clear(); return 1; }
    delete_first(target);
    display();
    clear();
    return 0;
}
```

Output:
<img width="1022" height="220" alt="image" src="https://github.com/user-attachments/assets/234427ba-ab05-4b5d-afeb-cb783eef80be" />






Result:
Thus, the function that deletes a given element from a linked list is verified successfully.





