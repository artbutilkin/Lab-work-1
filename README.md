# Лабораторная работа №1 

## 1. Тема лабораторной работы

Указатели в языке программирования C

## 2. Постановка каждой задачи

### Задача 1 - упражнения с malloc и сложными однострочными выражениями

Инициализировать указатель `double **pointer = NULL`, чтобы он указывал на переменную double со значением 2, используя только функции *alloc и идентификатор pointer.

### Задача 2 - итерация массива с помощью арифметики указателей

Создать одномерный динамический массив double, заполнить с клавиатуры и вывести элементы используя арифметику указателей.

### Задача 3 - динамический 2D массив

Выделить память под двумерный массив двумя способами: классическим и непрерывным.

### Задача 4 - поменять местами два числа через указатели

Написать функцию для обмена значениями двух переменных через указатели.

### Задача 5 - поиск максимального элемента массива

Создать функцию, которая возвращает указатель на максимальный элемент массива.

### Задача 6 - реверс массива через указатели

Реализовать функцию для переворота массива целых чисел с использованием указателей.

### Задача 7 - поиск подстроки в строке через указатели

Найти первое вхождение одной строки в другую с использованием указателей.

### Задача 8 - копирование строки через указатели

Написать функцию копирования строки с использованием указателей.

### Задача 9 - подсчет числа пробелов в строке

Подсчитать количество пробелов в строке с использованием указателей.

### Задача 10 - указатель на функцию: сортировка массива

Реализовать функцию сортировки с указателем на функцию сравнения.

## 3. Математическая модель

### Задача 1

Многоуровневая адресация через указатели: `pointer → ptr2 → ptr1 → variable`

### Задача 2

Доступ к элементам массива через арифметику указателей: `*(arr + i)`

### Задача 3

- **Классический способ**: `arr[i][j] = *(*(arr + i) + j)`
    
- **Непрерывный способ**: `arr[i][j] = *(arr + i*cols + j)`
    

### Задача 6

Реверс массива: `swap(&arr[i], &arr[n-i-1])` для i от 0 до n/2

### Задача 7

Поиск подстроки: сравнение символов `*(str + i)` и `*(substr + j)`

## 4. Список идентификаторов

|Имя переменной|Тип данных|Смысловое обозначение|
|---|---|---|
|`pointer`|`double***`|Многоуровневый указатель|
|`arr`|`double*`|Указатель на массив|
|`matrix`|`int**`|Двумерный массив|
|`swap`|`void function`|Функция обмена|
|`max_element`|`int*`|Указатель на максимум|
|`reverse_array`|`void function`|Функция реверса|
|`strstr_custom`|`char* function`|Поиск подстроки|
|`strcpy_custom`|`void function`|Копирование строки|
|`count_spaces`|`int function`|Подсчет пробелов|
|`compare_func`|`int (*)(...)`|Указатель на функцию|
## 5. Код программы

### Задача 1

```
#include <stdio.h>
#include <stdlib.h>

int main() {
    printf("=== Задача 1 - Многоуровневые указатели ===\n");
    
    double ***pointer = NULL;
    
    // Выделение памяти и инициализация
    pointer = (double***)malloc(sizeof(double**));
    *pointer = (double**)malloc(sizeof(double*));
    **pointer = (double*)malloc(sizeof(double));
    
    // Запись значения 2
    ***pointer = 2.0;
    
    // Вывод значения
    printf("Значение через многоуровневые указатели: %.1f\n", ***pointer);
    
    // Освобождение памяти
    free(**pointer);
    free(*pointer);
    free(pointer);
    
    return 0;
}
```
### Задача 2

```
#include <stdio.h>
#include <stdlib.h>

int main() {
    printf("\n=== Задача 2 - Итерация массива через указатели ===\n");
    
    int n;
    printf("Введите размер массива: ");
    scanf("%d", &n);
    
    double *arr = (double*)malloc(n * sizeof(double));
    
    printf("Введите %d элементов массива:\n", n);
    for (int i = 0; i < n; i++) {
        printf("Элемент %d: ", i + 1);
        scanf("%lf", arr + i);  // Эквивалентно &arr[i]
    }
    
    printf("Элементы массива: ");
    for (int i = 0; i < n; i++) {
        printf("%.2f ", *(arr + i));  // Эквивалентно arr[i]
    }
    printf("\n");
    
    free(arr);
    return 0;
}
```

###Задача 3

```
#include <stdio.h>
#include <stdlib.h>

void print_matrix(int **matrix, int rows, int cols) {
    for (int i = 0; i < rows; i++) {
        for (int j = 0; j < cols; j++) {
            printf("%d ", matrix[i][j]);
        }
        printf("\n");
    }
}

int main() {
    printf("\n=== Задача 3 - Двумерные динамические массивы ===\n");
    
    int rows = 3, cols = 4;
    
    // Способ 1: Классический
    printf("Способ 1 - Классический:\n");
    int **matrix1 = (int**)malloc(rows * sizeof(int*));
    for (int i = 0; i < rows; i++) {
        matrix1[i] = (int*)malloc(cols * sizeof(int));
        for (int j = 0; j < cols; j++) {
            matrix1[i][j] = i * cols + j + 1;
        }
    }
    print_matrix(matrix1, rows, cols);
    
    // Освобождение памяти для способа 1
    for (int i = 0; i < rows; i++) {
        free(matrix1[i]);
    }
    free(matrix1);
    
    // Способ 2: Непрерывный
    printf("\nСпособ 2 - Непрерывный:\n");
    int **matrix2 = (int**)malloc(rows * sizeof(int*));
    int *data = (int*)malloc(rows * cols * sizeof(int));
    
    for (int i = 0; i < rows; i++) {
        matrix2[i] = data + i * cols;
        for (int j = 0; j < cols; j++) {
            matrix2[i][j] = i * cols + j + 1;
        }
    }
    print_matrix(matrix2, rows, cols);
    
    // Освобождение памяти для способа 2
    free(data);
    free(matrix2);
    
    return 0;
}
```

### Задача 4

```
#include <stdio.h>

void swap(int *a, int *b) {
    int temp = *a;
    *a = *b;
    *b = temp;
}

int main() {
    printf("\n=== Задача 4 - Обмен значений через указатели ===\n");
    
    int x = 10, y = 20;
    printf("До обмена: x = %d, y = %d\n", x, y);
    
    swap(&x, &y);
    printf("После обмена: x = %d, y = %d\n", x, y);
    
    return 0;
}
```

### Задача 5

```
#include <stdio.h>

int* find_max(int *arr, int size) {
    int *max_ptr = arr;
    for (int i = 1; i < size; i++) {
        if (*(arr + i) > *max_ptr) {
            max_ptr = arr + i;
        }
    }
    return max_ptr;
}

int main() {
    printf("\n=== Задача 5 - Поиск максимального элемента ===\n");
    
    int arr[] = {3, 7, 2, 9, 1, 8, 5};
    int size = sizeof(arr) / sizeof(arr[0]);
    
    int *max_ptr = find_max(arr, size);
    printf("Максимальный элемент: %d (индекс %ld)\n", *max_ptr, max_ptr - arr);
    
    return 0;
}
```

### Задача 6

```
#include <stdio.h>

void reverse_array(int *arr, int size) {
    int *start = arr;
    int *end = arr + size - 1;
    
    while (start < end) {
        int temp = *start;
        *start = *end;
        *end = temp;
        
        start++;
        end--;
    }
}

void print_array(int *arr, int size) {
    for (int i = 0; i < size; i++) {
        printf("%d ", *(arr + i));
    }
    printf("\n");
}

int main() {
    printf("\n=== Задача 6 - Реверс массива ===\n");
    
    int arr[] = {1, 2, 3, 4, 5, 6};
    int size = sizeof(arr) / sizeof(arr[0]);
    
    printf("Исходный массив: ");
    print_array(arr, size);
    
    reverse_array(arr, size);
    
    printf("Перевернутый массив: ");
    print_array(arr, size);
    
    return 0;
}
```

### Задача 7

```
#include <stdio.h>

char* strstr_custom(char *str, char *substr) {
    char *str_ptr, *sub_ptr, *start;
    
    for (start = str; *start != '\0'; start++) {
        str_ptr = start;
        sub_ptr = substr;
        
        while (*sub_ptr != '\0' && *str_ptr == *sub_ptr) {
            str_ptr++;
            sub_ptr++;
        }
        
        if (*sub_ptr == '\0') {
            return start;
        }
    }
    
    return NULL;
}

int main() {
    printf("\n=== Задача 7 - Поиск подстроки ===\n");
    
    char str[] = "Hello, World! Programming in C";
    char substr[] = "World";
    
    char *result = strstr_custom(str, substr);
    
    if (result != NULL) {
        printf("Подстрока '%s' найдена в позиции: %ld\n", substr, result - str);
        printf("Остаток строки: %s\n", result);
    } else {
        printf("Подстрока '%s' не найдена\n", substr);
    }
    
    return 0;
}
```

### Задача 8

```
#include <stdio.h>

void strcpy_custom(char *dest, char *src) {
    while (*src != '\0') {
        *dest = *src;
        dest++;
        src++;
    }
    *dest = '\0';
}

int main() {
    printf("\n=== Задача 8 - Копирование строки ===\n");
    
    char src[] = "Hello, World!";
    char dest[50];
    
    strcpy_custom(dest, src);
    
    printf("Исходная строка: %s\n", src);
    printf("Скопированная строка: %s\n", dest);
    
    return 0;
}
```

### Задача 9

```
#include <stdio.h>

int count_spaces(char *str) {
    int count = 0;
    while (*str != '\0') {
        if (*str == ' ') {
            count++;
        }
        str++;
    }
    return count;
}

int main() {
    printf("\n=== Задача 9 - Подсчет пробелов ===\n");
    
    char str[] = "This is a test string with spaces";
    
    int spaces = count_spaces(str);
    printf("Строка: \"%s\"\n", str);
    printf("Количество пробелов: %d\n", spaces);
    
    return 0;
}
```

### Задача 10

```
#include <stdio.h>

void swap(int *a, int *b) {
    int temp = *a;
    *a = *b;
    *b = temp;
}

// Функции сравнения
int ascending(int a, int b) {
    return a > b;
}

int descending(int a, int b) {
    return a < b;
}

void bubble_sort(int *arr, int size, int (*compare)(int, int)) {
    for (int i = 0; i < size - 1; i++) {
        for (int j = 0; j < size - i - 1; j++) {
            if (compare(*(arr + j), *(arr + j + 1))) {
                swap(arr + j, arr + j + 1);
            }
        }
    }
}

void print_array(int *arr, int size) {
    for (int i = 0; i < size; i++) {
        printf("%d ", *(arr + i));
    }
    printf("\n");
}

int main() {
    printf("\n=== Задача 10 - Сортировка с указателем на функцию ===\n");
    
    int arr[] = {64, 34, 25, 12, 22, 11, 90};
    int size = sizeof(arr) / sizeof(arr[0]);
    
    printf("Исходный массив: ");
    print_array(arr, size);
    
    // Сортировка по возрастанию
    bubble_sort(arr, size, ascending);
    printf("По возрастанию: ");
    print_array(arr, size);
    
    // Сортировка по убыванию
    bubble_sort(arr, size, descending);
    printf("По убыванию: ");
    print_array(arr, size);
    
    return 0;
}
```

## 6. Результаты выполненной работы

![](https://github.com/artbutilkin/Lab-work-1/blob/main/Pasted%20image%2020251001105443.png)
![](https://github.com/artbutilkin/Lab-work-1/blob/main/Pasted%20image%2020251001105659.png)
![](https://github.com/artbutilkin/Lab-work-1/blob/main/Pasted%20image%2020251001105702.png)
## 7. Данные о студенте.

Сибель Максим, 1 курс, ПОО
