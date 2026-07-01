# Ice-Cream-Parlor-part-3

#include <stdio.h>

int main()
{
    int n, m;

    printf("Enter the size of the first array: ");
    scanf("%d", &n);

    int arr[n];

    printf("Enter the elements of the first array:\n");
    for(int i = 0; i < n; i++)
    {
        printf("Element %d: ", i + 1);
        scanf("%d", &arr[i]);
    }

    printf("\nEnter the size of the second array: ");
    scanf("%d", &m);

    int brr[m];

    printf("Enter the elements of the second array:\n");
    for(int i = 0; i < m; i++)
    {
        printf("Element %d: ", i + 1);
        scanf("%d", &brr[i]);
    }

    printf("\nMissing Numbers are:\n");

    for(int i = 0; i < m; i++)
    {
        int count1 = 0, count2 = 0;
        int alreadyPrinted = 0;

         for(int k = 0; k < i; k++)
        {
            if(brr[k] == brr[i])
            {
                alreadyPrinted = 1;
                break;
            }
        }

        if(alreadyPrinted)
            continue;

        for(int j = 0; j < n; j++)
        {
            if(arr[j] == brr[i])
                count1++;
        }

        for(int j = 0; j < m; j++)
        {
            if(brr[j] == brr[i])
                count2++;
        }

        if(count2 > count1)
        {
            printf("%d ", brr[i]);
        }
    }

    printf("\n");

    return 0;
}
