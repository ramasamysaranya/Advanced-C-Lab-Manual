EXP NO:1 C PROGRAM FOR ARRAY OF STRUCTURE TO CHECK ELIGIBILITY FOR THE VACCINE.

Aim:
To write a C program for array of structure to check eligibility for the vaccine person age above 6 years of age.

Algorithm:
1.	Declare structure eligible with age (integer) and n (character array)
2.	Declare variable e of type eligible
3.	Input age and name using scanf, store in e
4.	If e.age <= 6
-	Print "Vaccine Eligibility: No"
Else
-	Print "Vaccine Eligibility: Yes"
5.	Print details (e.age, e.n)
6.	Return 0
 
Program:
```
#include <stdio.h>
struct Eligible {
    int age;
    char name[64];
};

int main(void) {
    struct Eligible people[100];
    int count;
    puts("Enter count (1-100), then age and first name for each person.");
    if (scanf("%d", &count) != 1 || count < 1 || count > 100) return 1;
    for (int i = 0; i < count; ++i) {
        if (scanf("%d %63s", &people[i].age, people[i].name) != 2 ||
            people[i].age < 0) return 1;
    }
    for (int i = 0; i < count; ++i) {
        printf("%s, age %d - Vaccine Eligibility: %s\n", people[i].name,
               people[i].age, people[i].age > 6 ? "Yes" : "No");
    }
    return 0;
}
```

Output:
<img width="1011" height="241" alt="image" src="https://github.com/user-attachments/assets/e3d6b189-2578-4fa2-a7dd-44a377ca44a7" />




Result:
Thus, the program is verified successfully.
