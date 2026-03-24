# c-module-1e
# EX NO-1)e)-To calculate the total, average and percentage of marks in 4 subjects.

# AIM: 
To write a C program to calculate total, average and percentage of marks in 4 subjects.

# ALGORITHM: 
1)Get the input marks from the user. 
2)calculate the total ,average and percentage. 
3)print the outputs using printf() function.

# PROGRAM:
```
#include <stdio.h>
int main()
{
    int num1,num2,num3,num4;
    float tot,avg,percent;
    scanf("%d %d %d %d",&num1,&num2,&num3,&num4);
    tot=num1+num2+num3+num4;
    avg=tot/4;
    percent=tot/4;
    printf("Total marks = %.2f \n",tot);
    printf("Average marks = %.2f \n",avg);
    printf("Percentage = %.2f",percent);
}
```
# OUTPUT:
<img width="635" height="314" alt="image" src="https://github.com/user-attachments/assets/ad573495-61e2-4a73-801f-251e418896f0" />

# RESULT: 
Thus the C program to calculate the total, average and percentage of marks in 4 subjects is successfully executed.
