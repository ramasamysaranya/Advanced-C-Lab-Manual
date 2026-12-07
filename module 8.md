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
int main(void) {
    int n;
    if (scanf("%d", &n) != 1) return 1;
    switch (n) {
        case 5: puts("seventy one"); break;
        case 6: puts("seventy two"); break;
        case 7: puts("seventy three"); break;
        case 8: puts("seventy four"); break;
        case 9: puts("seventy five"); break;
        case 10: puts("seventy six"); break;
        case 11: puts("seventy seven"); break;
        case 12: puts("seventy eight"); break;
        case 13: puts("seventy nine"); break;
        default: puts(n > 13 ? "Greater than 13" : "Less than 5");
    }
    return 0;
}
```




Output:


<img width="837" height="128" alt="image" src="https://github.com/user-attachments/assets/0f91974c-8ed3-45cb-8bb5-3aab96dae401" />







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
int main(void) {
    size_t count[10] = {0};
    int ch;
    while ((ch = getchar()) != EOF && ch != '\n') {
        if (ch >= '0' && ch <= '9') ++count[ch - '0'];
    }
    for (int i = 0; i < 10; ++i)
        printf("%zu%c", count[i], i == 9 ? '\n' : ' ');
    return 0;
}
```




Output:


<img width="680" height="107" alt="image" src="https://github.com/user-attachments/assets/878cc984-2822-4f46-a6b9-2d7590f04857" />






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
#include <stdlib.h>
#include <string.h>

int compare(const void *left, const void *right) {
    char *const *a = left;
    char *const *b = right;
    return strcmp(*a, *b);
}

void swap(char **a, char **b) {
    char *temp = *a;
    *a = *b;
    *b = temp;
}

int next_permutation(char **words, int n) {
    int pivot = n - 2;
    while (pivot >= 0 && strcmp(words[pivot], words[pivot + 1]) >= 0) --pivot;
    if (pivot < 0) return 0;
    int successor = n - 1;
    while (strcmp(words[successor], words[pivot]) <= 0) --successor;
    swap(&words[pivot], &words[successor]);
    for (int i = pivot + 1, j = n - 1; i < j; ++i, --j)
        swap(&words[i], &words[j]);
    return 1;
}

int main(void) {
    int n;
    if (scanf("%d", &n) != 1 || n < 1) return 1;
    char **words = calloc((size_t)n, sizeof *words);
    if (!words) return 1;
    int used = 0;
    while (used < n) {
        words[used] = malloc(64);
        if (!words[used] || scanf("%63s", words[used]) != 1) break;
        ++used;
    }
    if (used == n) {
        qsort(words, (size_t)n, sizeof *words, compare);
        do {
            for (int i = 0; i < n; ++i)
                printf("%s%c", words[i], i + 1 == n ? '\n' : ' ');
        } while (next_permutation(words, n));
    }
    for (int i = 0; i < n; ++i) free(words[i]);
    free(words);
    return used == n ? 0 : 1;
}
```



Output:

<img width="855" height="187" alt="image" src="https://github.com/user-attachments/assets/d33aa339-bbd5-495f-803f-1f65308d7b8e" />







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
int min(int a, int b) { return a < b ? a : b; }

int main(void) {
    int n;
    if (scanf("%d", &n) != 1 || n < 1) return 1;
    long long side = 2LL * n - 1;
    for (long long row = 0; row < side; ++row) {
        int vertical = row < n ? (int)row : (int)(side - 1 - row);
        for (long long col = 0; col < side; ++col) {
            int horizontal = col < n ? (int)col : (int)(side - 1 - col);
            printf("%d%c", n - min(vertical, horizontal), col + 1 == side ? '\n' : ' ');
        }
    }
    return 0;
}
```



Output:

<img width="825" height="183" alt="image" src="https://github.com/user-attachments/assets/d9bd23ef-23ce-4776-83d3-a5b24257bb11" />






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
#include <stdlib.h>

long long square(void) {
    int number;
    if (scanf("%d", &number) != 1) exit(EXIT_FAILURE);
    return (long long)number * number;
}

int main(void) {
    printf("Square = %lld\n", square());
    return 0;
}
```


Output:

<img width="857" height="105" alt="image" src="https://github.com/user-attachments/assets/fde85094-c4a2-4d12-bb2e-f46abb821464" />







Result:
Thus, the program is verified successfully



























