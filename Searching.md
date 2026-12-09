
#include <stdio.h>
#include <string.h>

int sequentialSearch(char arr[][20], int n, char key[]) {
    for (int i = 0; i < n; i++) {
        if (strcmp(arr[i], key) == 0)
            return i;
    }
    return -1;
}

int binarySearch(char arr[][20], int n, char key[]) {
    int l = 0, r = n - 1, m, cmp;
    while (l <= r) {
        m = (l + r) / 2;
        cmp = strcmp(arr[m], key);
        if (cmp == 0) return m;
        else if (cmp < 0) l = m + 1;
        else r = m - 1;
    }
    return -1;
}

int main() {
    char contacts[5][20] = {"Amit", "Neha", "Ravi", "Sita", "Vikas"};
    char key[20];
    int n = 5;

    printf("Enter name to search: ");
    scanf("%19s", key);

    int pos1 = sequentialSearch(contacts, n, key);

    if (pos1 == -1)
        printf("Sequential Search: %s not found\n", key);
    else
        printf("Sequential Search: %s found at position %d\n", key, pos1 + 1);

    int pos2 = binarySearch(contacts, n, key);

    if (pos2 == -1)
        printf("Binary Search: %s not found\n", key);
    else
        printf("Binary Search: %s found at position %d\n", key, pos2 + 1);

    return 0;
}
