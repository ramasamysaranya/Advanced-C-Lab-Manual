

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
int max_of_four(int a, int b, int c, int d) {
    int largest = a;
    if (b > largest) largest = b;
    if (c > largest) largest = c;
    if (d > largest) largest = d;
    return largest;
}

int main(void) {
    int a, b, c, d;
    if (scanf("%d%d%d%d", &a, &b, &c, &d) != 4) return 1;
    printf("%d\n", max_of_four(a, b, c, d));
    return 0;
}
```

Output:
<img width="811" height="118" alt="image" src="https://github.com/user-attachments/assets/782687a9-a4de-4892-af0e-3a02eecbe727" />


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
void calculate_the_max(unsigned n, unsigned k) {
    unsigned best_and = 0, best_or = 0, best_xor = 0;
    for (unsigned i = 1; i < n; ++i) {
        for (unsigned j = i + 1; j <= n; ++j) {
            unsigned a = i & j, o = i | j, x = i ^ j;
            if (a < k && a > best_and) best_and = a;
            if (o < k && o > best_or) best_or = o;
            if (x < k && x > best_xor) best_xor = x;
        }
    }
    printf("%u\n%u\n%u\n", best_and, best_or, best_xor);
}

int main(void) {
    int n, k;
    if (scanf("%d%d", &n, &k) != 2 || n < 2 || k < 1) return 1;
    calculate_the_max((unsigned)n, (unsigned)k);
    return 0;
}
```

Output:
<img width="853" height="153" alt="image" src="https://github.com/user-attachments/assets/02d85456-f6bd-400c-acab-c660052ce381" />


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
#include <stdlib.h>
#include <stdint.h>

typedef struct {
    int *pages;
    size_t count, capacity;
} Shelf;

int append_book(Shelf *shelf, int pages) {
    if (shelf->count == shelf->capacity) {
        if (shelf->capacity > SIZE_MAX / sizeof(int) / 2) return 0;
        size_t capacity = shelf->capacity ? shelf->capacity * 2 : 1;
        int *books = realloc(shelf->pages, capacity * sizeof *books);
        if (!books) return 0;
        shelf->pages = books;
        shelf->capacity = capacity;
    }
    shelf->pages[shelf->count++] = pages;
    return 1;
}

int run_queries(Shelf shelves[], int count, int queries) {
    for (int i = 0; i < queries; ++i) {
        int type, index, value;
        if (scanf("%d%d", &type, &index) != 2 || index < 0 || index >= count)
            return 1;
        Shelf *shelf = &shelves[index];
        switch (type) {
            case 1:
                if (scanf("%d", &value) != 1 || value < 0 ||
                    !append_book(shelf, value)) return 1;
                break;
            case 2:
                if (scanf("%d", &value) != 1 || value < 0 ||
                    (size_t)value >= shelf->count) return 1;
                printf("%d\n", shelf->pages[value]);
                break;
            case 3:
                printf("%zu\n", shelf->count);
                break;
            default:
                return 1;
        }
    }
    return 0;
}

int main(void) {
    int count, queries;
    if (scanf("%d%d", &count, &queries) != 2 || count < 1 || queries < 0)
        return 1;
    Shelf *shelves = calloc((size_t)count, sizeof *shelves);
    if (!shelves) return 1;
    int status = run_queries(shelves, count, queries);
    for (int i = 0; i < count; ++i) free(shelves[i].pages);
    free(shelves);
    return status;
}
```

Output:
<img width="837" height="240" alt="image" src="https://github.com/user-attachments/assets/0c1ac29a-4418-45fc-8717-333af2431c89" />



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
#include <stdlib.h>

int main(void) {
    int n;
    if (scanf("%d", &n) != 1 || n < 0) return 1;
    int *values = calloc((size_t)n, sizeof *values);
    if (n && !values) return 1;
    long long sum = 0;
    for (int i = 0; i < n; ++i) {
        if (scanf("%d", &values[i]) != 1) { free(values); return 1; }
        sum += values[i];
    }
    printf("%lld\n", sum);
    free(values);
    return 0;
}
```
Output:
<img width="863" height="157" alt="image" src="https://github.com/user-attachments/assets/0f174db8-4558-4ef1-b350-9e5bc6597ca3" />


 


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
#include <ctype.h>

int main(void) {
    size_t words = 0;
    int in_word = 0, ch;
    while ((ch = getchar()) != EOF && ch != '\n') {
        if (isalnum(ch)) {
            if (!in_word) ++words;
            in_word = 1;
        } else {
            in_word = 0;
        }
    }
    printf("Words = %zu\n", words);
    return 0;
}
```

Output:
<img width="673" height="120" alt="image" src="https://github.com/user-attachments/assets/4873d8fa-3df6-4ccb-b270-e89c2215063e" />



Result:

Thus, the program that counts the number of words in a given sentence is verified 
successfully.
