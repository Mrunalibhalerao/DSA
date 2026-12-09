
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

struct Node
{
    char line[200];
    struct Node* next;
};

struct Node* head = NULL;

void insert_front();
void insert_end();
void insert_middle();
void delete_front();
void delete_end();
void delete_middle();
void display();
void display_reverse(struct Node* current);
void reverse_list();
int count_nodes();

struct Node* create_node()
{
    struct Node* newNode = (struct Node*)malloc(sizeof(struct Node));

    if (newNode == NULL)
    {
        printf("Error: Memory allocation failed.\n");
        exit(1);
    }

    printf("Enter the line of text: ");
    fgets(newNode->line, sizeof(newNode->line), stdin);
    newNode->next = NULL;

    return newNode;
}

int main()
{
    int choice;

    while (1)
    {
        printf("\n--- Main Menu ---\n");
        printf("1. Insert Line at Front\n");
        printf("2. Insert Line at End\n");
        printf("3. Insert Line at a Specific Position\n");
        printf("4. Delete Line from Front\n");
        printf("5. Delete Line from End\n");
        printf("6. Delete Line from a Specific Position\n");
        printf("7. Display Text\n");
        printf("8. Display Text in Reverse\n");
        printf("9. Reverse the Entire Text\n");
        printf("10. Exit\n");
        printf("-----------------------------------\n");
        printf("Enter your choice: ");
        scanf("%d", &choice);
        while (getchar() != '\n');

        switch (choice)
        {
            case 1: insert_front(); break;
            case 2: insert_end(); break;
            case 3: insert_middle(); break;
            case 4: delete_front(); break;
            case 5: delete_end(); break;
            case 6: delete_middle(); break;
            case 7: display(); break;

            case 8:
                if (head == NULL)
                    printf("The text is empty.\n");
                else
                {
                    printf("\n--- Text in Reverse Order ---\n");
                    display_reverse(head);
                }
                break;

            case 9: reverse_list(); break;

            case 10:
                printf("Exiting program.\n");
                exit(0);

            default:
                printf("Invalid choice! Please try again.\n");
        }
    }

    return 0;
}

void insert_front()
{
    struct Node* newNode = create_node();
    newNode->next = head;
    head = newNode;
    printf("Line inserted at the front.\n");
}

void insert_end()
{
    struct Node* newNode = create_node();

    if (head == NULL)
        head = newNode;
    else
    {
        struct Node* temp = head;
        while (temp->next != NULL)
            temp = temp->next;
        temp->next = newNode;
    }

    printf("Line inserted at the end.\n");
}

void insert_middle()
{
    int pos, i = 1;
    int node_count = count_nodes();

    printf("Enter the position to insert (1 to %d): ", node_count + 1);
    scanf("%d", &pos);
    while (getchar() != '\n');

    if (pos < 1 || pos > node_count + 1)
    {
        printf("Invalid position.\n");
        return;
    }

    if (pos == 1)
        insert_front();
    else if (pos == node_count + 1)
        insert_end();
    else
    {
        struct Node* temp = head;

        while (i < pos - 1)
        {
            temp = temp->next;
            i++;
        }

        struct Node* newNode = create_node();
        newNode->next = temp->next;
        temp->next = newNode;

        printf("Line inserted at position %d.\n", pos);
    }
}

void delete_front()
{
    if (head == NULL)
    {
        printf("The text is empty. Nothing to delete.\n");
        return;
    }

    struct Node* temp = head;
    head = head->next;
    printf("Deleted line: %s", temp->line);
    free(temp);
}

void delete_end()
{
    if (head == NULL)
    {
        printf("The text is empty. Nothing to delete.\n");
        return;
    }

    if (head->next == NULL)
    {
        delete_front();
        return;
    }

    struct Node* temp = head;
    struct Node* prev = NULL;

    while (temp->next != NULL)
    {
        prev = temp;
        temp = temp->next;
    }

    prev->next = NULL;
    printf("Deleted line: %s", temp->line);
    free(temp);
}

void delete_middle()
{
    int pos, i = 1;
    int node_count = count_nodes();

    if (node_count == 0)
    {
        printf("The text is empty. Nothing to delete.\n");
        return;
    }

    printf("Enter the position to delete (1 to %d): ", node_count);
    scanf("%d", &pos);
    while (getchar() != '\n');

    if (pos < 1 || pos > node_count)
    {
        printf("Invalid position.\n");
        return;
    }

    if (pos == 1)
        delete_front();
    else
    {
        struct Node* temp = head;
        struct Node* prev = NULL;

        while (i < pos)
        {
            prev = temp;
            temp = temp->next;
            i++;
        }

        prev->next = temp->next;
        printf("Deleted line: %s", temp->line);
        free(temp);
    }
}

void display()
{
    if (head == NULL)
    {
        printf("\nThe text is empty.\n");
        return;
    }

    printf("\n--- Current Text ---\n");
    struct Node* temp = head;
    int line_num = 1;

    while (temp != NULL)
    {
        printf("%d. %s", line_num++, temp->line);
        temp = temp->next;
    }

    printf("-------------------\n");
}

void display_reverse(struct Node* current)
{
    if (current == NULL)
        return;

    display_reverse(current->next);
    printf("%s", current->line);
}

void reverse_list()
{
    if (head == NULL || head->next == NULL)
    {
        printf("List is empty or has only one line. Cannot reverse.\n");
        return;
    }

    struct Node *prevNode = NULL, *currentNode = head, *nextNode = NULL;

    while (currentNode != NULL)
    {
        nextNode = currentNode->next;
        currentNode->next = prevNode;
        prevNode = currentNode;
        currentNode = nextNode;
    }

    head = prevNode;
    printf("The entire text has been reversed.\n");
}

int count_nodes()
{
    int count = 0;
    struct Node* temp = head;

    while (temp != NULL)
    {
        count++;
        temp = temp->next;
    }

    return count;
}
