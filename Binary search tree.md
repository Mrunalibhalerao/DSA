
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

struct Node {
    char name[50];
    struct Node *left;
    struct Node *right;
};

struct Node* root = NULL;

struct Node* create_node(char* name) {
    struct Node* newNode = (struct Node*)malloc(sizeof(struct Node));
    strcpy(newNode->name, name);
    newNode->left = NULL;
    newNode->right = NULL;
    return newNode;
}

struct Node* insert(struct Node* node, char* name) {
    if (node == NULL) {
        return create_node(name);
    }
    if (strcmp(name, node->name) < 0) {
        node->left = insert(node->left, name);
    } else if (strcmp(name, node->name) > 0) {
        node->right = insert(node->right, name);
    }
    return node;
}

void inorder(struct Node* node) {
    if (node != NULL) {
        inorder(node->left);
        printf("%s\n", node->name);
        inorder(node->right);
    }
}

void preorder(struct Node* node) {
    if (node != NULL) {
        printf("%s\n", node->name);
        preorder(node->left);
        preorder(node->right);
    }
}

void postorder(struct Node* node) {
    if (node != NULL) {
        postorder(node->left);
        postorder(node->right);
        printf("%s\n", node->name);
    }
}

struct Node* search(struct Node* node, char* name) {
    if (node == NULL || strcmp(node->name, name) == 0) {
        return node;
    }
    if (strcmp(name, node->name) < 0) {
        return search(node->left, name);
    }
    return search(node->right, name);
}

int main() {
    int choice;
    char name[50];
    struct Node* result = NULL;

    while (1) {
        printf("\n--- Main Menu ---\n");
        printf("1. Add Name to Directory\n");
        printf("2. Search for a Name\n");
        printf("3. Display Directory\n");
        printf("4. Exit\n");
        printf("--------------------------------\n");
        printf("Enter your choice: ");
        scanf("%d", &choice);
        while (getchar() != '\n');

        switch (choice) {
            case 1:
                printf("Enter name to add: ");
                fgets(name, sizeof(name), stdin);
                name[strcspn(name, "\n")] = 0;
                root = insert(root, name);
                printf("'%s' has been added to the directory.\n", name);
                break;

            case 2:
                printf("Enter name to search: ");
                fgets(name, sizeof(name), stdin);
                name[strcspn(name, "\n")] = 0;
                result = search(root, name);
                if (result != NULL) {
                    printf("'%s' was found in the directory.\n", name);
                } else {
                    printf("'%s' was not found in the directory.\n", name);
                }
                break;

            case 3:
                printf("\n--- Directory ---\n");
                if (root == NULL) {
                    printf("Directory is empty.\n");
                } else {
                    inorder(root);
                }
                printf("----------------\n");
                break;

            case 4:
                printf("Exiting program.\n");
                exit(0);

            default:
                printf("Invalid choice. Please try again.\n");
        }
    }
    return 0;
}
