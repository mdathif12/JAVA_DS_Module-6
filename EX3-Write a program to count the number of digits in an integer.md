# Ex3 Count the Number of Digits in an Integer

## Date: 22/10/2026 

## AIM:
To write a Java program to count the number of digits in an integer.

## Algorithm
1. Start the program.

2. Read an integer num from the user.

3. Initialize count = 0.

4. If num is 0, set count = 1.

5. Otherwise, repeatedly divide num by 10 and increment count until num becomes 0.

6. Print count and stop.

## Program:

```java
/*
Program to count the number of digits in an integer
Developed by: Shailesh Kumar G
Register Number: 212224220093
*/

import java.util.Scanner;

public class CountDigits {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);

        // Read the number from user
        int num = sc.nextInt();
        int count = 0;

        // Count digits
        if (num == 0) {
            count = 1;
        } else {
            while (num != 0) {
                count++;
                num /= 10;
            }
        }

        System.out.println("Number of digits: " + count);
    }
}
```

## Output:

![Image](3.png)

## Result:
Thus, the Java program to count the number of digits in an integer is implemented successfully.
