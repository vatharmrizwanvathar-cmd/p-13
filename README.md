# p-13
/* WACP to read,display & to find the trace of a square matrix */
#include<stdio.h>
int main()
{
    int a[50][50],n,i,j,trace=0;
    printf("Enter the order of square matrix:\n");
    scanf("%d",&n);
    printf("Enter the elements:\n");
    for(i=0;i<n;i++)
    {
        for(j=0;j<n;j++)
        {
            scanf("%d",&a[i][j]);
        }
    }
    printf("Matrix is:\n");
    for(i=0;i<n;i++)
    {
        for(j=0;j<n;j++)
        {
            printf("%d\t",a[i][j]);
        }
        printf("\n");
    }
    for(i=0;i<n;i++)
    {
        trace+=a[i][i];
    }
    printf("Trace of the matrix=%d\n",trace);
    return 0;
}
output:
Enter the order of square matrix:
3
Enter the elements:
4
5
6
8
12
32
12
23
21
Matrix is:
4	5	6	
8	12	32	
12	23	21	
Trace of the matrix=37
