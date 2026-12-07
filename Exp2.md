EXP NO:2 C PROGRAM FOR PASSING STRUCTURES AS FUNCTION ARGUMENTS AND RETURNING A STRUCTURE FROM A FUNCTION
Aim:
To write a C program for passing structure as function and returning a structure from a function

Algorithm:
1.	Define structure numbers with members a and b.
2.	Declare variable n of type numbers.
3.	Prompt the user to enter values for a and b.
4.	Input values for a and b into n using scanf.
5.	Call the add function with n as an argument.
6.	Print the result returned by the add function.
7.	Return 0
 
Program:
```
#include <stdio.h>
struct Numbers { int a, b; };
struct Result { long long sum; };

struct Result add(struct Numbers numbers) {
    struct Result result = { (long long)numbers.a + numbers.b };
    return result;
}

int main(void) {
    struct Numbers numbers;
    puts("Enter two integers.");
    if (scanf("%d%d", &numbers.a, &numbers.b) != 2) return 1;
    struct Result result = add(numbers);
    printf("Sum = %lld\n", result.sum);
    return 0;
}
```


Output:

<img width="1042" height="177" alt="image" src="https://github.com/user-attachments/assets/a45df4e4-09b8-4356-bff8-7a5913b11de3" />






Result:
Thus, the program is verified successfully
