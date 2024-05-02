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

## 8.8 How methods work
Each method call creates a new set of local variables, forming part of what is known as a stack frame. A return causes those local variables to be discarded.

The compiler generates instructions to copy arguments to parameter local variables, and to store a return address. A jump instruction jumps from main to the method's instructions. The method executes and stores results in a designated return value location. When the method completes, an instruction jumps back to the caller's location using the previously-stored return address. Then, an instruction copies the method's return value to the appropriate variable.

1) After a method returns, its local variables keep their values, which serve as their initial values the next time the method is called.
 - False: A method's local variables are discarded from memory upon a method's return; each new call creates new local variables in memory.
2) A return address indicates the value returned by the method.
 - False: When the method completes, an instruction jumps back to where the caller left off at using the previously-stored return address.

## 8.9 Methods: Common errors

A common error is to copy-and-paste code among methods but then not complete all necessary modifications to the pasted code. For example, a programmer might have developed and tested a method to convert a temperature value in Celsius to Fahrenheit, and then copied and modified the original method into a new method to convert Fahrenheit to Celsius as shown:

### Copy-paste common error. Pasted code not properly modified. Find error on the right.
```Java
public static double cel2Fah(double celVal) {
   double convTmp;
   double fahVal;

   convTmp = (9.0 / 5.0) * celVal;
   fahVal = convTmp + 32;

   return fahVal;
}
```
```Java
public static double fah2Cel(double fahVal) {
   double convTmp;
   double celVal;

   convTmp = fahVal - 32;
   celVal = convTmp * (5.0 / 9.0);

   return fahVal;
}
```

The programmer forgot to change the return statement to return celVal rather than fahVal. Copying-and-pasting code is a common and useful time-saver, and can reduce errors by starting with known-correct code. Our advice is that when you copy-paste code, be extremely vigilant in making all necessary modifications. Just as the awareness that dark alleys or wet roads may be dangerous can cause you to vigilantly observe your surroundings or drive carefully, the awareness that copying-and-pasting is a common source of errors, may cause you to more vigilantly ensure you modify a pasted method correctly.

#### Copy-pasted sum-of-squares code.
1) Original parameters were num1, num2, num3. Original code was:
```Java
int sum; 

sum = (num1 * num1) + (num2 * num2) + (num3 * num3); 

return sum;
```
New parameters are num1, num2, num3, num4. Find the error in the copy-pasted new code below.

```int sum;```
```sum =```
(num1 * num1) + (num2 * num2) + (num3 * num3) + ```(num3 * num4);```
```return sum;```

```(num3 * num4)``` : The programmer copy-pasted the last term but only changed the second num3 to num4.


Another common error is to return the wrong variable, such as typing return convTmp; instead of fahVal or celVal. The method will work and sometimes even return the correct value.

Failing to return a value for a method is another common error. The omission of a return statement for methods that should return non-void values (e.g., int, char, boolean) results in a compilation error such as "missing return statement". For a method with a void return type, the method automatically returns upon reaching the end of the method's statements, but some programmers recommend always including a return statement for clarity.

## 8.10 Scope of variable/method definitions

The name of a defined variable or method item is only visible to part of a program, known as the item's scope. A variable declared in a method has scope limited to inside that method. In fact, because a compiler scans a program line-by-line from top-to-bottom, the scope starts after the declaration until the method's end. The following highlights the scope of local variable cmVal.

#### Local variable scope.
```Java
import java.util.Scanner;

public class HeightConverter {
   final static double CM_PER_IN = 2.54;
   final static int IN_PER_FT = 12;

   /* Converts a height in feet/inches to centimeters */
   public static double heightFtInToCm(int heightFt, int heightIn) {
      int totIn;
      double cmVal;

      totIn = (heightFt * IN_PER_FT) + heightIn; // Total inches
      cmVal = totIn * CM_PER_IN;                 // Conv inch to cm
      return cmVal;
   }

   public static void main(String[] args) {
      Scanner scnr = new Scanner(System.in);
      int userFt;      // User defined feet
      int userIn;      // User defined inches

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
Note that variable cmVal is invisible to the method main(). A statement in main() like ```newLen = cmVal;``` would yield a compiler error, e.g., the "cannot find symbol". Likewise, variables userFt and userIn are invisible to the method heightFtInToCm(). Thus, a programmer is free to define items with names userFt or userIn in method heightFtInToCm().

A variable declared within a class but outside any method is called a class member variable or **field**, in contrast to a local variable defined inside a method. A field's scope extends from the class's opening brace to the class's closing brace, and reaches into methods regardless of where the field is declared within the class. For example, heightFtInToCm() above accesses fields CM_PER_IN and IN_PER_FT.

If a method's local variable (including a parameter) has the same name as a field, then in that method the name refers to the local item and the field is inaccessible. Such naming can confuse a reader. Furthermore, if a method updates a field, the method has effects that go beyond its parameters and return value, sometimes known as **side effects**, which unless done carefully can make program maintenance hard. Beginning programmers sometimes use globals to avoid having to use parameters, which is bad practice.

A method also has **scope**, which extends from the class's opening brace to the class's closing brace. Thus, a method can access any other method defined in the same class, regardless of the order in which the methods are defined. For example, the main() method can access heightFtInToCm() even if the programmer defines heightFtInToCm() below main(), provided that both main() and heightFtInToCm() are defined in the same class. Access specifiers additionally affect the visibility of both methods and fields in other classes in the program. The public access modifier, for example, allows the programmer to write code that accesses fields and methods from within a different class. Although other access modifiers are available to the programmer, these constitute a more advanced topic and are discussed elsewhere.

#### Method scope
```Java
import java.util.Scanner;

public class HeightConverter {
   final static double CM_PER_IN = 2.54;
   final static int IN_PER_FT = 12;

   public static void main(String[] args) {
      Scanner scnr = new Scanner(System.in);
      int userFt;      // User defined feet
      int userIn;      // User defined inches

      // Prompt user for feet/inches
      System.out.print("Enter feet: ");
      userFt = scnr.nextInt();

      System.out.print("Enter inches: ");
      userIn = scnr.nextInt();

      // Output the conversion result
      System.out.print("Centimeters: ");
      System.out.println(heightFtInToCm(userFt, userIn));
   }

   /* Converts a height in feet/inches to centimeters */
   public static double heightFtInToCm(int heightFt, int heightIn) {
      int totIn;
      double cmVal;

      totIn = (heightFt * IN_PER_FT) + heightIn; // Total inches
      cmVal = totIn * CM_PER_IN;                 // Conv inch to cm
      return cmVal;
   }

}
```
The main() method can access heightFtInToCm() even if the programmer defines heightFtInToCm() below main(), provided that both methods are defined in the same class.

## 8.11 Method name overloading
Sometimes a program has two methods with the same name but differing in the number or types of parameters, known as **method name** **overloading** or just **method overloading.** The following two methods print a date given the day, month, and year. The first method has parameters of type int, int, and int, while the second has parameters of type int, string, and int.

#### Overloaded method name.
```Java
public class DatePrinter {
   public static void printDate(int currDay, int currMonth, int currYear) {    
      System.out.print(currMonth + "/" + currDay + "/" + currYear);
   }

   public static void printDate(int currDay, String currMonth, int currYear) {
      System.out.print(currMonth + " " + currDay + ", " + currYear);
   }

   public static void main(String[] args) {
      
      printDate(30, 7, 2012);
      System.out.println();
      
      printDate(30, "July", 2012);
      System.out.println();
   }
}
```
```
7/30/2012
July 30, 2012
```

The compiler determines which method to call based on the argument types. printDate(30, 7, 2012) has argument types int, int, int, so calls the first method. printDate(30, "July", 2012) has argument types int, string, int, so calls the second method.

More than two same-named methods is allowed as long as each has distinct parameter types. Thus, in the above program:
- printDate(int month, int day, int year, int style) can be added because the types int, int, int, int differ from int, int, int, and from int, string, int.
- printDate(int month, int day, int year) yields a compiler error, because two methods have types int, int, int (the parameter names are irrelevant).

A method's return type does not influence overloading. Thus, having two same-named method definitions with the same parameter types but different return types still yield a compiler error.


## 8.13 Using Scanner in methods

**Passing Scanner to methods**

A program should only use one Scanner per input stream. Internally, a Scanner object may read more input than needed to make subsequent reads faster. Thus, using multiple Scanners for the same input stream may lead to unexpected results.

If a method needs to read user input, a good practice is to create a single Scanner object in main() and pass that Scanner object to the method. The program below creates a Scanner object in main() and passes the Scanner to the getPizzaCalories() method.

#### Passing Scanner to methods.
```Java
import java.util.Scanner;

public class CalculatePizzaCalories {

   public static double calcCircleArea(double circleDiameter) {
      double circleRadius;
      double circleArea;
      double piVal = 3.14159265;

      circleRadius = circleDiameter / 2.0;
      circleArea = piVal * circleRadius * circleRadius;

      return circleArea;
   }

   public static double getPizzaCalories(Scanner scnr) {
      double pizzaDiameter;
      double totalCalories;
      double caloriesPerSquareInch = 16.7;    // Regular crust pepperoni pizza

      System.out.print("Enter pizza's diameter (inches): ");
      pizzaDiameter = scnr.nextDouble();

      totalCalories = calcCircleArea(pizzaDiameter) * caloriesPerSquareInch;

      return totalCalories;
   }

   public static void main (String [] args) {
      Scanner scnr = new Scanner(System.in);

      System.out.println("Pizza has " + getPizzaCalories(scnr) + " calories.");
      System.out.println("Pizza has " + getPizzaCalories(scnr) + " calories.");
   }
}
```
```
Enter pizza's diameter (inches): 12.0
Pizza has 1888.7255011800003 calories.
Enter pizza's diameter (inches): 14.0
Pizza has 2570.765265495 calories
```

## 8.14 Java documentation for methods

An important part of a program is its **documentation**, which is a written description of a program and its various parts, intended to be read by programmers who must maintain or interface with the program. Documentation written separately from a program is hard to keep consistent with the program. Preferably, documentation could be written directly in the program itself.

**Javadoc** is a tool that parses specially formatted multi-line comments to generate program documentation in HTML format. The program documentation is also known as an **API** (application programming interface). Those special **doc comments** begin with /** and end with */; the beginning two asterisks distinguish doc comments from regular comments.

#### Using Javadoc comments to document the EbayFeeCalc program.
```Java
import java.util.Scanner;

/**
 * Program reports the fees charged by ebay.com given an item's 
 * selling price.
 *
 * @author Zyante Developers
 * @version 1.0
 */
public class EbayFeeCalc {
   /**
    * Returns fees charged by ebay.com given selling price of
    * fixed-price books/movies/music/video-games. $0.50 to list
    * plus 13% of selling price up to $50.00, %5 of amount from
    * $50.01 to $1000.00, and 2% for amount $1000.01 or more.
    *
    * @param sellPrice the item's selling price
    * @return a double representing the imposed fees
    * @see "http://pages.ebay.com/help/sell/fees.html"
    */
   public static double ebayFee(double sellPrice) {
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

   /**
    * Asks for an item's selling price and calls ebayFee() to 
    * calculate the imposed fees.
    *
    * @param args command-line arguments
    */
   public static void main(String[] args) {
      Scanner scnr = new Scanner(System.in);
      double sellingPrice;        // User defined selling price

      // Prompt user for selling price, call eBay fee method
      System.out.print("Enter item selling price (e.g., 65.00): ");
      sellingPrice = scnr.nextDouble();
      System.out.println("eBay fee: $" + ebayFee(sellingPrice));
   }
}
```
```
> javadoc EbayFeeCalc.java
Loading source file EbayFeeCalc.java...
Constructing Javadoc information...
Standard Doclet version 1.6.0_65
Building tree for all the packages and classes...
Generating EbayFeeCalc.html...
Generating package-frame.html...
Generating package-summary.html...
Generating package-tree.html...
Generating constant-values.html...
Building index for all the packages and classes...
Generating overview-tree.html...
Generating index-all.html...
Generating deprecated-list.html...
Building index for all classes...
Generating allclasses-frame.html...
Generating allclasses-noframe.html...
Generating index.html...
Generating help-doc.html...
Generating stylesheet.css...
>
```

The overall description describes the items purpose and extends to the first @, which denotes the beginning of the tags section. A Javadoc comment tags section consists of **block tags**, each of the form @keyword plus text, each block tag on its own line.

A method's doc comment typically has an overall description summarizing the method, and tags for parameters, return types, and other items. Each class (described elsewhere) typically also has doc comments. See examples in the above program. Good practice is to include a doc comment for every method, having at least an overall description, a @param block tag for each parameter, and a @return block tag if not void.

#### Common block tags in doc comments.

|Block tag|Description|
|---------|-----------|
|@author|Lists the item's author.|
|@version|Indicates the item's version number (typically for a program).|
|@param|Describes a method parameter's type, purpose, etc.|
|@return|Describes a method's return type, purpose, etc. Optional if return type is void.|
|@see|Refers to relevant information like a website, another method, etc.|

Doc comments not only help a programmer who is working with the code, but also produces standalone HTML documentation of a program and its methods, as shown above. The format is the same as Oracle uses to describe the Java class library, e.g., [Java String documentation](https://docs.oracle.com/en/java/javase/12/docs/api/java.base/java/lang/String.html).

A programmer can indicate the destination directory for documentation: javadoc -d destination myProg.java.

	