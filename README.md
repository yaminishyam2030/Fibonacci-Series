# Fibonacci-Series
 "Fibonacci Series is obtained by adding two previous numbers"



C PROGRAM:
'''c
#include<stdio.h>
int main()
{
int a,b,n,result;
printf("enter n value:");
scanf("%d",&n);
a=0;
b=1;
for(int i=0;i<=n;i++)
{
printf("%d",a);
result=a+b;
a=b;
b=result;
}
return 0;
}
'''
