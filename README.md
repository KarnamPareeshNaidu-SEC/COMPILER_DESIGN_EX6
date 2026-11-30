# COMPILER_DESIGN_EX6

# DEVELOPED BY:
## NAME: Karnam Pareesh Naidu
## REG>NO: 212225230129
## DATE:30-11-2026

# Intermediate Code to Target Code Generator

## 1. Aim

To write a C program that reads intermediate code from a text file and generates the corresponding target code using assembly-like instructions.

## 2. Description

This program converts three-address intermediate code into target code. It reads arithmetic expressions from a text file, identifies the operators and operands, and generates corresponding target instructions such as MOV, ADD, SUB, MUL and DIV using registers.

## 3. Requirements

- Programming Language: C
- Compiler: GCC (TDM-GCC)
- Platform: Windows
- Editor: Dev-C++ / VS Code / Notepad
- Header Files: stdio.h, stdlib.h, string.h, ctype.h

## 4. C Program

**Filename: pareesh.c**

```c
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <ctype.h>

int main() {
    char line[100], var[10], op1[10], op2[10], res[10], op;
    char filename[50];
    FILE *fp;
    int reg = 0;

    printf("Enter the filename of the intermediate code: ");
    scanf("%s", filename);

    fp = fopen(filename, "r");
    if (fp == NULL) {
        printf("Error: Could not open file.\n");
        return 1;
    }

    printf("\nIntermediate Code:\n\n");

    while (fgets(line, sizeof(line), fp)) {
        printf("\t\t%s", line);
    }

    rewind(fp);

    printf("\n\n\tStatement\t\tTarget Code\n\n");

    while (fgets(line, sizeof(line), fp)) {
        line[strcspn(line, "\n")] = 0;

        if (sscanf(line, "%s = %s %c %s",
                   res, op1, &op, op2) == 4) {

            printf("\t%s\t\tMOV %s, R%d\n",
                   line, op2, reg);

            printf("\t\t\t\t");

            if (op == '+')
                printf("ADD ");
            else if (op == '-')
                printf("SUB ");
            else if (op == '*')
                printf("MUL ");
            else if (op == '/')
                printf("DIV ");
            else
                printf("OP? ");

            printf("%s, R%d\n\n", op1, reg);
            reg++;
        }
    }

    fclose(fp);
    return 0;
}
```

## 5. Input File

Create a text file named **antext.txt** and enter the following intermediate code:

```text
t1 = a + b
t2 = t1 - c
```

## 6. Compilation

Open Command Prompt and navigate to the folder containing the C program.

Compile the program using the following command:

```cmd
gcc pareesh.c -o pareesh
```

## 7. Execution

Execute the compiled program using:

```cmd
pareesh
```

Enter the input filename when prompted:

```text
Enter the filename of the intermediate code: antext.txt
```

## 8. Output
![alt text](An_Output.png)

## 9. Supported Arithmetic Operations

| Operator | Target Instruction |
|---|---|
| + | ADD |
| - | SUB |
| * | MUL |
| / | DIV |

## 10. Working Principle

1. The program accepts the intermediate code filename from the user.
2. It opens the text file using the `fopen()` function.
3. It reads and displays the intermediate code using `fgets()`.
4. The `rewind()` function moves the file pointer back to the beginning.
5. The `sscanf()` function extracts the result, operands and operator.
6. Based on the operator, the program generates the corresponding target instruction.
7. Registers are assigned to each generated statement.
8. Finally, the file is closed using `fclose()`.

## 11. Conclusion

Thus, the C program successfully reads three-address intermediate code from a text file and generates corresponding assembly-like target code for arithmetic operations using registers.