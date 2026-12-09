
#include <stdio.h>
#include <string.h>

struct Student {
    int roll;
    char name[50];
    char program[50];
    char course[50];
    int marks[5];
    int total;
    float average;
};

int main() {
    struct Student s[50], temp;
    int n = 0, choice, i, j, r, found;

    do {
        printf("\n1.Add\n2.Display\n3.Search\n4.Modify\n5.Sort\n6.Exit\n");
        printf("Enter choice: ");
        scanf("%d", &choice);

        if (choice == 1) {
            if (n >= 50) {
                printf("Database full\n");
                continue;
            }

            printf("Enter roll, name, program, course:\n");
            scanf("%d %49s %49s %49s", &s[n].roll, s[n].name, s[n].program, s[n].course);

            s[n].total = 0;
            printf("Enter 5 subject marks:\n");

            for (i = 0; i < 5; i++) {
                scanf("%d", &s[n].marks[i]);
                s[n].total += s[n].marks[i];
            }

            s[n].average = s[n].total / 5.0;
            n++;
        }

        else if (choice == 2) {
            printf("\nRoll Name Program Course Total Average\n");

            for (i = 0; i < n; i++) {
                printf("%d %s %s %s %d %.2f\n", s[i].roll, s[i].name, s[i].program, s[i].course, s[i].total, s[i].average);
            }
        }

        else if (choice == 3) {
            printf("Enter roll to search:\n");
            scanf("%d", &r);
            found = 0;

            for (i = 0; i < n; i++) {
                if (s[i].roll == r) {
                    printf("%d %s %s %s %d %.2f\n", s[i].roll, s[i].name, s[i].program, s[i].course, s[i].total, s[i].average);
                    found = 1;
                    break;
                }
            }

            if (!found) printf("Not found\n");
        }

        else if (choice == 4) {
            printf("Enter roll to modify:\n");
            scanf("%d", &r);
            found = 0;

            for (i = 0; i < n; i++) {
                if (s[i].roll == r) {
                    printf("Enter new name, program, course:\n");
                    scanf("%49s %49s %49s", s[i].name, s[i].program, s[i].course);

                    s[i].total = 0;
                    printf("Enter 5 subject marks:\n");

                    for (j = 0; j < 5; j++) {
                        scanf("%d", &s[i].marks[j]);
                        s[i].total += s[i].marks[j];
                    }

                    s[i].average = s[i].total / 5.0;
                    found = 1;
                    break;
                }
            }

            if (!found) printf("Not found\n");
        }

        else if (choice == 5) {
            for (i = 0; i < n - 1; i++) {
                for (j = i + 1; j < n; j++) {
                    if (s[i].total < s[j].total) {
                        temp = s[i];
                        s[i] = s[j];
                        s[j] = temp;
                    }
                }
            }

            printf("Sorted by performance\n");

            for (i = 0; i < n; i++) {
                printf("%d %s %s %s %d %.2f\n", s[i].roll, s[i].name, s[i].program, s[i].course, s[i].total, s[i].average);
            }
        }

    } while (choice != 6);

    return 0;
}
