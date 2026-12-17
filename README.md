#include <stdio.h>
#include <string.h>
#define MAX 100

struct employee {
    int emp_no;
    char name[30], desig[30], dept[30];
} emp[MAX];

struct index {
    int emp_no, position;
} empindex[MAX];

int n = 0;

int search(int no) {
    int i;
    for (i = 0; i < n; i++)
        if (empindex[i].emp_no == no)
            return i;
    return -1;
}

void display(int p) {
    printf("%d\t%s\t%s\t%s\n", emp[p].emp_no, emp[p].name, emp[p].desig, emp[p].dept);
}

void add() {
    int no;
    if (n == MAX) {
        printf("Record list is full\n");
        return;
    }
    printf("Enter employee number\n");
    scanf("%d", &no);
    if (search(no) != -1) {
        printf("Employee already exists\n");
        return;
    }
    emp[n].emp_no = no;
    printf("Enter name\n");
    scanf(" %[^\n]", emp[n].name);
    printf("Enter designation\n");
    scanf(" %[^\n]", emp[n].desig);
    printf("Enter department\n");
    scanf(" %[^\n]", emp[n].dept);
    empindex[n].emp_no = no;
    empindex[n].position = n;
    n++;
    printf("Employee added successfully\n");
}

void delete(int k) {
    int i, p = empindex[k].position;
    for (i = p; i < n - 1; i++)
        emp[i] = emp[i + 1];
    for (i = k; i < n - 1; i++) {
        empindex[i] = empindex[i + 1];
        empindex[i].position = i;
    }
    n--;
    printf("Employee removed successfully\n");
}

void displaydept() {
    char depart[30];
    int i, found = 0;
    printf("Enter department\n");
    scanf(" %[^\n]", depart);
    for (i = 0; i < n; i++)
        if (strcmp(emp[i].dept, depart) == 0) {
            display(i);
            found = 1;
        }
    if (!found)
        printf("No employees found\n");
}

int main() {
    int ch, no, k, i;
    do {
        printf("\n1.Add Employee\n2.Search Employee");
        printf("\n3.Remove Employee\n4. Display by Department");
        printf("\n5.Display All\n6.Exit\n");
        printf("Enter choice\n");
        scanf("%d", &ch);
        switch (ch) {
            case 1:
                add();
                break;
            case 2:
            case 3:
                printf("Enter employee number\n");
                scanf("%d", &no);
                k = search(no);
                if (k == -1)
                    printf("Employee not found\n");
                else if (ch == 2)
                    display(empindex[k].position);
                else
                    delete(k);
                break;
            case 4:
                displaydept();
                break;
            case 5:
                if (n == 0)
                    printf("No employee records\n");
                for (i = 0; i < n; i++)
                    display(i);
                break;
            case 6:
                break;
            default:
                printf("Invalid choice\n");
        }
    } while (ch != 6);
    return 0;
}









































#include <stdio.h>

#define MAX 10

int graph[MAX][MAX], n;
char city[MAX][20];

void dfs(int v, int visited[]) {
    int i;
    visited[v] = 1;
    for (i = 0; i < n; i++) {
        if (graph[v][i] && !visited[i]) {
            dfs(i, visited);
        }
    }
}

int main() {
    int i, j, r, a, b, s, e, ch;
    int visited[MAX];

    do {
        printf("\n1.Create Graph\n2.Display Graph");
        printf("\n3.Reachable Cities\n4.Check Connection");
        printf("\n5.Exit\nEnter choice\n");
        scanf("%d", &ch);

        switch (ch) {
            case 1:
                printf("Enter number of cities\n");
                scanf("%d", &n);
                printf("Enter city names\n");
                for (i = 0; i < n; i++) {
                    scanf("%s", city[i]);
                }
                for (i = 0; i < n; i++) {
                    for (j = 0; j < n; j++) {
                        graph[i][j] = 0;
                    }
                }
                printf("Enter number of roads\n");
                scanf("%d", &r);
                printf("Enter road using city numbers\n");
                for (i = 0; i < r; i++) {
                    scanf("%d%d", &a, &b);
                    graph[a - 1][b - 1] = 1;
                    graph[b - 1][a - 1] = 1;
                }
                break;

            case 2:
                printf("Adjacency Matrix:\n");
                for (i = 0; i < n; i++) {
                    for (j = 0; j < n; j++) {
                        printf("%d\t", graph[i][j]);
                    }
                    printf("\n");
                }
                break;

            case 3:
                printf("Enter starting city\n");
                scanf("%d", &s);
                for (i = 0; i < n; i++) {
                    visited[i] = 0;
                }
                dfs(s - 1, visited);
                printf("Reachable cities\n");
                for (i = 0; i < n; i++) {
                    if (visited[i] && i != s - 1) {
                        printf("%s\n", city[i]);
                    }
                }
                break;

            case 4:
                printf("Enter two city numbers\n");
                scanf("%d%d", &s, &e);
                for (i = 0; i < n; i++) {
                    visited[i] = 0;
                }
                dfs(s - 1, visited);
                if (visited[e - 1]) {
                    printf("Cities are connected\n");
                } else {
                    printf("Cities are not connected\n");
                }
                break;

            case 5:
                break;

            default:
                printf("Invalid choice\n");
        }
    } while (ch != 5);

    return 0;
}
