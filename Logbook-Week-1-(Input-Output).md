1 

Within the Main.java file, add a line of code within the main method that will output the text "Hello
World!" to the screen. Compile and execute the program to check that it works as required.

<img width="616" alt="Screenshot 2025-01-28 at 15 09 30" src="https://github.com/user-attachments/assets/ce3ca40d-4a1c-4f8e-8da4-347f528f427e" />

Result

<img width="542" alt="Screenshot 2025-01-28 at 15 09 41" src="https://github.com/user-attachments/assets/931eedb6-6f66-4a4d-b00a-e5b9a358568e" />

2

Now amend Main.java to enable the program to enter a user's name and store in a variable.
Change the output of "Hello World!" so that the program outputs a personal greeting to the name
entered (for example "Hello Simon!").

<img width="946" alt="Screenshot 2025-01-28 at 15 09 54" src="https://github.com/user-attachments/assets/c1ae974b-bed5-4afe-985e-f46790f1b9fd" />

Result

<img width="682" alt="Screenshot 2025-01-28 at 15 10 02" src="https://github.com/user-attachments/assets/5e5eb827-9c99-4119-8a21-711838036bad" />

3

Design a program that asks the user to enter values for the length and height of a rectangle and
then outputs the perimeter and area of the rectangle to the screen.

<img width="847" alt="Screenshot 2025-01-28 at 15 10 12" src="https://github.com/user-attachments/assets/2fe5a077-45f1-4127-9984-022465c76e43" />

Result

<img width="468" alt="Screenshot 2025-01-28 at 15 13 07" src="https://github.com/user-attachments/assets/3dbf196f-d1d9-4aed-9c73-9396fcd3fc58" />

4

Write a program that calculates and displays the average of two numbers entered. Check this
program works for whole and decimal values.

<img width="773" alt="Screenshot 2025-01-28 at 15 15 25" src="https://github.com/user-attachments/assets/c7ba29ef-9432-4de1-9169-9f2f2888006e" />

Result

<img width="338" alt="Screenshot 2025-01-28 at 15 15 32" src="https://github.com/user-attachments/assets/eb8fbc51-96d3-424b-bd66-faf1793fa9f2" />

5

Write a program that allows the user to enter two integer values. The program should then output
the original order they were entered, then output the values in reverse order (swapped).

<img width="562" alt="Screenshot 2025-02-03 at 09 07 37" src="https://github.com/user-attachments/assets/8effc486-c83f-4f1e-89dc-3b7d90204e06" />

Result

<img width="562" alt="Screenshot 2025-02-03 at 09 07 37" src="https://github.com/user-attachments/assets/f93a4eaa-bf13-40b1-aa40-300a1cbdf57b" />

6

Design a program that allows a user to type in their age. The program should then work out which
year they were born and output this to the screen.

<img width="716" alt="Screenshot 2025-02-03 at 10 21 54" src="https://github.com/user-attachments/assets/843025e7-e8b5-45c9-90f5-17d4b7e74e6a" />

Result

7

Now modify your solution to question 6, and instead ask the user to type in their date of birth. The
program should then calculate how many days old they are (from today's date). Consider how you
will store the components of the users date of birth (DOB) - which consists of day, month and year.

<img width="1041" alt="Screenshot 2025-02-03 at 09 14 36" src="https://github.com/user-attachments/assets/289370a2-7f42-4cb8-9477-44b38b487ccf" />

Result

8

Write a program that will convert the number of feet entered to miles. Note: there are 5280 feet to
1 mile.

<img width="793" alt="Screenshot 2025-02-03 at 10 30 51" src="https://github.com/user-attachments/assets/3194cb00-71c6-42ef-9488-0fece6b630d8" />

Result

<img width="308" alt="Screenshot 2025-02-03 at 10 31 34" src="https://github.com/user-attachments/assets/aa8ac279-c779-4ab4-8f84-f2148aae6e81" />

9

Write a program that will calculate how much interest will be paid on money invested in a savings
account. The fixed interest rate is 1%. The user should enter the deposit amount and the program
should display how much money the user will have after the interest is paid at the end of the year.

<img width="1297" alt="Screenshot 2025-02-03 at 11 50 55" src="https://github.com/user-attachments/assets/dee65471-705f-40ee-a690-235b7d46d0a5" />

Result

<img width="783" alt="Screenshot 2025-02-03 at 11 52 36" src="https://github.com/user-attachments/assets/af2e8bac-6d45-44de-ac63-d31fb98ed132" />



**Code**

package Logbook.Week1;

import java.util.Scanner; // Import Scanner to take user input
import java.time.Year; // Import Year to get the current year

public class Main {
    public static void main(String[] args) {
        // Print "Hello World!" (Original Code)
        System.out.println("Hello World!");

        // Create a Scanner to get user input
        Scanner scanner = new Scanner(System.in);

        // Ask the user for their name
        System.out.print("Enter your name: ");
        String name = scanner.nextLine(); // Store the name in a variable

        // Print a personalized greeting
        System.out.println("Hello " + name + "!");

        double length, height;

        // Get length from user
        System.out.print("Enter the length of the rectangle: ");
        length = scanner.nextDouble();

        // Get height from user
        System.out.print("Enter the height of the rectangle: ");
        height = scanner.nextDouble();

        // Calculate perimeter and area
        double perimeter = 2 * (length + height);
        double area = length * height;

        // Display results
        System.out.println("\nRectangle Calculations:");
        System.out.println("Perimeter: " + perimeter);
        System.out.println("Area: " + area);

        // Declare variables
        double number1, number2, average;

        // Get first number
        System.out.print("Enter the first number: ");
        number1 = scanner.nextDouble();

        // Get second number
        System.out.print("Enter the second number: ");
        number2 = scanner.nextDouble();

        // Calculate average
        average = (number1 + number2) / 2;

        // Display result with 2 decimal places
        System.out.printf("\nThe average of %.2f and %.2f is: %.2f%n",
                number1, number2, average);

        // Declare variables for the two numbers
        int firstNumber, secondNumber;

        // Get first number
        System.out.print("Enter the first number: ");
        firstNumber = scanner.nextInt();

        // Get second number
        System.out.print("Enter the second number: ");
        secondNumber = scanner.nextInt();

        // Display original order
        System.out.println("\nOriginal Order:");
        System.out.println("First number: " + firstNumber);
        System.out.println("Second number: " + secondNumber);

        // Display reversed order
        System.out.println("\nReversed Order:");
        System.out.println("First number: " + secondNumber);
        System.out.println("Second number: " + firstNumber);

        //Q6 Birthday
        // Get the current year
        int currentYear = Year.now().getValue();

        // Allow the user to type in their age, calculate, and output their estimated birth year.
        // Declare variable for age
        int age;

        // Get age from user
        System.out.print("Please enter your age: ");
        age = scanner.nextInt();

        // Calculate birth year
        int birthYear = currentYear - age;

        // Display result
        System.out.println("\nBased on your age of " + age + ":");
        System.out.println("You were most likely born in " + birthYear);
        System.out.println("(Note: This is estimately depending on whether you've had your birthday this year)");

        // Q8 Conversion from feet to miles
        final int FEET_PER_MILE = 5280; // Define feet per mile as a constant

        // Ask the user for the number of feet
        System.out.print("Enter the number of feet: ");
        double feet = scanner.nextDouble();

        // Convert feet to miles
        double miles = feet / FEET_PER_MILE;

        // Display the result
        System.out.printf("\n%.2f feet is equal to %.4f miles.%n", feet, miles);

        // Q9 Interest Calculation
        final double INTEREST_RATE = 0.01; // 1% interest rate

        // Ask the user for the deposit amount
        System.out.print("Enter the deposit amount: ");
        double deposit = scanner.nextDouble();

        // Calculate interest and total amount
        double interest = deposit * INTEREST_RATE;
        double totalAmount = deposit + interest;

        // Display the result
        System.out.printf("\nWith a deposit of %.2f, you will earn %.2f in interest. Total amount after one year: %.2f%n", deposit, interest, totalAmount);

        scanner.close(); // Close the scanner to free underlying resources (Good practice)
    }
}



