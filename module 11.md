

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

```c
#include <stdio.h>
int max_of_four(int a, int b, int c, int d)
{
    int max=a;
    if(b>max)
    {
        max=b;
    }
    else if(c>max)
    {
        max=c;
    }
    else if(d>max)
    {
        max=d;
    }
    return max;
}
int main()
{
    int a,b,c,d;
    scanf("%d%d%d%d",&a,&b,&c,&d);
    printf("%d",max_of_four(a,b,c,d));
    return 0;
}
```

Output:

<img width="272" height="269" alt="493272619-2c2e72e9-b2fd-44e6-8d7b-f493d36d79d9" src="https://github.com/user-attachments/assets/caddb9b8-3f39-4cd8-a4a0-72175edcade8" />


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

```c
#include <stdio.h>

int main(){

int n, k;
scanf("%d%d", &n, &k);

int max_and = 0;
int max_or = 0;
int max_xor = 0;

for(int i=1; i<=n; i++){
    for(int j=i+1; j<=n; j++){
        int cur_and = i & j;
        int cur_or  = i | j;
        int cur_xor = i ^ j;
        
        if(cur_and < k && cur_and > max_and)
            max_and = cur_and;
        
        if(cur_or < k && cur_or > max_or)
            max_or = cur_or;
        
        if(cur_xor < k && cur_xor > max_xor)
            max_xor = cur_xor;
    }
}

printf("%d\n%d\n%d", max_and, max_or, max_xor);

}
```

Output:

<img width="616" height="488" alt="image" src="https://github.com/user-attachments/assets/531a2e2b-f484-4866-90fd-8d9da7a32fd8" />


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

```c
#include <stdio.h>
#include <stdlib.h>

int main(){
    
    int no_shelves, no_queries;
    scanf("%d%d", &no_shelves, &no_queries);
    
    int *books;
    int **pages;
    
    books = (int*)calloc(no_shelves, sizeof(int));
    pages = (int**)calloc(no_shelves, sizeof(int*));
    
    while(no_queries--){
        int type;
        scanf("%d", &type);
        
        if(type == 1){
            
            int x, y;
            scanf("%d%d", &x, &y);
            
            books[x]++;
            
            pages[x] = (int*)realloc(pages[x], books[x] * sizeof(int) );
            
            pages[x][books[x]-1] = y;
    
        }
        else if(type == 2){
            int x, y;
            scanf("%d%d", &x, &y);
            printf("%d\n", *(*(pages + x) + y));
        }
        else{
            int x;
            scanf("%d", &x);
            printf("%d\n", *(books + x));
        }
    }
    
    if(books){
        free(books);
    }
    
    for(int i=0; i<no_shelves; i++){
        if(*(pages + i)){
            free(*(pages + i));
        }
    }
    
    if(pages){
        free(pages);}
}
```

Output:

<img width="651" height="361" alt="image" src="https://github.com/user-attachments/assets/cfdbe5a3-9534-436b-93d5-7682ecab8c34" />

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

```c
#include <stdio.h>
#include <stdlib.h>

int main(){
    int n;
    scanf("%d", &n);
    
    int *arr = (int *)malloc(n * sizeof(int));
    for(int i=0; i<n; i++)
        scanf("%d", &arr[i]);
    
    int sum = 0;
    for(int i=0; i<n; i++)
        sum += arr[i];
    
    printf("%d", sum);
}
```

Output:

<img width="740" height="218" alt="493273130-9a19841a-ca5c-4ac3-a436-020ee6e5fb5b" src="https://github.com/user-attachments/assets/5f87b587-636a-4995-931c-4ba175cd0a3d" />


Result:
Thus, the program prints the sum of the integers in the array is verified successfully.


 
EXP NO 25: C PROGRAM TO COUNT THE NUMBER OF WORDS IN A SENTENCE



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

```c
#include<stdio.h>
#include<string.h>
int main()
{
    char str[100];
    fgets(str,sizeof(str),stdin);
    int len=sizeof(str);
    int count=1;
     for(int i=0;i<len-1;i++){
         if(str[i]==' ')
         count++;
         
     }
     printf("Total number of words in the string is :%d",count);
    return 0;
}
```

Output:

<img width="945" height="175" alt="493273302-310bffdd-11f0-404c-ab8c-296c483f31d2" src="https://github.com/user-attachments/assets/a729a57d-eac0-43ac-9f26-b10fe4f067ef" />



Result:

Thus, the program that counts the number of words in a given sentence is verified 
successfully.
