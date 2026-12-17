#include <stdio.h>
#include <stdlib.h>
#include <string.h>

#define SIZE 10

struct part {
    char part_no[20], name[30];
    char model_no[20], desc[50];
    struct part *next[2];
};

typedef struct part *NODE;

NODE table[2][SIZE];

int hash(char key[]) {
    unsigned int h = 0;
    while (*key)
        h = (h * 31 + *key++) % SIZE;
    return h;
}

NODE search(char key[], int type) {
    NODE p = table[type][hash(key)];
    while (p != NULL) {
        if (strcmp(key, type == 0 ? p->part_no : p->model_no) == 0)
            return p;
        p = p->next[type];
    }
    return NULL;
}

void add() {
    NODE p = malloc(sizeof(struct part));
    int i, j;
    if (p == NULL)
        return;

    printf("Enter part number\n");
    scanf("%s", p->part_no);
    if (search(p->part_no, 0) != NULL) {
        printf("Part already exists\n");
        free(p);
        return;
    }

    printf("Enter part name\n");
    scanf(" %[^\n]", p->name);

    printf("Enter model number\n");
    scanf("%s", p->model_no);

    printf("Enter description\n");
    scanf(" %[^\n]", p->desc);

    i = hash(p->part_no);
    j = hash(p->model_no);

    p->next[0] = table[0][i];
    table[0][i] = p;

    p->next[1] = table[1][j];
    table[1][j] = p;

    printf("Part added successfully\n");
}

void display(NODE p) {
    printf("Part Number: %s\n", p->part_no);
    printf("Part Name: %s\n", p->name);
    printf("Model Number: %s\n", p->model_no);
    printf("Description: %s\n", p->desc);
}

void delete(NODE p) {
    NODE *q;
    int i;
    for (i = 0; i < 2; i++) {
        q = &table[i][hash(i == 0 ? p->part_no : p->model_no)];
        while (*q != p)
            q = &(*q)->next[i];
        *q = p->next[i];
    }
    free(p);
    printf("Part removed successfully\n");
}

int main() {
    int ch, type;
    char key[20];
    NODE p;

    do {
        printf("\n1. Add Part\n2. Remove Part");
        printf("\n3. Search and display part\n4. Exit\n");
        printf("Enter choice\n");
        scanf("%d", &ch);

        switch (ch) {
            case 1:
                add();
                break;
            case 2:
            case 3:
                printf("1. Part Number\n2. Model Number\n");
                scanf("%d", &type);
                printf("Enter number\n");
                scanf("%s", key);
                p = search(key, type - 1);
                if (p == NULL)
                    printf("Part not found\n");
                else if (ch == 2)
                    delete(p);
                else
                    display(p);
                break;
            case 4:
                break;
            default:
                printf("Invalid choice\n");
        }
    } while (ch != 4);

    return 0;
}
