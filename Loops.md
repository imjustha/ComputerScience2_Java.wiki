## 7.2 While loops

```Java
while (expression) { // Loop expression
    // Loop body: Executes if expression evaluated to true 
    // After body, execution jumps back to the "while"
}
// Statements that execute after the expression evaluates to false
```

### Basic while loop example

Ex) While loop example: Celsius to Fahrenheit.
```Java
import java.util.Scanner;

public class ConvertCtoF {
   public static void main(String [] args) {
      Scanner scnr = new Scanner(System.in);
      double celsiusValue;
      double fahrenheitValue;
      char userChar;

      celsiusValue = 0.0;
      userChar = 'y';

      while (userChar == 'y') {
         fahrenheitValue = (celsiusValue * 9.0 / 5.0) + 32.0;

         System.out.print(celsiusValue + " C is ");
         System.out.println(fahrenheitValue + " F"); 

         System.out.print("Type y to continue, any other to quit: ");
         userChar = scnr.next().charAt(0);

         celsiusValue = celsiusValue + 5;
         System.out.println("");
      }
   
      System.out.println("Goodbye.");
   }
}
```
```
0.0 C is 32.0 F
Type y to continue, any other to quit: y

5.0 C is 41.0 F
Type y to continue, any other to quit: y

10.0 C is 50.0 F
Type y to continue, any other to quit: y

15.0 C is 59.0 F
Type y to continue, any other to quit: y

20.0 C is 68.0 F
Type y to continue, any other to quit: y

25.0 C is 77.0 F
Type y to continue, any other to quit: y

30.0 C is 86.0 F
Type y to continue, any other to quit: y

35.0 C is 95.0 F
Type y to continue, any other to quit: y

40.0 C is 104.0 F
Type y to continue, any other to quit: q

Goodbye.
```

### Example: Ancestors

Ex) While loop example: Ancestors printing program.
```Java
import java.util.Scanner;

public class AncestorsPrinter {
   public static void main(String[] args) {
      Scanner scnr = new Scanner(System.in);
      final int YEARS_PER_GEN = 20; // Approx. years per generation
      int userYear;                 // User input
      int consYear;                 // Year being considered
      int numAnc;                   // Approx. ancestors in considered year

      consYear = 2020;
      numAnc = 2;

      System.out.print("Enter a past year (neg. for B.C.): ");
      userYear = scnr.nextInt();

      while (consYear >= userYear) {
         System.out.println("Ancestors in " + consYear + ": " + numAnc);

         numAnc = 2 * numAnc;                 // Each ancestor had two parents
         consYear = consYear - YEARS_PER_GEN; // Go back 1 generation
      }
   }
}
```
```
Enter a past year (neg. for B.C.): 1900
Ancestors in 2020: 2
Ancestors in 2000: 4
Ancestors in 1980: 8
Ancestors in 1960: 16
Ancestors in 1940: 32
Ancestors in 1920: 64
Ancestors in 1900: 128

...

Enter a past year (neg. for B.C.): 1600
Ancestors in 2020: 2
Ancestors in 2000: 4
Ancestors in 1980: 8
Ancestors in 1960: 16
Ancestors in 1940: 32
Ancestors in 1920: 64
Ancestors in 1900: 128
Ancestors in 1880: 256
Ancestors in 1860: 512
Ancestors in 1840: 1024
Ancestors in 1820: 2048
Ancestors in 1800: 4096
Ancestors in 1780: 8192
Ancestors in 1760: 16384
Ancestors in 1740: 32768
Ancestors in 1720: 65536
Ancestors in 1700: 131072
Ancestors in 1680: 262144
Ancestors in 1660: 524288
Ancestors in 1640: 1048576
Ancestors in 1620: 2097152
Ancestors in 1600: 4194304
```

## 7.3 More while examples

### Example: GCD

Ex) While loop example: GCD (greatest common divisor) program.
```Java
import java.util.Scanner;

// Output GCD of user-input numA and numB

public class GCDCalc {
   public static void main(String[] args) {
      Scanner scnr = new Scanner(System.in);
      int numA;  // User input
      int numB;  // User input

      System.out.print("Enter first positive integer: ");
      numA = scnr.nextInt();

      System.out.print("Enter second positive integer: ");
      numB = scnr.nextInt();

      while (numA != numB) { // Euclid's algorithm
         if (numB > numA) {
            numB = numB - numA;
         }
         else {
            numA = numA - numB;
         }
      }

      System.out.println("GCD is: " + numA);
   }
}
```
```
Enter first positive integer: 9
Enter second positive integer: 7
GCD is: 1

...

Enter first positive integer: 15
Enter second positive integer: 10
GCD is: 5

...

Enter first positive integer: 99
Enter second positive integer: 33
GCD is: 33

...

Enter first positive integer: 500
Enter second positive integer: 500
GCD is: 500
```

### Example: Conversation

Ex) While loop example: Conversation program.
```Java
import java.util.Scanner;

/* Program that has a conversation with the user. 
   Uses a if-else statements and a random number (sort of) 
   to mix up the program's responses. */

public class Conversation {

   public static void main(String[] args) {
      Scanner scnr = new Scanner(System.in);
      int randNum;       // Random number 0 to 3
      String userText;      // User input

      System.out.println("Tell me something about yourself.");
      System.out.println("You can type \"Goodbye\" at anytime to quit.\n");
      System.out.println();
      System.out.print("> ");

      userText = scnr.nextLine();

      while (!userText.equals("Goodbye")) {
         randNum = userText.length() % 4; // "Random" num. %4 ensures 0-3
         System.out.println();

         if (randNum == 0) {
            System.out.println("Please explain further.");
         }
         else if (randNum == 1) {
            System.out.println("Why do you say: \"" + userText + "\"?");
         }
         else if (randNum == 2) {
            System.out.println("I don't think that's right.");
         }
         else if (randNum == 3) {
            System.out.println("What else can you share?");
         }
         else {
            System.out.println("Uh-oh, something went wrong. Try again.");
         }
         System.out.println();
                   System.out.print("> ");
         userText = scnr.nextLine();
      }
      System.out.println();

      System.out.println("It was nice talking with you. Goodbye.");
   }
}
```
```
Tell me something about yourself.
You can type "Goodbye" at anytime to quit.


> I'm 26 years old.

Why do you say: "I'm 26 years old."?

> Well, I was born 26 years ago.

I don't think that's right.

> I am sure it is correct.

Please explain further.

> Goodbye
It was nice talking with you. Goodbye.
```

### Example: Getting input until a sentinel is seen

Ex) Computing average of a list with a sentinel.
```Java
import java.util.Scanner;

// Outputs average of list of positive integers
// List ends with 0 (sentinel)
// Ex: 10 1 6 3 0  yields (10 + 1 + 6 + 3) / 4, or 5

public class ListAverage {
   public static void main(String [] args) {
      Scanner scnr = new Scanner(System.in);
      int currValue;
      int valuesSum;
      int numValues;
      
      valuesSum = 0;
      numValues = 0;
      
      currValue = scnr.nextInt();
      
      while (currValue > 0) { // Get values until 0 (or less)
         valuesSum = valuesSum + currValue;
         numValues = numValues + 1;
         currValue = scnr.nextInt();
      }

      System.out.println("Average: " + (valuesSum / numValues));
   }
}
```
```
10 1 6 3 0
Average: 5

...

90 70 30 10 99 1 0
Average: 50
```

## 7.4 For loops

### Basics

```Java
for (initialExpression; conditionExpression; updateExpression) {
  // Loop body
}
// Statements after the loop
```

The statement i = i + 1 is so common that the language supports the shorthand **++i**, with ++ known as the increment operator. (Likewise, -- is the decrement operator, --i means i = i - 1). As such, a standard way to loop N times is shown below.

Ex)
```Java
int i;
...
for (i = 0; i < N; ++i) {
   ...
}
```

Note: Actually two increment operators exist: ++i (pre-increment) and i++ (post-increment). ++i increments before evaluating to a value, while i++ increments after. Ex: If i is 5, outputting ++i outputs 6, while outputting i++ outputs 5 (and then i becomes 6). This material primarily uses ++i for simplicity and safety, although many programmers use i++, especially in for loops.

### Example: Savings with interest
```Java
import java.util.Scanner;

public class SavingsInterestCalc {
   public static void main(String[] args) {
      Scanner scnr = new Scanner(System.in);
      double initialSavings;  // User-entered initial savings
      double interestRate;    // Interest rate
      double currSavings;     // Current savings with interest
      int i;                  // Loop variable

      System.out.print("Enter initial savings: ");
      initialSavings = scnr.nextDouble();

      System.out.print("Enter interest rate: ");
      interestRate = scnr.nextDouble();

      System.out.println("\nAnnual savings for 10 years: ");

      currSavings = initialSavings;
      for (i = 0; i < 10; ++i) {
         System.out.println("$" + currSavings);
         currSavings = currSavings + (currSavings * interestRate);
      }
   }
}
```
```
Enter initial savings: 10000
Enter interest rate: 0.05

Annual savings for 10 years: 
$10000.0
$10500.0
$11025.0
$11576.25
$12155.0625
$12762.815625
$13400.95640625
$14071.0042265625
$14774.554437890625
$15513.282159785156
```

### Example: Computing the average of a list of input values

Ex)Computing an average, with first value indicating list size
```Java
import java.util.Scanner;

public class ListAverage {
   public static void main(String [] args) {
      Scanner scnr = new Scanner(System.in);
      int currValue;
      int valuesSum;
      int numValues;
      int i;
      
      numValues = scnr.nextInt(); // Gets number of values in list
      
      valuesSum = 0;
      
      for (i = 0; i < numValues; ++i) {
         currValue = scnr.nextInt(); // Gets next value in list
         valuesSum += currValue;
      }
      
      System.out.println("Average: " + (valuesSum / numValues));
   }
}
```
```
4 10 1 6 3
Average: 5

...

5 -75 -50 30 60 80
Average: 9
```

### Choosing among for and while loops

| for | Number of iterations is computable before the loop, like iterating N times. |
|-----|-----------------------------------------------------------------------------------------------------------|
| while | Number of iterations is not (easily) computable before the loop, like iterating until the input is 'q'. |

## 7.5 More for loop examples

### Example: Finding the max

Ex) Finding the max in a list.
```Java
import java.util.Scanner;

// Outputs max of list of integers
// First value indicates list size
// Ex: 4 -1 9 0 3  yields 9

public class ListMax {
   public static void main(String [] args) {
      Scanner scnr = new Scanner(System.in);
      int maxSoFar = 0;
      int currValue;
      int numValues;
      int i;

      numValues = scnr.nextInt();

      for (i = 0; i < numValues; ++i) {
         currValue = scnr.nextInt();

         if (i == 0) { // First iteration
            maxSoFar = currValue;
         }
         else if (currValue > maxSoFar) {
            maxSoFar = currValue;
         }
      }

      if (numValues > 0) {
         System.out.println("Max: " + maxSoFar);
      }
   }
}
```
```
4 -1 9 0 3
Max: 9

...

5 -15 -90 -2 -60 -30
Max: -2
```

### Beyond iterating N times

Ex) Outputting multiples of 5 from 10 to 50
```Java
// Outputs 10 15 20 25 30 35 40 45 50

public class MultiplesOfFive {
   public static void main(String [] args) {
      int i;

      for (i = 10; i <= 50; i = i + 5) {
         System.out.print(i + " ");
      }

      System.out.println("");
   }
}
```
```
10 15 20 25 30 35 40 45 50
```

### Example: Outputting a table of temperatures

Ex) Auto-generate a data table: Celsius to Fahrenheit.
```Java
public class OutputTable {
   public static void main(String [] args) {
      int currC;
      double equivalentF;
      
      for (currC = -10; currC <= 40; currC += 5) {
         equivalentF = (currC * 9.0 / 5.0) + 32.0;
         
         System.out.print(currC + " C is ");
         System.out.println(equivalentF + " F");
      }
   }
}
```
```
-10 C is 14.0 F
-5 C is 23.0 F
0 C is 32.0 F
5 C is 41.0 F
10 C is 50.0 F
15 C is 59.0 F
20 C is 68.0 F
25 C is 77.0 F
30 C is 86.0 F
35 C is 95.0 F
40 C is 104.0 F
```

### Loop style issues

- Starting with 0
  - Programmers in C, C++, Java, and other languages have generally standardized on looping N times by starting with i = 0 and checking for i < N, rather than by using i = 1 and i <= N. One reason is due to other constructs (arrays / vectors), often used with loops, start with 0. Another is simply that a choice was made.

- The ++ operators
  - The ++ operator can appear as ++i (prefix form) or as i++ (postfix form). ++i increments i first and then evaluates the result, while i++ evaluates the result first and then increments i. The distinction is relevant in a statement like x = ++i vs. x = i++; if i is 5, the first yields x = 6, the second x = 5.

  - Some consider ++i safer for beginners in case they type i = ++i, which typically works as expected (whereas i = i++ does not), so this material uses ++i throughout. The -- operator also has prefix and postfix versions. Incidentally, the C++ programming language gets its name from the ++ operator, suggesting C++ is an increment or improvement over its C language predecessor.

- In-loop declaration of i
  - Variables can be declared throughout code, so many programmers use: for (int i = 0; i < N; ++i). But, the teaching experience of this material's authors suggests such declarations may confuse learners who may declare variables within loops, repeatedly re-declaring variables, etc. This material avoids the in-loop declaration approach. The authors hope to make the learning less error-prone, and have confidence that programmers can easily pick up on the common in-loop declaration approach later.

### Common errors / good practice

Ex) Common error: loop variable updated twice
```Java
// Loop variable updated twice per iteration
for (i = 0; i < 5; ++i) {
   // Loop body
   ++i; // Oops
}
```

Ex) Avoid these for loop variations.
```Java
// initialExpression not related to counting iterations; move r = rand() before loop
for (i = 0, r = rand(); i < 5; ++i) {
   // Loop body 
}

// updateExpression not related to counting iterations; move r = r + 2 into loop body
for (i = 0; i < 5; ++i, r = r + 2) {
   // Loop body 
}
```

## 7.6 Nested loops

Ex) Nested loops example: Two-letter domain name printing program
```Java
import java.util.Scanner;

public class DomainNamePrinter {

   public static void main(String[] args) {
      char letter1;
      char letter2;

      System.out.println("Two-letter domain names:");

      letter1 = 'a';
      while (letter1 <= 'z') {
         letter2 = 'a';
         while (letter2 <= 'z') {
            System.out.println("" + letter1 + "" + letter2 + ".com");
            ++letter2;
         }
         ++letter1;
      }
   }
}
```
```
Two-letter domain names:
aa.com
ab.com
ac.com
ad.com
ae.com
af.com
ag.com
ah.com
ai.com
aj.com
ak.com
al.com
am.com
an.com
ao.com
ap.com
aq.com
ar.com
as.com
at.com
au.com
av.com
aw.com
ax.com
ay.com
az.com
ba.com
bb.com
bc.com
bd.com
be.com

...

zw.com
zx.com
zy.com
zz.com
```

Ex) Nested loop example: Histogram.
```Java
import java.util.Scanner;

public class IntHistogram {
   public static void main(String[] args) {
      Scanner scnr = new Scanner(System.in);
      int numAsterisk;  // Number of asterisks to print
      int i;            // Loop counter

      numAsterisk = 0;

      while (numAsterisk >= 0) {
         System.out.print("Enter an integer (negative to quit): ");
         numAsterisk = scnr.nextInt();

         if (numAsterisk >= 0) {
            System.out.println("Depicted graphically:");
            for (i = 1; i <= numAsterisk; ++i) {
               System.out.print("*");
            }
            System.out.println("\n");
         }
      }

      System.out.println("Goodbye.");
   }
}
```
```
Enter an integer (negative to quit): 9
Depicted graphically:
*********

Enter an integer (negative to quit): 23
Depicted graphically:
***********************

Enter an integer (negative to quit): 35
Depicted graphically:
***********************************

Enter an integer (negative to quit): -1
Goodbye.
```

## 7.7 Developing programs incrementally

Ex) Incremental program development.
```Java
import java.util.Scanner;

public class PhoneNumberDecoder {
   public static void main(String[] args) {
      Scanner scnr = new Scanner(System.in);
      String phoneStr;   // User input: Phone number string
      int i;             // Current index in phone number string

      System.out.print("Enter number: ");
      phoneStr = scnr.next();

      for (i = 0; i < phoneStr.length(); ++i) { // For each element
         System.out.println("Element " + i + " is: " + phoneStr.charAt(i));
      }
   }
}
```
```
Enter number: 1-555-HOLIDAY
Element 0 is: 1
Element 1 is: -
Element 2 is: 5
Element 3 is: 5
Element 4 is: 5
Element 5 is: -
Element 6 is: H
Element 7 is: O
Element 8 is: L
Element 9 is: I
Element 10 is: D
Element 11 is: A
Element 12 is: Y
```
Ex2) Second version echoes numbers, and has FIXME comment.
```Java
import java.util.Scanner;

public class PhoneNumberDecoder {
   public static void main(String[] args) {
      Scanner scnr = new Scanner(System.in);
      String phoneStr;   // User input: Phone number string
      int i;             // Current index in phone number string
      char currChar;     // Current char in phone number string

      System.out.print("Enter phone number: ");
      phoneStr = scnr.next();

      System.out.print("Numbers only: ");

      for (i = 0; i < phoneStr.length(); ++i) { // For each element
         currChar = phoneStr.charAt(i);
         if ((currChar >= '0') && (currChar <= '9')) {
            System.out.print(currChar); // Print character as is
         }
         // FIXME: Add else-if branches for letters and hyphen
         else {
            System.out.print('?');
         }
      }
      
      System.out.println("");
   }
}
```
```
Enter phone number: 1-555-HOLIDAY
Numbers only: 1?555????????
```

Ex3) Third version echoes hyphens too, and handles first three letters.
```Java
import java.util.Scanner;

public class PhoneNumberDecoder {
   public static void main(String[] args) {
      Scanner scnr = new Scanner(System.in);
      String phoneStr;   // User input: Phone number string
      int i;             // Current index in phone number string
      char currChar;     // Current char in phone number string

      System.out.print("Enter phone number: ");
      phoneStr = scnr.next();

      System.out.print("Numbers only: ");

      for (i = 0; i < phoneStr.length(); ++i) { // For each element
         currChar = phoneStr.charAt(i);
         if (((currChar >= '0') && (currChar <= '9')) || (currChar == '-')) {
            System.out.print(currChar); // Print character as is
         }
         else if (((currChar >= 'a') && (currChar <= 'c'))
                 || ((currChar >= 'A') && (currChar <= 'C'))) {
            System.out.print('2');
         }
         // FIXME: Add remaining else-if branches
         else {
            System.out.print('?');
         }
      }

      System.out.println("");
   }
}
```
```
Enter phone number: 1-555-HOLIDAY
Numbers only: 1-555-?????2?
```

## 7.8 Break and continue

Ex) Break statement: Meal finder program
```Java
import java.util.Scanner;

public class MealSolver {
   public static void main(String[] args) {
      Scanner scnr = new Scanner(System.in);
      final int EMPANADA_COST = 3;
      final int TACO_COST     = 4;

      int userMoney;
      int numTacos;
      int numEmpanadas;
      int mealCost;
      int maxEmpanadas;
      int maxTacos;

      numTacos = 0;
      numEmpanadas = 0;
      mealCost = 0;

      System.out.print("Enter money for meal: ");
      userMoney = scnr.nextInt();

      maxEmpanadas = userMoney / EMPANADA_COST;
      maxTacos = userMoney / TACO_COST;

      for (numTacos = 0; numTacos <= maxTacos; ++numTacos) {
         for (numEmpanadas = 0; numEmpanadas <= maxEmpanadas; ++numEmpanadas) {

            mealCost = (numEmpanadas * EMPANADA_COST) + (numTacos * TACO_COST);

            // Find first meal option that exactly matches user money
            if (mealCost == userMoney) {
               break;
            }
         }

         // If meal option exactly matching user money is found, 
         // break from outer loop as well
         if (mealCost == userMoney) {
            break;
         }
      }

      if (mealCost == userMoney) {
         System.out.println("$" + mealCost + " buys " + numEmpanadas
                 + " empanadas and " + numTacos
                 + " tacos without change.");
      }
      else {
         System.out.println("You cannot buy a meal without having "
                 + "change left over.");
      }
   }
}
```
```
Enter money for meal: 20
$20 buys 4 empanadas and 2 tacos without change.

...

Enter money for meal: 31
$31 buys 9 empanadas and 1 tacos without change.
```

Ex) Continue statement: Meal finder program that ensures items purchased is evenly divisible by the number of diners.
```Java
import java.util.Scanner;

public class MealSolverMultipleDiners {
   public static void main(String[] args) {
      Scanner scnr = new Scanner(System.in);
      final int EMPANADA_COST = 3;
      final int TACO_COST     = 4;

      int userMoney;
      int numTacos;
      int numEmpanadas;
      int mealCost;
      int maxEmpanadas;
      int maxTacos;
      int numOptions;
      int numDiners;

      numTacos = 0;
      numEmpanadas = 0;
      mealCost = 0;
      numOptions = 0;

      System.out.print("Enter money for meal: ");
      userMoney = scnr.nextInt();

      System.out.print("How many people are eating: ");
      numDiners = scnr.nextInt();

      maxEmpanadas = userMoney / EMPANADA_COST;
      maxTacos = userMoney / TACO_COST;

      for (numTacos = 0; numTacos <= maxTacos; ++numTacos) {
         for (numEmpanadas = 0; numEmpanadas <= maxEmpanadas; ++numEmpanadas) {

            // Total items  must be equally divisible by number of diners
            if (((numTacos + numEmpanadas) % numDiners) != 0) {
               continue;
            }

            mealCost = (numEmpanadas * EMPANADA_COST) + (numTacos * TACO_COST);

            if (mealCost == userMoney) {
               System.out.println("$" + mealCost + " buys " + numEmpanadas
                       + " empanadas and " + numTacos
                       + " tacos without change.");
               numOptions = numOptions + 1;
            }
         }
      }

      if (numOptions == 0) {
         System.out.println("You cannot buy a meal without having "
                 + "change left over.");
      }
   }
}
```
```
Enter money for meal: 60
How many people are eating: 3
$60 buys 12 empanadas and 6 tacos without change.
$60 buys 0 empanadas and 15 tacos without change.

...

Enter money for meal: 54
How many people are eating: 2
$54 buys 18 empanadas and 0 tacos without change.
$54 buys 10 empanadas and 6 tacos without change.
$54 buys 2 empanadas and 12 tacos without change.
```

### For loop index

Ex) Index variable declared in a for loop's initialization statement.
```Java
for (int i = 0; i < 5; ++i) {
   x = x + i;
}


x = x + i;  // ERROR
```
equivalent while loop:
```Java
{
   int i = 0;
   while (i < 5) {
      x = x + i;
      ++i;
   }
}
x = x + i;  // ERROR
```

## 7.9 Variable name scope

### Scope of names
