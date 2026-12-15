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

```c
#include <stdio.h>
#include <string.h>

struct Person {
    char name[50];
    int age;
};

int main() {
    struct Person p;
    scanf("%d", &p.age);
    scanf("%s", p.name);
    printf("Age:%d\n", p.age);
    printf("Name:%svaccine:%d\n",p.name,p.age);
    
   
    if(p.age>6)
    printf("eligibility:yes");
    else
    printf("eligibility:no");
    return 0;
}
```


Output:

<img width="608" height="373" alt="493265264-0b7c9f2b-b05a-4d03-9500-73c88c259875" src="https://github.com/user-attachments/assets/57225f74-6ffd-41a2-a433-d06b30dd3638" />


Result:

Thus, the program is verified successfully.
