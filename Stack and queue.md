
#include <stdio.h>
#define MAX 5

// Stack
int stack[MAX];
int top = -1;

// Queue
int queue[MAX];
int front = -1;
int rear = -1;

// Push into stack
void pushStack(int parcel)
{
    if (top == MAX - 1)
        printf("Stack is full.\n");
    else
    {
        top++;
        stack[top] = parcel;
        printf("Parcel %d added to stack.\n", parcel);
    }
}

// Pop from stack
void popStack()
{
    if (top == -1)
        printf("Stack is empty.\n");
    else
    {
        printf("Parcel %d handled from stack.\n", stack[top]);
        top--;
    }
}

// Display stack
void displayStack()
{
    int i;

    if (top == -1)
        printf("Stack is empty.\n");
    else
    {
        printf("Stack (Top to Bottom):\n");
        for (i = top; i >= 0; i--)
            printf("%d\n", stack[i]);
    }
}

// Add into queue
void enqueue(int parcel)
{
    if (rear == MAX - 1)
        printf("Queue is full.\n");
    else
    {
        if (front == -1)
            front = 0;

        rear++;
        queue[rear] = parcel;
        printf("Parcel %d added to queue.\n", parcel);
    }
}

// Remove from queue
void dequeue()
{
    if (front == -1 || front > rear)
        printf("Queue is empty.\n");
    else
    {
        printf("Parcel %d handled from queue.\n", queue[front]);
        front++;
    }
}

// Display queue
void displayQueue()
{
    int i;

    if (front == -1 || front > rear)
        printf("Queue is empty.\n");
    else
    {
        printf("Queue (Front to Rear):\n");
        for (i = front; i <= rear; i++)
            printf("%d ", queue[i]);

        printf("\n");
    }
}

// Main Function
int main()
{
    int choice, parcel;

    while (1)
    {
        printf("\n===== POST OFFICE PARCEL SYSTEM =====\n");
        printf("1. Add Parcel to Stack\n");
        printf("2. Handle Parcel from Stack\n");
        printf("3. Display Stack\n");
        printf("4. Add Parcel to Queue\n");
        printf("5. Handle Parcel from Queue\n");
        printf("6. Display Queue\n");
        printf("7. Exit\n");

        printf("Enter your choice: ");
        scanf("%d", &choice);

        switch (choice)
        {
            case 1:
                printf("Enter parcel number: ");
                scanf("%d", &parcel);
                pushStack(parcel);
                break;

            case 2:
                popStack();
                break;

            case 3:
                displayStack();
                break;

            case 4:
                printf("Enter parcel number: ");
                scanf("%d", &parcel);
                enqueue(parcel);
                break;

            case 5:
                dequeue();
                break;

            case 6:
                displayQueue();
                break;

            case 7:
                printf("Exiting...\n");
                return 0;

            default:
                printf("Invalid choice.\n");
        }
    }

    return 0;
}
