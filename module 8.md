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

```c
#include <stdio.h>

int main() {
    int n;
    scanf("%d", &n);

    if (n >= 71 && n <= 79) {
        switch (n) {
            case 71: printf("seventy one\n"); break;
            case 72: printf("seventy two\n"); break;
            case 73: printf("seventy three\n"); break;
            case 74: printf("seventy four\n"); break;
            case 75: printf("seventy five\n"); break;
            case 76: printf("seventy six\n"); break;
            case 77: printf("seventy seven\n"); break;
            case 78: printf("seventy eight\n"); break;
            case 79: printf("seventy nine\n"); break;
        }
    } 
    else if (n > 79) {
        printf("Greater than 79\n");
    }

    return 0;
}
```

Output:

<img width="652" height="298" alt="564531709-55ddacbf-bc4c-416d-8f5f-d45333299ff2" src="https://github.com/user-attachments/assets/d06b3749-105c-429e-af7f-ba36f58d4dea" />


Result:
Thus, the program is verified successfully
 
EXP NO:7 C PROGRAM TO PRINT TEN SPACE-SEPARATED INTEGERS IN A SINGLE LINE DENOTING THE FREQUENCY OF EACH DIGIT FROM 0 TO 3 .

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

```c

#include <stdio.h>

int main() {
    char str[1000];
    int freq[10] = {0};

    scanf("%s", str);

    for (int i = 0; str[i] != '\0'; i++) {
        if (str[i] >= '0' && str[i] <= '9')
            freq[str[i] - '0']++;
    }

    for (int i = 0; i < 10; i++)
        printf("%d ", freq[i]);

    return 0;
}

```


Output:

<img width="786" height="223" alt="564531834-064b5aa2-590a-48b2-92de-13e095883eac" src="https://github.com/user-attachments/assets/bbd837e7-efc5-4ed0-aea2-f3220946315a" />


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

```c
#include <stdio.h>
#include <string.h>
#include <stdlib.h>

int main(){
    int n;
    scanf("%d", &n);
    
    char **arr = (char **)malloc(n * sizeof(char *));
    
    int i=0;
    while(i<n){
        char *str = (char *)malloc( 50 * sizeof(char));
        scanf("%s", str);
        arr[i] = str;
        printf("%s ", arr[i]);
        i++;
    }
    printf("\n");
    
    while(1){
        i = n-2;
        while(i>=0 && strcmp(arr[i], arr[i+1]) > 0)
            i--;
        // printf("%d ", i);
        if(i<0)
            break;
        
        int j=n-1;
        while(j>=0 && strcmp(arr[i], arr[j]) > 0)
            j--;
        // printf("%d ", j);
        
        char *temp = arr[i];
        arr[i] = arr[j];
        arr[j] = temp;
        
        i++;
        j=n-1;
        while(i<j){
            char *temp = arr[i];
            arr[i] = arr[j];
            arr[j] = temp;
            i++;
            j--;
        }
        
        for(int i=0; i<n; i++)
            printf("%s ", arr[i]);
        printf("\n");
        
    }
    
}

```



Output:


<img width="1006" height="483" alt="image" src="https://github.com/user-attachments/assets/2179f70d-0432-49f5-9164-152f9985d043" />



Result:
Thus, the program is verified successfully
 
EXP NO:9 C PROGRAM PRINT A PATTERN OF NUMBERS FROM 1 TO N AS SHOWN BELOW.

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

```c
#include <stdio.h>

int min(int a, int b){
    return a < b ? a : b;
}

int main(){
    int n;
    scanf("%d", &n);
    
    int size = 2*n-1;
    for(int i=0; i<size; i++){
        for(int j=0; j<size; j++){
            int val = min(min(i, j), min(size-i-1, size-j-1));
            printf("%d ", n-val);
        }
        printf("\n");
    }
}
```


Output:


<img width="1228" height="640" alt="image" src="https://github.com/user-attachments/assets/52c1a87b-9fad-471c-a09a-aa1862327fb3" />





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

```c

#include <stdio.h>
void square();
int main(){
    square();
    return 0;
}
void square(){
    int a;
    scanf("%d",&a);
    float ans = a*a;
    printf("The square of %d is : %.2f",a,ans);
}

```


Output:

<img width="938" height="301" alt="564532916-1a70641a-deda-4234-ad5a-670df608ff85" src="https://github.com/user-attachments/assets/176247b1-67ed-456b-b13e-d9310eb291f7" />


Result:
Thus, the program is verified successfully



