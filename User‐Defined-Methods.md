## 8.1 User-defined method basics

### Basics of methods

A method is a named list of statements.
- A method definition consists of the new method's name and a block of statements. Ex: ```public static double calcPizzaArea() { /* block of statements */ }```

- A method call is an invocation of a method's name, causing the method's statements to execute.

### Returning a value from a method

A method may return one value using a return statement. Below, the computeSquare() method is defined to have a return type of int; thus, the method's return statement must have an expression that evaluates to an int.
```Java
public class SquareComputation {

   public static int computeSquare(int numToSquare) {
      return numToSquare * numToSquare;
   }

   public static void main (String [] args) {
      int numSquared;

      numSquared = computeSquare(7);
      System.out.println("7 squared is " + numSquared);
  }
}
```
```
7 is squared is 49
```

### Parameters

A programmer can influence a method's behavior via an input.

- A **parameter** is a method input specified in a method definition. Ex: A pizza area method might have diameter as an input.
- An **argument** is a value provided to a method's parameter during a method call. Ex: A pizza area method might be called as calcPizzaArea(12.0) or as calcPizzaArea(16.0).
```Java
public class MultiplePizzaAreas {

   public static double calcPizzaArea(double pizzaDiameter) {
      double pizzaRadius;
      double pizzaArea;
      double piVal = 3.14159265;

      pizzaRadius = pizzaDiameter / 2.0;
      pizzaArea = piVal * pizzaRadius * pizzaRadius;
      return pizzaArea;
   }

   public static void main (String [] args) {
      System.out.println("12.0 inch pizza is " +
         calcPizzaArea(12) + " inches squared");    
      System.out.println("16.0 inch pizza is " +        
         calcPizzaArea(16) + " inches squared");
   }
}
```
```
12.0 inch pizza is 113.09733540000002 inches squared.
16.0 inch pizza is 201.0619296 inches squared.
```

### Multiple or no parameters

- A method definition may have multiple parameters, separated by commas. Parameters are assigned with argument values by position: First parameter with first argument, second with second, etc.

- A method definition with no parameters must still have the parentheses, as in: ```int doSomething() { ... }``` The call must include parentheses, with no argument, as in: ```doSomething()```

Ex) Method with multiple parameters.
```Java
public class PizzaVolume {

   public static double calcPizzaVolume(double pizzaDiameter, double pizzaHeight) {
      double pizzaRadius;
      double pizzaArea;
      double pizzaVolume;
      double piVal = 3.14159265;

      pizzaRadius = pizzaDiameter / 2.0;
      pizzaArea = piVal * pizzaRadius * pizzaRadius;
      pizzaVolume = pizzaArea * pizzaHeight;
      return pizzaVolume;
   }

   public static void main (String [] args) {
      System.out.println("12.0 x 0.3 inch pizza is "  + calcPizzaVolume(12.0, 0.3) + " inches cubed");
      System.out.println("12.0 x 0.8 inch pizza is "  + calcPizzaVolume(12.0, 0.8) + " inches cubed");
      System.out.println("16.0 x 0.8 inch pizza is "  + calcPizzaVolume(16.0, 0.8) + " inches cubed");
   }
}
```
```
12.0 x 0.3 inch pizza is 33.92920062 inches cubed.
12.0 x 0.8 inch pizza is 90.47786832000003 inches cubed.
16.0 x 0.8 inch pizza is 160.84954368 inches cubed.
```

### Calling methods from methods

A method's statements may call other methods. In the example below, the pizzaCalories() method calls the calcCircleArea() method. (Note that main() itself is the first method called when a program executes, and calls other methods.)

Ex) Methods calling methods.
```Java
public class MethodsCallingMethods {

   public static double calcCircleArea(double circleDiameter) {
      double circleRadius;
      double circleArea;
      double piVal = 3.14159265;
           
      circleRadius = circleDiameter / 2.0;
      circleArea = piVal * circleRadius * circleRadius;
           
      return circleArea;
   }

   public static double pizzaCalories(double pizzaDiameter) {
      double totalCalories;
      double caloriesPerSquareInch = 16.7;    // Regular crust pepperoni pizza
           
      totalCalories = calcCircleArea(pizzaDiameter) * caloriesPerSquareInch;
           
      return totalCalories;
   }

   public static void main (String [] args) {
      System.out.printf("12 inch pizza has %.2f calories.\n", pizzaCalories(12.0));
      System.out.printf("14 inch pizza has %.2f calories.\n", pizzaCalories(14.0));
   }
}
```
```
12 inch pizza has 1888.73 calories.
14 inch pizza has 2570.77 calories.
```

## 8.2 Print methods

### Printing from a method

The **void** keyword indicates a method does not return a value. A method with a void return type is often called a void method. Once a void method finishes execution, control returns back to the caller and no value is returned.

### Example: Menu system
```Java
import java.util.Scanner;

public class MenuSystem {
   public static void printMenu() {
      System.out.println("Today's Menu:");
      System.out.println("   1) Gumbo");
      System.out.println("   2) Jambalaya");
      System.out.println("   3) Quit\n");
   }
   
   public static void main(String[] args) {
      Scanner scnr = new Scanner(System.in);
      boolean quit = false;
      int choice;

      while (!quit) {
         printMenu();
         System.out.print("Enter choice: ");
         choice = scnr.nextInt(); 
         if (choice == 3) {
            System.out.println("Goodbye");
            quit = true;
         }
         else {
            System.out.print("Order: ");
            if (choice == 1) {
               System.out.println("Gumbo");
            }
            else if (choice == 2) {
               System.out.println("Jambalaya");
            }
            System.out.println();
         }  
      }  
   }
}
```
```
Today's Menu:
   1) Gumbo
   2) Jambalaya
   3) Quit

Enter choice: 2
Order: Jambalaya

Today's Menu:
   1) Gumbo
   2) Jambalaya
   3) Quit

Enter choice: 1 
Order: Gumbo

Today's Menu:
   1) Gumbo
   2) Jambalaya
   3) Quit

Enter choice: 3 
Goodbye
```

## 8.3 Reasons for defining methods


### Improving program readability

Programs can become hard for humans to read and understand. Decomposing a program into methods can greatly aid program readability, helping yield an initially correct program, and easing future maintenance. Below, the program with methods has a main() that is easier to read and understand. For larger programs, the effect is even greater.

### Modular and incremental program development

- **Modular development** is the process of dividing a program into separate modules that can be developed and tested separately and then integrated into a single program. 
- **Incremental development** is a process in which a programmer writes, compiles, and tests a small amount of code, then writes, compiles, and tests a small amount more (an incremental amount), and so on.
- A **method stub** is a method definition whose statements have not yet been written.

### Avoid writing redundant code

A method can be defined once, then called from multiple places in a program, thus avoiding redundant code. Examples of such methods are math methods like abs() that relieve a programmer from having to write several lines of code each time an absolute value needs to be computed.

The skill of decomposing a program's behavior into a good set of methods is a fundamental part of programming that helps characterize a good programmer. Each method should have easily-recognizable behavior, and the behavior of main() (and any method that calls other methods) should be easily understandable via the sequence of method calls.

A general guideline (especially for beginner programmers) is that a method's definition usually shouldn't have more than about 30 lines of code, although this guideline is not a strict rule.

## 8.4 Writing mathematical methods

### Mathematical methods

Ex) Program with a method to convert height in feet/inches to centimeters.
```Java
import java.util.Scanner;

public class HeightConverter {

   /* Converts a height in feet/inches to centimeters */
   public static double heightFtInToCm(int heightFt, int heightIn) {
      final double CM_PER_IN = 2.54;
      final int IN_PER_FT = 12;
      int totIn;
      double cmVal;

      totIn = (heightFt * IN_PER_FT) + heightIn; // Total inches
      cmVal = totIn * CM_PER_IN;                 // Conv inch to cm
      return cmVal;
   }

   public static void main(String[] args) {
      Scanner scnr = new Scanner(System.in);
      int userFt;  // User defined feet
      int userIn;  // User defined inches

      // Prompt user for feet/inches
      System.out.print("Enter feet: ");
      userFt = scnr.nextInt();

      System.out.print("Enter inches: ");
      userIn = scnr.nextInt();

      // Output the conversion result
      System.out.print("Centimeters: ");
      System.out.println(heightFtInToCm(userFt, userIn));
   }
}
```
```
Enter feet: 5
Enter inches: 8
Centimeters: 172.72
```

### Calling methods in expressions

### Modular methods for mathematical expressions

Ex)Program that calculates cylinder volume and surface area by calling a modular method for the cylinder's base.
```Java
import java.util.Scanner;

public class Demo {
   public static double calcCircularBaseArea(double radius) {
      return Math.PI * radius * radius;
   }

   public static double calcCylinderVolume(double baseRadius, double height) {
      return calcCircularBaseArea(baseRadius) * height;
   }

   public static double calcCylinderSurfaceArea(double baseRadius, double height) {
      return (2 * Math.PI * baseRadius * height) + (2 * calcCircularBaseArea(baseRadius));
   }

   public static void main(String[] args) {
      double radius;  // User defined radius
      double height;  // User defined height
      Scanner scnr = new Scanner(System.in);

      // Prompt user for radius
      System.out.println("Enter base radius: ");
      radius = scnr.nextDouble();
      
      // Prompt user for height
      System.out.println("Enter height: ");
      height = scnr.nextDouble();

      // Output the cylinder volume result
      System.out.print("Cylinder volume: ");
      System.out.printf("%.1f\n", calcCylinderVolume(radius, height));

      // Output the cylinder surface area result
      System.out.print("Cylinder surface area: ");
      System.out.printf("%.3f\n", calcCylinderSurfaceArea(radius, height));
   }
}
```
```
Enter base radius: 10
Enter height: 5
Cylinder volume: 1570.8
Cylinder surface area: 942.478
```

## 8.5 Methods with branches

## Example: Shipping cost calculator
```
import java.util.Scanner;

public class ShippingCost {
   // Determine shipping tax on cost
   public static double calcTax(double cost) {
     return cost * 0.15;
   }

   // Determine shipping cost based on weight
   public static double calcShippingCost(double weight) {
      double cost;

      if (weight < 1) {
         cost = 7.88;
      }
      else if (weight < 6) {
         cost = 14.32;   
      }
      else if (weight < 10) {
         cost = 21.11;
      }
      else{
         cost = 25.5;
      }
      cost = cost + calcTax(cost);

      return cost;
   }

   public static void main(String[] args) {   
      Scanner scnr = new Scanner(System.in);
      double weightOfPackage;        // User defined package weight

      System.out.print("Enter package weight: ");
      weightOfPackage = scnr.nextDouble();
      System.out.print("Shipping cost: $");
      System.out.printf("%.2f", calcShippingCost(weightOfPackage));
      System.out.println("");
   }
}
```
```
Enter package weight: 6
Shipping cost: $24.28

...

Enter package weight: 10.5
Shipping cost: $29.33


...

Enter package weight: 3.0
Shipping cost: $16.47
```

### Example: Auction website fee calculator
```Java
import java.util.Scanner;

/* Returns fee charged by ebay.com given the selling
   price of fixed-price books, movies, music, or video-games.
   Fee is $0.50 to list plus a % of the selling price:
   13% for $50.00 or less
    plus 5% for $50.01 to $1000.00
    plus 2% for $1000.01 or more
   Source: http://pages.ebay.com/help/sell/fees.html, 2012.
 
 Note: double variables are not normally used for dollars/cents
 due to the internal representation's precision, but are used
 here for simplicity.
 */

public class EbayFeeCalc {
   // Method determines the eBay price given item selling price
   public static double calcEbayFee(double sellPrice) {
      final double BASE_LIST_FEE = 0.50;     // Listing Fee
      final double PERC_50_OR_LESS = 0.13;   // % $50 or less
      final double PERC_50_TO_1000 = 0.05;   // % $50.01..$1000.00
      final double PERC_1000_OR_MORE = 0.02; // % $1000.01 or more
      double feeTot;                         // Resulting eBay fee

      feeTot = BASE_LIST_FEE;

      // Determine additional fee based on selling price
      if (sellPrice <= 50.00) { // $50.00 or lower
         feeTot = feeTot + (sellPrice * PERC_50_OR_LESS);
      }
      else if (sellPrice <= 1000.00) { // $50.01..$1000.00
         feeTot = feeTot + (50 * PERC_50_OR_LESS)
                 + ((sellPrice - 50) * PERC_50_TO_1000);
      }
      else { // $1000.01 and higher
         feeTot = feeTot + (50 * PERC_50_OR_LESS)
                 + ((1000 - 50) * PERC_50_TO_1000)
                 + ((sellPrice - 1000) * PERC_1000_OR_MORE);
      }

      return feeTot;
   }

   public static void main(String[] args) {
      Scanner scnr = new Scanner(System.in);
      double sellingPrice;        // User defined selling price

      // Prompt user for selling price, call eBay fee method
      System.out.print("Enter item selling price (e.g., 65.00): ");
      sellingPrice = scnr.nextDouble();
      System.out.println("eBay fee: $" + calcEbayFee(sellingPrice));
   }
}
```
```
Enter item selling price (e.g., 65.00): 9.95
eBay fee: $1.7934999999999999

...

Enter item selling price (e.g., 65.00): 40
eBay fee: $5.7

...

Enter item selling price (e.g., 65.00): 100
eBay fee: $9.5

...

Enter item selling price (e.g., 65.00): 500.15
eBay fee: $29.5075

...

Enter item selling price (e.g., 65.00): 2000
eBay fee: $74.5
```

## 8.6 Methods with loops

### Example: Computing the average of a list of numbers
```Java
import java.util.Scanner;

public class ListAverage {
   // Method prompts to enter a list of values
   public static double computeAverage(Scanner scnr, int numCount) {
      double valuesSum = 0;
      int currValue = 0;

      for (int i = 0; i < numCount; ++i) {
         System.out.print("Enter number: ");
         currValue = scnr.nextInt(); 
         valuesSum += currValue;
      }

      return valuesSum / numCount;
   }
   
   public static void main(String [] args) {
      Scanner scnr = new Scanner(System.in);
      int numValues;
      double averageVal;
      
      System.out.println("Enter number of values: ");
      numValues = scnr.nextInt(); 
      averageVal = computeAverage(scnr, numValues);
      
      System.out.print("Average: ");
      System.out.printf("%.3f", averageVal);
      System.out.println("");
   }
}
```
```
Enter number of values: 3
Enter number: 10
Enter number: 5
Enter number: 5
Average: 6.667
```
### Example: Least-common multiple calculator
```Java
import java.util.Scanner;

public class LeastCommonMultiple {

   // Method prompts user to enter positive non-zero number
   public static int promptForPositiveNumber(Scanner scnr) {
      int userNum;

      userNum = 0;

      while (userNum <= 0) {
         System.out.println("Enter a positive number (>0): ");
         userNum = scnr.nextInt();

         if (userNum <= 0) {
            System.out.println("Invalid number.");
         }
      }

      return userNum;
   }

   // Method returns greatest common divisor of two inputs
   public static int findGCD(int aVal, int bVal) {
      int numA;
      int numB;

      numA = aVal;
      numB = bVal;

      while (numA != numB) { // Euclid's algorithm
         if (numB > numA) {
            numB = numB - numA;
         } else {
            numA = numA - numB;
         }
      }

      return numA;
   }

   // Method returns least common multiple of two inputs
   public static int findLCM(int aVal, int bVal) {
      int lcmVal;

      lcmVal = Math.abs(aVal * bVal) / findGCD(aVal, bVal);

      return lcmVal;
   }

   public static void main(String[] args) {
      Scanner scnr = new Scanner(System.in);
      int usrNumA;
      int usrNumB;
      int lcmResult;

      System.out.println("Enter value for first input");
      usrNumA = promptForPositiveNumber(scnr);

      System.out.println("\nEnter value for second input");
      usrNumB = promptForPositiveNumber(scnr);

      lcmResult = findLCM(usrNumA, usrNumB);

      System.out.println("\nLeast common multiple of " + usrNumA
              + " and " + usrNumB + " is " + lcmResult);
   }
}
```
```
Enter value for first input
Enter a positive number (>0): 
13

Enter value for second input
Enter a positive number (>0): 
7

Least common multiple of 13 and 7 is 91
```

## 8.7 Unit testing (methods)

**Unit testing** is the process of individually testing a small part or unit of a program, typically a method. A unit test is typically conducted by creating a **testbench**, a.k.a. test harness, which is a separate program whose sole purpose is to check that a method returns correct output values for a variety of input values. Each unique set of input values is known as a **test vector**.

Ex) Test harness for the method hrMinToMin().
```Java
public class HrMinToMinTestHarness {
   public static int hrMinToMin(int origHours, int origMinutes) {
      int totMinutes;     // Resulting minutes

      totMinutes = (origHours * 60) + origMinutes;

      return origMinutes;
   }

   public static void main(String[] args) {
      System.out.println("Testing started");

      System.out.println("0:0, expecting 0, got " + hrMinToMin(0, 0));
      System.out.println("0:1, expecting 1, got " + hrMinToMin(0, 1));
      System.out.println("0:99, expecting 99, got " + hrMinToMin(0, 99));
      System.out.println("1:0, expecting 60, got " + hrMinToMin(1, 0));
      System.out.println("5:0, expecting 300, got " + hrMinToMin(5, 0));
      System.out.println("2:30, expecting 150, got " + hrMinToMin(2, 30));
      // Many more test vectors would be typical...

      System.out.println("Testing completed");
   }
}
```
```
Testing started
0:0, expecting 0, got 0
0:1, expecting 1, got 1
0:99, expecting 99, got 99
**1:0, expecting 60, got 0**
**5:0, expecting 300, got 0**
**2:30, expecting 150, got 30**
Testing completed
```

Manually examining a program's printed output is cumbersome and error prone. A better test harness would only print a message for incorrect output. The language provides a compact way to print an error message when an expression evaluates to false. Assert is an operator that prints an error message and exits the program if the provided test expression evaluates to false, having the form:

**Assert operator**

```assert testExpression : detailedMessage;```

Ex) Test harness with assertion for the method hrMinToMin().

```Java
public class HrMinToMinTestHarness {
   public static double hrMinToMin(int origHours, int origMinutes) {
      int totMinutes;      // Resulting minutes

      totMinutes = (origHours * 60) + origMinutes;

      return origMinutes;
   }

   public static void main(String[] args) {
      System.out.println("Testing started");

      assert (hrMinToMin(0, 0) == 0) : "Assertion (hrMinToMin(0, 0) == 0) failed";
      assert (hrMinToMin(0, 1) == 1) : "Assertion (hrMinToMin(0, 1) == 1) failed";
      assert (hrMinToMin(0, 99) == 99) : "Assertion (hrMinToMin(0, 99) == 99) failed";
      assert (hrMinToMin(1, 0) == 60) : "Assertion (hrMinToMin(1, 0) == 60) failed";
      assert (hrMinToMin(5, 0) == 300) : "Assertion (hrMinToMin(5, 0) == 300) failed";
      assert (hrMinToMin(2, 30) == 150) : "Assertion (hrMinToMin(2, 30) == 150) failed";
      // Many more test vectors would be typical...

      System.out.println("Testing completed");
   }
}
```
```
Testing started
Exception in thread "main" java.lang.AssertionError: Assertion (hrMinToMin(1, 0) == 60) failed
        at HrMinToMinTestHarness.main(HrMinToMinTestHarness.java:16)
```
Ex2) Using branches for unit tests
If you have studied branches, you may recognize that each assert statement in main() could be replaced by an if statement like:
```Java
if ( hrMinToMin(0, 0) != 0 ) {
   System.out.println("0:0, expecting 0, got: " + hrMinToMin(0, 0));
}
```
But the assert is more compact.


