#include<stdio.h>
// #include<stdlib.h>
int main()
{
	int cost , profit,selling;
	printf("Enter the selling price of article=");
	scanf("%d",&selling);
	printf("Enter the profit on article=");
	scanf("%d",&profit);
	cost =selling-profit;
	printf("The cost price of article=%d",cost);
	return 0 ;
}