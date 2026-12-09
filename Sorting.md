
#include <stdio.h>
#include <string.h>

// Bubble Sort
void bubble_sort(int arr[], int n)
{
    int i, j, temp;

    for (i = 0; i < n - 1; i++)
    {
        for (j = 0; j < n - i - 1; j++)
        {
            if (arr[j] > arr[j + 1])
            {
                temp = arr[j];
                arr[j] = arr[j + 1];
                arr[j + 1] = temp;
            }
        }
    }
}

// Selection Sort
void selection_sort(int arr[], int n)
{
    int i, j, min_idx, temp;

    for (i = 0; i < n - 1; i++)
    {
        min_idx = i;

        for (j = i + 1; j < n; j++)
        {
            if (arr[j] < arr[min_idx])
                min_idx = j;
        }

        temp = arr[min_idx];
        arr[min_idx] = arr[i];
        arr[i] = temp;
    }
}

// Insertion Sort
void insertion_sort(int arr[], int n)
{
    int i, key, j;

    for (i = 1; i < n; i++)
    {
        key = arr[i];
        j = i - 1;

        while (j >= 0 && arr[j] > key)
        {
            arr[j + 1] = arr[j];
            j = j - 1;
        }

        arr[j + 1] = key;
    }
}

// Display Array
void print_array(const char* label, int arr[], int size)
{
    int i;

    printf("%s", label);

    for (i = 0; i < size; i++)
    {
        printf("%d ", arr[i]);
    }

    printf("\n");
}

// Main Function
int main()
{
    int n, i, choice;

    printf("Enter the number of products: ");
    scanf("%d", &n);

    int original_arr[n];
    int working_arr[n];

    printf("Enter the product IDs:\n");

    for (i = 0; i < n; i++)
    {
        scanf("%d", &original_arr[i]);
    }

    while (1)
    {
        memcpy(working_arr, original_arr, n * sizeof(int));

        printf("\n--- Main Menu ---\n");
        printf("1. Bubble Sort\n");
        printf("2. Selection Sort\n");
        printf("3. Insertion Sort\n");
        printf("4. Exit\n");
        printf("--------------------\n");
        printf("Enter your choice: ");
        scanf("%d", &choice);

        if (choice == 4)
        {
            printf("Exiting program.\n");
            break;
        }

        print_array("Original array: ", working_arr, n);

        switch (choice)
        {
            case 1:
                bubble_sort(working_arr, n);
                print_array("Array after Bubble Sort: ", working_arr, n);
                break;

            case 2:
                selection_sort(working_arr, n);
                print_array("Array after Selection Sort: ", working_arr, n);
                break;

            case 3:
                insertion_sort(working_arr, n);
                print_array("Array after Insertion Sort: ", working_arr, n);
                break;

            default:
                printf("Invalid choice. Please try again.\n");
        }
    }

    return 0;
}
