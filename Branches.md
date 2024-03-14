## 6.2 Detecting equal values with branches

### Equality and inequality operators 

| Operator | Description | Example (assume x is 3) |
|----------|-------------|-------------------------|
| == | a == b means a is equal to b | x == 3 is true, x == 4 is false |
| != | a != b means a is not equal to b | x != 3 is false, x != 4 is true |

EX)
```Java
import java.util.Scanner;

public class EvenOdd{
   public static void main (String[] args) {
      Scanner scnr = new Scanner(System.in);
      int userNum;
      int divRemainder;

      System.out.print("Enter a number: ");
      userNum = scnr.nextInt();

      divRemainder = userNum % 2;

      if (divRemainder == 0) {
         System.out.println(userNum + " is even.");
      }
      else {
         System.out.println(userNum + " is odd.");
      }
   }
}
```
```
Enter a number: 22
22 is even.

Enter a numer: 45
45 is odd
```

## 6.4 Detecting ranges with branches

| Relational operators | Description | Example (assume x is 3) |
|----------|-------------|-------------------------|
| < | a < b means a is less than b | x < 4 is true, x < 3 is false |
| > | a > b means a is greater than b | x > 2 is true, x > 3 is false |
| <= | a <= b means a is less than or equal to b | x <= 4 is true, x <= 3 is true, x <= 2 is false |
| >= | a >= b means a is greater than or equal to b | x >= 2 is true, x >= 3 is true, x >= 4 is false |

EX)
```Java
import java.util.Scanner;

public class MultIfElseInsur {
   public static void main(String[] args) {
      int userAge;
      int insurancePrice;
      Scanner scnr = new Scanner(System.in);

      System.out.print("Enter your age: ");
      userAge = scnr.nextInt();

      if (userAge < 16) {       // Age 15 and under
         System.out.println("Too young.");
         insurancePrice = 0;
      }
      else if (userAge < 25) {  // Age 16 - 24
       insurancePrice = 4800;
      }
      else if (userAge < 40) {  // Age 25 - 39
         insurancePrice = 2350;
      }
      else {                    // Age 40 and up
         insurancePrice = 2100;
      }

      System.out.println("Annual price: $" + insurancePrice);
   }
}
```
```
Enter your age: 27
Annual price: $2350
```

## 6.5 Detecting ranges using logical operators

| Logical operators | Description |
|----------|-------------|
| a && b | Logical AND (&&) true when both of its operands are ture |
| a || b | Logical OR (||) true when at least one of its two operands are true |
| !a | Logical NOT(!) true when its one operand is false, and vice-versa | 

EX)
```Java
import java.util.Scanner;

public class CableTVChannels {

   public static void main(String[] args) {
      int userChannel;
      char channelType;
      Scanner scnr = new Scanner(System.in);

      userChannel = scnr.nextInt();

      if ((userChannel >= 2) && (userChannel <= 499)) {
         channelType = 's';
      }
      else if ((userChannel >= 1002) && (userChannel <= 1499)) {
         channelType = 'h';
      }
      else {
         channelType = 'e';
      }

      System.out.println("Channel type: " + channelType);
   } 
}
```
```
3
Channel type: s
```

## 6.7 Detecting multiple features with branches

EX)
```Java
import java.util.Scanner;

public class AgeStats {
   public static void main(String[] args) {
      Scanner scnr = new Scanner(System.in);
      int userAge;

      System.out.print("Enter age: ");
      userAge = scnr.nextInt();

      // Note that more than one "if" statement can execute
      if (userAge < 16) {
         System.out.println("Enjoy your early years.");
      }

      if (userAge > 15) {
         System.out.println("You are old enough to drive.");
      }

      if (userAge > 17) {
         System.out.println("You are old enough to vote.");
      }

      if (userAge > 24) {
         System.out.println("Most car rental companies will rent to you.");
      }

      if (userAge > 34) {
         System.out.println("You can run for president.");
      }
   }
}
```
```
Enter age: 12
Enjoy your early years.

...

Enter age: 27
You are old enough to drive.
You are old enough to vote.
Most car rental companies will rent to you.

...

Enter age: 99
You are old enough to drive.
You are old enough to vote.
Most car rental companies will rent to you.
You can run for president.
```

### Nested if-else statements

EX)
```Java
if (numItems > 3) {     
   if (totalCost > 100) {       // numItems > 3 and totalCost > 100
      saleDiscount = 20;
   }
   else if (totalCost > 50) {  // numItems > 3 and totalCost > 50
      saleDiscount = 10;
   }
}
else if (numItems > 0) {
   ...
}
```

## 6.9 Example: Toll calculation

### Calculating toll based on time of day
Weekday toll schedule

| Time (am/pm) | Time (24 hour) | Toll amount |
|--------------|----------------|-------------|
| Before 6:00 am | Before 6:00 | 1.55 |
| 6:00 am to 9:59 am | 6:00 to 9:59 | 4.65 |
| 10:00 am to 5:59 pm | 10:00 to 17:59 | 2.35 |
| 6:00 pm and after | 18:00 and after | 1.55 |

EX)
```Java
import java.util.Scanner;

public class TollCalc {
   public static void main(String [] args) {
      Scanner scnr = new Scanner(System.in);
      int timeHour;      // Time of travel hour (24 hour format)
      int timeMinute;    // Time of travel minute
      int inputColon;    // Used to read time format
      String userInput;  // User specified time
      double tollAmount;
   
      System.out.print("Enter time of travel (HH:MM in 24 hour format): ");

      // Read an integer (hour), colon (char), and integer (minute)
      // with built-in string operators (discussed elsewhere)      
      userInput = scnr.nextLine();
      inputColon = userInput.indexOf(":");
      timeHour = Integer.parseInt(userInput.substring(0, inputColon));
      timeMinute = Integer.parseInt(userInput.substring(inputColon + 1, userInput.length()));
   
      // Determine toll based on hour of travel
      if (timeHour < 6) {         // Before 6:00 am
         tollAmount = 1.55;
      }
      else if (timeHour < 10) {   // 6 am to 9:59 am
         tollAmount = 4.65;
      }
      else if (timeHour < 18) {   // 10 am to 5:59 pm
         tollAmount = 2.35;
      }
      else {                      // 6 pm and after
         tollAmount = 1.55;
      }
   
      // Output time and toll amount
      System.out.print("Toll at " + timeHour + ":");
   
      // Output minute with formatting (discussed elsewhere) to
      // print two digits for minutes.
      System.out.print(String.format("%02d", timeMinute));
      System.out.print(" is " + tollAmount);
   }   
}
```
```
Enter time of travel (HH:MM in 24 hour format): 9:30
Toll at 9:30 is 4.65
```

### Calculating toll based on time of day and day of week

| Time (am/pm) | Time (24 hour) | Toll amount |
|--------------|----------------|-------------|
| Before 8:00 am | Before 8:00 | 1.55 |
| 8:00 am to 11:59 am | 8:00 to 11:59 | 3.05 |
| 12:00 pm to 3:59 pm | 12:00 to 3:59 | 3.45 |
| 4:00 pm and 6:59 pm | 16:00 and 18:59 | 3.60 |
| 7:00 pm to 9:59 pm | 19:00 to 21:59 | 3.05 |
| 10:00 pm and after | 22:00 and after | 1.55 |

EX)
```Java
import java.util.Scanner;
 
public class TollCalc {
   public static void main(String [] args) {
      Scanner scnr = new Scanner(System.in);
      int timeHour;      // Time of travel hour (24 hour format)
      int timeMinute;    // Time of travel minute
      int typeOfDay;     // 0 - weekday, 1 - weekend/holiday
      int inputColon;    // Used to read time format
      String userInput;  // User specified time
      double tollAmount;
   
      System.out.print("Enter time of travel (HH:MM in 24 hour format): ");
 
      // Read an integer (hour), colon (char), and integer (minute)
      // with built-in string operators (discussed elsewhere)      
      userInput = scnr.nextLine();
      inputColon = userInput.indexOf(":");
      timeHour = Integer.parseInt(userInput.substring(0, inputColon));
      timeMinute = Integer.parseInt(userInput.substring(inputColon + 1, userInput.length()));
 
      System.out.print("Enter type of day (0 - weekday, 1 - weekend/holiday): ");
      typeOfDay = scnr.nextInt();
   
      if (typeOfDay == 0) { // Weekday time and rates
                            // Determine toll based on hour of travel
         if (timeHour < 6) {         // Before 6:00 am
            tollAmount = 1.55;
         }
         else if (timeHour < 10) {   // 6 am to 9:59 am
            tollAmount = 4.65;
         }
         else if (timeHour < 18) {   // 10 am to 5:59 pm
            tollAmount = 2.35;
         }
         else {                      // 6 pm and after
            tollAmount = 1.55;
         }
      }
      else { // Weekend/holiday time and rates
             // Determine toll based on hour of travel
         if (timeHour < 8) {         // Before 8:00 am
            tollAmount = 1.55;
         }
         else if (timeHour < 12) {   // 8 am to 11:59 am
            tollAmount = 3.05;
         }
         else if (timeHour < 16) {   // 12 pm to 3:59 pm
            tollAmount = 3.45;
         }
         else if (timeHour < 19) {   // 4 pm to 6:5 9pm
            tollAmount = 3.60;
         }
         else if (timeHour < 22) {   // 7 pm to 9:59 pm
            tollAmount = 3.05;
         }
         else {                      // 10 pm and after
            tollAmount = 1.55;
         }
      }
   
      // Output toll using am/pm format
      System.out.print("Toll at ");
   
      // Output hour adjusting for am/pm format
      if (timeHour == 0) {
         System.out.print("12:");
      }
      else if (timeHour <= 12) {
         System.out.print(timeHour + ":");
      }
      else {
         System.out.print((timeHour - 12) + ":");
      }
   
      // Output minute with formatting (discussed elsewhere) to
      // print two digits for minutes.
      System.out.print(String.format("%02d", timeMinute));
 
      System.out.println(" is " + tollAmount);
   }   
}
```
Enter time of travel (HH:MM in 24 hour format): 17:15
Enter type of day (0 - weekday, 1 - weekend/holiday): 0
Enter number of people in vehicle: 3
Toll at 5:15 is 0.0
```

## 6.10 Order of evaluation

### Precedence rules

![Screenshot 2024-03-14 at 1 13 33 AM](https://github.com/imjustha/ComputerScience2_Java/assets/76855473/80e6fb07-b9cd-4e40-b7a1-719879d55896)

## 6.11 Switch statements

### Switch statement general form

EX)
```Java
switch (expression) {
   case constantExpr1: 
      // Statements
      break;

   case constantExpr2:
      // Statements
      break;
   
   ...
   
   default: // If no other case matches
      // Statements
      break;
}
```

EX) Estimates a dog's age in human years
```Java
import java.util.Scanner;

/* Estimates dog's age in equivalent human years.
   Source: www.dogyears.com
*/

public class DogYears {
   public static void main(String[] args) {
      Scanner scnr = new Scanner(System.in);
      int dogAgeYears;

      System.out.print("Enter dog's age (in years): ");
      dogAgeYears = scnr.nextInt();

      switch (dogAgeYears) {
         case 0:
            System.out.println("That's 0..14 human years.");
            break;

         case 1:
            System.out.println("That's 15 human years.");
            break;

         case 2:
            System.out.println("That's 24 human years.");
            break;

         case 3:
            System.out.println("That's 28 human years.");
            break;

         case 4:
            System.out.println("That's 32 human years.");
            break;

         case 5:
            System.out.println("That's 37 human years.");
            break;

         default:
            System.out.println("Human years unknown.");
            break;
      }
   }
}
```
```
Enter dog's age (in years): 4
That's 32 human years.

...

Enter dog's age (in years): 17
Human years unknown.
```

### Omitting the break statement

Omitting the **break** statement for a case will cause the statements within the next case to be executed. Such "falling through" to the next case can be useful when multiple cases, such as cases 0, 1, and 2, should execute the same statements.

EX) Dog years with months
```Java
import java.util.Scanner;

public class DogYearsMonths {
   public static void main(String[] args) {
      Scanner scnr = new Scanner(System.in);
      int dogAgeYears;
      int dogAgeMonths;

      System.out.print("Enter dog's age (in years): ");
      dogAgeYears = scnr.nextInt();

      if (dogAgeYears == 0) {
         System.out.print("Enter dog's age in months: ");
         dogAgeMonths = scnr.nextInt();

         switch (dogAgeMonths) {
            case 0:
            case 1:
            case 2:
               System.out.println("That's 0..14 human months.");
               break;

            case 3:
            case 4:
            case 5:
            case 6:
               System.out.println("That's 14 months to 5 human years.");
               break;

            case 7:
            case 8:
               System.out.println("That's 5..9 human years.");
               break;

            case 9:
            case 10:
            case 11:
            case 12:
               System.out.println("That's 9..15 human years.");
               break;

            default:
               System.out.println("Invalid input.");
               break;
         }
      }
      else {
         System.out.println("FIXME: Do earlier dog years cases");
         switch (dogAgeYears) {
         }
      }
   }
}
```
```
Enter dog's age (in years): 0
Enter dog's age in months: 7
That's 5..9 human years.

...

Enter dog's age (in years): 4
FIXME: Do earlier dog years cases
```

## 6.12 Boolean data type

### Boolean data type

**Boolean** refers to a quantity that has only two possible values, true or false. Java has the built-in data type boolean for representing Boolean quantities.

A Boolean variable may be set using true or false keywords. Ex: ```isWeekend = true;``` assigns isWeekend with the Boolean value true. A Boolean variable may also be set to the result of a logical expression. Ex: ```isLargeParty = (partySize > 6);``` assigns isLargeParty with the result of the expression partySize > 6.

Ex) Variables of boolean data type: Restaurant wait time calculator
```Java
import java.util.Scanner;

public class RestaurantWaitCalc {
   public static void main (String[] args) {
      Scanner scnr = new Scanner(System.in);
      int waitTime;
      int partySize;
      char day;
      String userInput;
      boolean isLargeParty;
      boolean isWeekend;
   
      // Get day of reservation
      System.out.print("Day of reservation (T/W/R/F/S/U): ");
      userInput = scnr.next();
      day = userInput.charAt(0);
      if (day == 'F' || day == 'S' || day == 'U') {
         isWeekend = true;
      }
      else {
         isWeekend = false;
      }
   
      // Get party size
      System.out.print("Enter party size: ");
      partySize = scnr.nextInt();
      isLargeParty = (partySize > 6);
   
      // Determine wait time based on day of week and party size
      if (isWeekend && !isLargeParty) {
         waitTime = 30;
      }
      else if (!isWeekend && !isLargeParty) {
         waitTime = 10;
      }
      else if (isWeekend && isLargeParty) {
         waitTime = 45;
      }
      else {
         waitTime = 15;
      }
   
      System.out.println("Restaurant wait time is " + waitTime +
                         " minutes.");
   }
}
```
```
Day of reservation (T/W/R/F/S/U): W
Enter party size: 5
Restaurant wait time is 10 minutes.

...

Day of reservation (T/W/R/F/S/U): U
Enter party size: 10
Restaurant wait time is 45 minutes.
```

### Uses of Boolean data types

Ex) Using Boolean variables to simplify expressions.
```Java
isHot = (currentTemp > desiredTemp);
isReallyHot = (currentTemp > (desiredTemp + 5.0));
isHumid = (currentHumidity > 0.50);
   
if (isReallyHot) {
   // Use A/C and evaporative cooler
   acOn = true;
   evapCoolerOn = true;
}
else if (isHot && isHumid) {
   // Use A/C
   acOn = true;
   evapCoolerOn = false;
}
else if (isHot && !isHumid) {
   // Use evaporative cooler
   acOn = false;
   evapCoolerOn = true;
}
else {
   acOn = false;
   evapCoolerOn = false;
}
```

### 6.13 Conditional expressions

A conditional expression has the form ```condition ? exprWhenTrue : exprWhenFalse```
If the condition evaluates to true, then exprWhenTrue is evaluated. If the condition evaluates to false, then exprWhenFalse is evaluated.
if x is 2, then the conditional expression ```(x == 2) ? 5 : 9 * x``` evaluates to 5.
A conditional expression has three operands and thus the "?" and ":" together are sometimes referred to as a **ternary operator**

Ex) 
```Java
if (x > 50) {
   y = 50;
}
else {
   y = x;
}
```
```Java
y = (x > 50) ? 50 : x;
```

Ex2)
```Java

if (x < 20) {
   y = x;
}
else {
   y = 20;
}
```
```Java
y = (x < 20) ? x : 20;
```

Ex3)
```Java
if (x < 100) {
   y = 0;
}
else {
   y = x;
}
```
```Java
y = (x < 100) ? 0 : x;
```

Ex4)
```Java
if (x < 0) {
   x = -x;
}
else {
   x = x;
}
```
```Java
x = (x < 0) ? -x : x ;
```

## 6.14 Floating-point comparison

- Floating-point numbers should not be compared using ==. Ex: Avoid float1 == float2. Reason: Some floating-point numbers cannot be exactly represented in the limited available memory bits like 64 bits.

- Floating-point numbers should be compared for "close enough" rather than exact equality. Ex: If (x - y) < 0.0001, x and y are deemed equal.

- The difference threshold indicating that floating-point numbers are equal is often called the epsilon, Epsilon's value depends on the program's expected values, but 0.0001 is common.

Ex)Example of comparing floating-point numbers for equality: Body temperature
```Java
import java.util.Scanner;
import java.lang.Math;

public class BodyTemperatureEx {
   public static void main(String[] args) {
      Scanner scnr = new Scanner(System.in);
      double bodyTemp;

      System.out.print("Enter body temperature in Fahrenheit: ");
      bodyTemp = scnr.nextDouble();

      if (Math.abs(bodyTemp - 98.6) < 0.0001) {
         System.out.println("Temperature is exactly normal.");
      } 
      else if (bodyTemp > 98.6) {
         System.out.println("Temperature is above normal.");
      } 
      else {
         System.out.println("Temperature is below normal.");
      }
   }
}
```
```
Enter body temperature in Fahrenheit: 98.6
Temperature is exactly normal.

...

Enter body temperature in Fahrenheit: 90
Temperature is below normal.

...

Enter body temperature in Fahrenheit: 99
Temperature is above normal.
```

Ex2) Observing the inexact values stored in floating-point variables.
```Java
import java.math.BigDecimal;

public class DoublePrecisionEx {
   public static void main(String[] args) {
      double sampleValue1 = 0.2;
      double sampleValue2 = 0.3;
      double sampleValue3 = 0.7;
      double sampleValue4 = 0.0;
      double sampleValue5 = 0.25;

      System.out.println("sampleValue1 with System.out.println " + sampleValue1);
      
      // Uses BigDecimal to print floating-point values without rounding
      System.out.println("sampleValue1 is " + new BigDecimal(sampleValue1));
      System.out.println("sampleValue2 is " + new BigDecimal(sampleValue2));
      System.out.println("sampleValue3 is " + new BigDecimal(sampleValue3));
      System.out.println("sampleValue4 is " + new BigDecimal(sampleValue4));
      System.out.println("sampleValue5 is " + new BigDecimal(sampleValue5));

      return;
   }
}
```
```
sampleValue1 with System.out.println 0.2
sampleValue1 is 0.200000000000000011102230246251565404236316680908203125
sampleValue2 is 0.299999999999999988897769753748434595763683319091796875
sampleValue3 is 0.6999999999999999555910790149937383830547332763671875
sampleValue4 is 0
sampleValue5 is 0.25
```

## 6.15 Short circuit evaluation

![Screenshot 2024-03-14 at 1 26 05 AM](https://github.com/imjustha/ComputerScience2_Java/assets/76855473/79fe31af-49e0-4ea1-9cae-27dc1ed39e17)
