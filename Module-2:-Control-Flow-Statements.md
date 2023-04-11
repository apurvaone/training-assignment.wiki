Control flow statements in Java are used to control the order in which statements are executed in a program. There are several types of control flow statements in Java, including the _**for loop,**_ _**enhanced for loop**_, _**while loop**_, _**do loop**_, _**switch statement**_, _**continue**_ and _**break**_ statements, and labeled and unlabeled statements.



## For Loop
The `for` loop is used to execute a block of code repeatedly for a specified number of times. The loop consists of three parts: _**initialization**_, _**condition**_, and _**update**_. The initialization statement is executed only once at the beginning of the loop. The condition is checked before each iteration of the loop. The update statement is executed after each iteration of the loop.

Example:

```java
for (int i = 0; i < 10; i++) {
    System.out.println(i);
}
```

## Enhanced For Loop

The enhanced `for` loop (also known as the `for-each` loop) is used to iterate over an array or a collection. The loop automatically iterates through each element of the array or collection.

Example:

```java
int[] arr = {1, 2, 3, 4, 5};
for (int num : arr) {
    System.out.println(num);
}
```
## While Loop

The `while` loop is used to execute a block of code repeatedly as long as a condition is true. The condition is checked before each iteration of the loop.

Example:
```java
int i = 0;
while (i < 10) {
    System.out.println(i);
    i++;
}
```

## Do Loop
The `do` loop is used to execute a block of code repeatedly as long as a condition is true. The condition is checked after each iteration of the loop in while statement.

Example:
```java
int i = 0;
do {
    System.out.println(i);
    i++;
} while (i < 10);
```

## Switch Statement
The `switch` statement is used to execute different blocks of code based on the value of a variable or an expression. The switch statement compares the value of the variable or expression to a list of possible values and executes the block of code associated with the matching value.

Example:
```java
int day = 3;
switch (day) {
    case 1:
        System.out.println("Monday");
        break;
    case 2:
        System.out.println("Tuesday");
        break;
    case 3:
        System.out.println("Wednesday");
        break;
    default:
        System.out.println("Invalid day");
        break;
}
```

## Continue and Break Statements
The **`continue`** statement is used to skip the current iteration of a loop and continue with the next iteration. The **break** statement is used to exit a loop prematurely.

Example:
```java
for (int i = 0; i < 10; i++) {
    if (i == 5) {
        continue;
    }
    if (i == 8) {
        break;
    }
    System.out.println(i);
}
```

## Labeled and Unlabeled Statements

* **Labeled** statements are used to `label` a block of code, such as a loop or a switch statement. The label is used with the break and continue statements to specify which block of code to exit or continue with. Unlabeled statements are not associated with a label.

* **Labeled** statements can be useful when there are nested loops or when you want to break out of a specific loop from within an inner loop. However, they can also make the code more complex and harder to read. It is generally recommended to use labeled statements sparingly and only when necessary.

Example:

```java
outer:
for (int i = 0; i < 10; i++) {
    inner:
    for (int j = 0; j < 10; j++) {
        if (i == 5 && j == 5) {
            break outer;
        }
        if (i == 3 && j == 3) {
            continue;}
       }
```

![untitled-drawing](https://user-images.githubusercontent.com/57245377/231048737-4218c549-964b-4bfe-ba01-6f6b8e96eee4.jpg)


