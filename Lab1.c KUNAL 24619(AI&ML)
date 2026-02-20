#include <stdio.h>
#include <stdlib.h>
#include <unistd.h>
#include <sys/types.h>
#include <sys/wait.h>
#include <time.h>

#define NOT_FOUND 255

int main(void) {
    int arr[30], key1, key2, status;
    pid_t p1, p2;

    srand((unsigned)time(NULL));
    printf("Array Elements:\n");
    for (int i = 0; i < 30; i++) {
        arr[i] = rand() % 50 + 1;
        printf("%2d ", arr[i]);
        if (i == 14) printf("| ");  
    }
    printf("\n\n");

    printf("Enter Key 1 to search in 1st half: ");
    if (scanf("%d", &key1) != 1) return 1;
    printf("Enter Key 2 to search in 2nd half: ");
    if (scanf("%d", &key2) != 1) return 1;

    p1 = fork();
    if (p1 < 0) {
        perror("fork");
        return 1;
    }

    if (p1 == 0) { 
        int found_index = NOT_FOUND;
        for (int i = 0; i < 15; i++) {
            if (arr[i] == key1) { found_index = i; break; }
        }
        _exit(found_index);
    }

    if (waitpid(p1, &status, 0) == -1) { perror("waitpid"); return 1; }
    int res1 = WIFEXITED(status) ? WEXITSTATUS(status) : NOT_FOUND;
    if (res1 == NOT_FOUND)
        printf("Child 1: Key %d not found in the first half.\n", key1);
    else
        printf("Child 1: Key %d found at index %d.\n", key1, res1);

    p2 = fork();
    if (p2 < 0) {
        perror("fork");
        return 1;
    }

    if (p2 == 0) { 
        int found_index = NOT_FOUND;
        for (int i = 15; i < 30; i++) {
            if (arr[i] == key2) { found_index = i; break; }
        }
        _exit(found_index);
    }

    if (waitpid(p2, &status, 0) == -1) { perror("waitpid"); return 1; }
    int res2 = WIFEXITED(status) ? WEXITSTATUS(status) : NOT_FOUND;
    if (res2 == NOT_FOUND)
        printf("Child 2: Key %d not found in the second half.\n", key2);
    else
        printf("Child 2: Key %d found at index %d.\n", key2, res2);

    return 0;
}
