## 4.1 Variables and assignments (general)

### Variables and assignments

In a program, a **variable** is a named item, such as x or numPeople, used to hold a value.

An **assignment** assigns a variable with a value, such as x = 5. That assignment means x is assigned with 5, and x keeps that value during subsequent assignments, until x is assigned again.

An assignment's left side must be a variable. The right side can be an expression, so an assignment may be x = 5, y = x, or z = x + 2. The 5, x, and x + 2 are each an expression that evaluates to a value.

### = is not equals
In programming, = is an assignment of a left-side variable with a right-side value. = is NOT equality as in mathematics. Thus, x = 5 is read as "x is assigned with 5", and not as "x equals 5". When one sees x = 5, one might think of a value being put into a box.

### Assignments with variable on left and right

Because in programming = means assignment, a variable may appear on both the left and right as in x = x + 1. If x was originally 6, x is assigned with 6 + 1, or 7. The assignment overwrites the original 6 in x.

Increasing a variable's value by 1, as in x = x + 1, is common, and known as incrementing the variable.

## 4.2 Variables (int)

### Variable declarations

A variable declaration is a statement that declares a new variable, specifying the variable's name and type. Ex: int userAge; declares a new variable named userAge that can hold an integer value. The compiler allocates a memory location for userAge capable of storing an integer. Allocation is the process of determining a suitable memory location to store data like variables. Ex: In the animation below, the compiler has given userAge memory location 97, which is known as the variable's address. The choice of 97 is arbitrary and irrelevant to the programmer, but the idea that a variable corresponds to a memory location is important to understand.

When a statement that assigns a variable with a value executes, the processor writes the value into the variable's memory location. Likewise, reading a variable's value reads the value from the variable's memory location. The programmer must declare a variable before any statement that assigns or reads the variable, so that the variable's memory location is known.

### Assignment statements

An **assignment statement** assigns the variable on the left-side of the = with the current value of the right-side expression. Ex: ```numApples = 8;``` assigns numApples with the value of the right-side expression (in this case 8). assign

An **expression** may be a number like 80, a variable name like numApples, or a simple calculation like numApples + 1. Simple calculations can involve standard math operators like +, -, and *, and parentheses as in 2 * (numApples - 1). An integer like 80 appearing in an expression is known as an **integer literal.**

In the code below, litterSize is assigned with 3, and yearlyLitters is assigned with 5. Later, annualMice is assigned with the value of litterSize * yearlyLitters (3 * 5, or 15), which is then printed. Next, litterSize is assigned with 14, yearlyLitters is assigned with 10, and annualMice is assigned with their product (14 * 10, or 140), which is printed.

EX)
```Java
public class Mice {
   public static void main(String[] args) {
      int litterSize;
      int yearlyLitters;
      int annualMice;

      litterSize    = 3; // Low end of litter size range
      yearlyLitters = 5; // Low end of litters per year

      System.out.print("One female mouse may give birth to ");
      annualMice = litterSize * yearlyLitters;
      System.out.println(annualMice + " mice,");

      litterSize    = 14; // High end
      yearlyLitters = 10; // High end

      System.out.print("and up to ");
      annualMice = litterSize * yearlyLitters;
      System.out.println(annualMice + " mice, in a year.");
   }
}
```

```
One female mouse may give birth to 15 mice,
and up to 140 mice, in a year.
```

### Initializing variables

Although not required, an integer variable is often assigned an initial value when declared. Ex: ```int maxScore = 100;``` declares an int variable named maxScore with an initial value of 100.

EX)
```Java
import java.util.Scanner;

public class AgePrinter {
   public static void main(String[] args) {
      int avgLifespan = 70;
      int userAge;

      System.out.print("Enter your age: ");
      Scanner scnr = new Scanner(System.in);
      userAge = scnr.nextInt();

      System.out.println(userAge + " is a great age");
      System.out.println("Average lifespan is " + avgLifespan);
   }
}
```
```
Enter your age: 24
24 is a great age
Average lifespan is 70
```

### Assignment statement with same variable on both sides

Commonly, a variable appears on both the right and left side of the = operator. Ex: If numItems is 5, after ```numItems = numItems + 1;```executes, numItems will be 6. The statement reads the value of numItems (5), adds 1, and assigns numItems with the result of 6, which replaces the value previously held in numItems.

#### Six degrees of separation
The above example relates to the popular idea that any two people on earth are connected by just "six degrees of separation", accounting for overlapping of known-people.

### Common errors

A common error is to read a variable that has not yet been assigned a value. A programmer must ensure that a program assigns a variable with a value before reading.

A common error by new programmers is to write an assignment statement in reverse. Ex: ```numKids + numAdults = numPeople```, ```or 9 = beansCount.``` Those statements won't compile, but writing ```numCats = numDogs``` in reverse will compile, leading to a hard-to-find bug.


## 4.3 Identifiers

### Rules for identifiers

A name created by a programmer for an item like a variable or method is called an **identifier.** An identifier must:

- be a sequence of letters (a-z, A-Z), underscore (_), dollar signs ($), and digits (0-9)
- start with a letter, underscore, or dollar sign

Note that "_", called an underscore, and "$", called a dollar sign or currency symbol, are considered to be letters. A good practice followed by many Java programmers is to not use _ or $ in programmer-created identifiers.
Identifiers are **case sensitive**, meaning upper and lower case letters differ. So numCats and NumCats are different.

A **reserved word** is a word that is part of the language, like int, short, or double. A reserved word is also known as a **keyword.** A programmer cannot use a reserved word as an identifier. Many language editors will automatically color a program's reserved words. A list of reserved words appears at the end of this section.

### Style guidelines for identifiers

While various (crazy-looking) identifiers may be valid, programmers may follow identifier naming conventions (style) defined by their company, team, teacher, etc. Two common conventions for naming variables are:

- Camel case: Lower camel case abuts multiple words, capitalizing each word except the first, as in numApples or peopleOnBus.
- Underscore separated: Words are lowercase and separated by an underscore, as in num_apples or people_on_bus.

Neither convention is better. The key is to be consistent so code is easier to read and maintain.

Good practice is to create meaningful identifier names that self-describe an item's purpose. Good practice minimizes use of abbreviations in identifiers except for well-known ones like num in numPassengers. Programmers must strive to find a balance. Abbreviations make programs harder to read and can lead to confusion. Long variable names, such as averageAgeOfUclaGraduateStudent may be meaningful, but can make subsequent statements too long and thus hard to read.

## 4.4 Arithmetic expressions (general)

### Basics

An **expression** is any individual item or combination of items, like variables, literals, operators, and parentheses, that evaluates to a value, like 2 * (x + 1). A common place where expressions are used is on the right side of an assignment statement, as in y = 2 * (x + 1).

A **literal** is a specific value in code like 2. An **operator** is a symbol that performs a built-in calculation, like +, which performs addition. Common programming operators are shown below.

- +: addition
- -: subtraction
- *: multiplication
- /: division

### Evaluation of expressions

An expression evaluates to a value, which replaces the expression. Ex: If x is 5, then x + 1 evaluates to 6, and y = x + 1 assigns y with 6.

An expression is evaluated using the order of standard mathematics, such order known in programming as precedence rules, listed below.

- (): Items within parentheses are evaluated first
- unary -: - used for negation (unary minus) is next
- * / %: Next to be evaluated are *, /, and %, having equal precedence.
- + -: Finally come + and - with equal precedence.
- left-to-right: If more than one operator of equal precedence could be evaluated, evaluation occurs left to right.

### Example: Calorie expenditure

A website lists the calories expended by men and women during exercise as follows [(source)](https://web.archive.org/web/20120422154143/http://fitnowtraining.com/2012/01/formula-for-calories-burned/):

Men: Calories = [(Age × 0.2017) + (Weight × 0.09036) + (Heart Rate × 0.6309) — 55.0969] × Time / 4.184
Women: Calories = [(Age × 0.074) — (Weight × 0.05741) + (Heart Rate × 0.4472) — 20.4022] × Time / 4.184

Below are those expressions written using programming notation:

caloriesMan = ( (ageYears * 0.2017) + (weightPounds * 0.09036) + (heartBPM * 0.6309) - 55.0969 ) * timeMinutes / 4.184

caloriesWoman = ( (ageYears * 0.074) - (weightPounds * 0.05741) + (heartBPM * 0.4472) - 20.4022 ) * timeMinutes / 4.184

## 4.5 Arithmetic expressions (int)

### Expressions examples: Leasing cost

```Java
import java.util.Scanner;

/* Computes the total cost of leasing a car given the down payment,
   monthly rate, and number of months 
*/

public class CarLeaseCost {
   public static void main(String[] args) {
      Scanner scnr = new Scanner(System.in);
      int downPayment; 
      int paymentPerMonth; 
      int numMonths;
      int totalCost; // Computed total cost to be output

        
      System.out.print("Enter down payment: ");
      downPayment = scnr.nextInt();

      System.out.print("Enter monthly payment: ");
      paymentPerMonth = scnr.nextInt();

      System.out.print("Enter number of months: ");
      numMonths = scnr.nextInt();
        
      totalCost = downPayment + (paymentPerMonth * numMonths);
        
      System.out.println("Total cost: " + totalCost);
   }
}
```
```
Enter down payment: 500
Enter monthly payment: 300
Enter number of months: 60
Total cost: 18500
```

### Style: Single space around operators

A good practice is to include a single space around operators for readability, as in numItems + 2, rather than numItems+2. An exception is minus used as negative, as in: xCoord = -yCoord. Minus (-) used as negative is known as unary minus.

### Compound operators

Special operators called compound operators provide a shorthand way to update a variable, such as userAge += 1 being shorthand for userAge = userAge + 1. Other compound operators include -=, *=, /=, and %=.

### No commas allowed

Commas are not allowed in an integer literal. So 1,333,555 is written as 1333555.

## 4.6 Example: Health data

### Calculating user's age in days

The section presents an example program that computes various health related data based on a user's age using incremental development. **Incremental development** is the process of writing, compiling, and testing a small amount of code, then writing, compiling, and testing a small amount more (an incremental amount), and so on.

The initial program below calculates a user's age in days based on the user's age in years. The assignment statement ```userAgeDays = userAgeYears * 365;``` assigns userAgeDays with the product of the user's age and 365, which does not take into account leap years.

EX) Calculating user health data

```Java
import java.util.Scanner;

public class HealthData {
   public static void main(String[] args) {
      Scanner scnr = new Scanner(System.in);
      int userAgeYears;
      int userAgeDays;
      
      System.out.print("Enter your age in years: ");
      userAgeYears = scnr.nextInt();
      
      userAgeDays = userAgeYears * 365;

      System.out.println("You are " + userAgeDays + " days old.");      
   }
}
```
```
Enter your age in years: 19
You are 6935 days old.
```

### Considering leap years and calculating age in minutes

The program below extends the previous program by accounting for leap years when calculating the user's age in days. Since each leap year has one extra day, the statement ```userAgeDays = userAgeDays + (userAgeYears / 4)``` adds the number of leap years to userAgeDays. Note that the parentheses are not needed but are used to make the statement easier to read.

The program also computes and outputs the user's age in minutes.

EX) Health data: Calculating user's age in days and minutes.

```Java
import java.util.Scanner;

public class HealthData {
   public static void main(String[] args) {
      Scanner scnr = new Scanner(System.in);
      int userAgeYears;
      int userAgeDays;
      int userAgeMinutes;
      
      System.out.print("Enter your age in years: ");
      userAgeYears = scnr.nextInt();
      
      userAgeDays = userAgeYears * 365;               // Calculate days without leap years
      userAgeDays = userAgeDays + (userAgeYears / 4); // Add days for leap years
   
      System.out.println("You are " + userAgeDays + " days old.");
   
      userAgeMinutes = userAgeDays * 24 * 60;         // 24 hours/day, 60 minutes/hour
      System.out.println("You are " + userAgeMinutes + " minutes old.");
   }
}
```
```
Enter your age in years: 19
You are 6939 days old.
You are 9992160 minutes old.
```

### Estimating total heartbeats in user's lifetime

EX) Health data: Calculating total heartbeats lifetime.

```Java
import java.util.Scanner;

public class HealthData {
   public static void main(String[] args) {
      Scanner scnr = new Scanner(System.in);
      int userAgeYears;
      int userAgeDays;
      int userAgeMinutes;
      int totalHeartbeats;
      int avgBeatsPerMinute = 72;
      
      System.out.print("Enter your age in years: ");
      userAgeYears = scnr.nextInt();
      
      userAgeDays = userAgeYears * 365;               // Calculate days without leap years
      userAgeDays = userAgeDays + (userAgeYears / 4); // Add days for leap years
   
      System.out.println("You are " + userAgeDays + " days old.");
   
      userAgeMinutes = userAgeDays * 24 * 60;         // 24 hours/day, 60 minutes/hour
      System.out.println("You are " + userAgeMinutes + " minutes old.");

      totalHeartbeats = userAgeMinutes * avgBeatsPerMinute;
      System.out.println("Your heart has beat " + totalHeartbeats + " times.");
   }
}
```
```
Enter your age in years: 19
You are 6939 days old.
You are 9992160 minutes old.
Your heart has beat 719435520 times.
```

## 4.7 Floating-point numbers (double)

### Floating-point (double) variables

A floating-point number is a real number containing a decimal point that can appear anywhere (or "float") in the number. Ex: 98.6, 0.0001, or -55.667. A double variable stores a floating-point number. Ex: ```double milesTravel;``` declares a double variable.

A floating-point literal is a number with a fractional part, even if the fraction is 0, as in 1.0, 0.0, or 99.573. Good practice is to always have a digit before the decimal point, as in 0.5, since .5 might mistakenly be viewed as 5.

Scanner's nextDouble() method reads a floating-point value from input. Ex: ```currentTemp = scnr.nextDouble();``` reads a floating-point value from the input and assigns currentTemp with that value.

EX) Variables of type double: Travel time example

```Java
import java.util.Scanner;

public class TravelTime {
   public static void main(String[] args) {
      Scanner scnr = new Scanner(System.in);
      double milesTravel; // User input of miles to travel
      double hoursFly;    // Travel hours if flying those miles
      double hoursDrive;  // Travel hours if driving those miles

      System.out.print("Enter distance in miles: ");
      milesTravel = scnr.nextDouble();

      hoursFly   = milesTravel / 500.0;
      hoursDrive = milesTravel / 60.0;

      System.out.println(milesTravel + " miles would take:");
      System.out.println("   " + hoursFly + " hours to fly,");
      System.out.println("   " + hoursDrive + " hours to drive.");
   }
}
```
```
400.5 miles would take:
   0.801 hours to fly,
   6.675 hours to drive.
```

### Choosing a variable type (double vs. int)

A programmer should choose a variable's type based on the type of value held.

- Integer variables are typically used for values that are counted, like 42 cars, 10 pizzas, or -95 days.
- Floating-point variables are typically used for measurements, like 98.6 degrees, 0.00001 meters, or -55.667 degrees.
- Floating-point variables are also used when dealing with fractions of countable items, such as the average number of cars per household.

#### Floating-point for money
Some programmers warn against using floating-point for money, as in 14.53 representing 14 dollars and 53 cents, because money is a countable item (reasons are discussed further in another section). int may be used to represent cents or to represent dollars when cents are not included as for an annual salary, as in 40000 dollars, which are countable.

### Floating-point division by zero

Dividing a nonzero floating-point number by zero is undefined in regular arithmetic. Many programming languages produce an error when performing floating-point division by 0, but Java does not. Java handles this operation by producing infinity or -infinity, depending on the signs of the operands. Printing a floating-point variable that holds infinity or -infinity outputs ```Infinity``` or ```-Infinity```

If the dividend and divisor in floating-point division are both 0, the division results in a "not a number". **Not a number (NaN)*** indicates an unrepresentable or undefined value. Printing a floating-point variable that is not a number outputs ```NaN```

EX) Floating point division by zero example

```Java
import java.util.Scanner;

public class GasOilMixRatio {
   public static void main(String[] args) {
      Scanner scnr = new Scanner(System.in);
      double gasVolume;
      double oilVolume;
      double mixRatio;
   
      System.out.print("Enter gas volume: ");
      gasVolume = scnr.nextDouble();

      System.out.print("Enter oil volume: ");
      oilVolume = scnr.nextDouble();

      mixRatio = gasVolume / oilVolume;
   
      System.out.print("Gas to oil mix ratio is " + mixRatio + ":1");
   }
}
```
```
Enter gas volume: 10.5
Enter oil volume: 0.0
Gas to oil mix ratio is Infinity:1
```

### Manipulating floating-point output

The syntax for outputting the double myFloat with two digits after the decimal point is ```System.out.printf("%.2f", myFloat);```

When outputting a certain number of digits after the decimal using printf(), Java rounds the last output digit, but the floating-point value remains the same. Manipulating how numbers are output is discussed in detail elsewhere.

## 4.8 Scientific notation for floating-point literals

EX) Calculating atoms of gold

```Java
import java.util.Scanner;

public class GoldAtoms {
   public static void main(String[] args) {
      Scanner scnr = new Scanner(System.in);
      double avogadrosNumber = 6.02e23; // Approximation of atoms per mole  
      double gramsPerMoleGold = 196.9665;
      double gramsGold;
      double atomsGold;
   
      System.out.print("Enter grams of gold: ");
      gramsGold = scnr.nextDouble();
   
      atomsGold = gramsGold / gramsPerMoleGold * avogadrosNumber;
   
      System.out.print(gramsGold + " grams of gold contains ");
      System.out.println(atomsGold + " atoms");
   } 
}
```
```
Enter grams of gold: 4.5
4.5 grams of gold contains 1.375360784701967E22 atoms
```

## 4.9 Constant variables

An initialized variable whose value cannot change is called a constant variable. A constant variable is also known as a final variable

EX) Final variable example: Lightning distance.
```Java
import java.util.Scanner;

// Estimates distance of lightning based on seconds
// between lightning and thunder

public class LightningDist {
   public static void main(String[] args) {
      Scanner scnr = new Scanner(System.in);
      final double SPEED_OF_SOUND   = 761.207; // Miles/hour (sea level)
      final double SECONDS_PER_HOUR = 3600.0;  // Secs/hour
      double secondsBetween;
      double timeInHours;
      double distInMiles;

      System.out.println("Enter seconds between");
      System.out.print("lightning strike and thunder: ");
      secondsBetween = scnr.nextDouble();

      timeInHours = secondsBetween / SECONDS_PER_HOUR;
      distInMiles = SPEED_OF_SOUND * timeInHours;

      System.out.println("Lightning strike was approximately");
      System.out.println(distInMiles + " miles away.");
   }
}
```
```
Enter seconds between
lightning strike and thunder: 7
Lightning strike was approximately
1.4801247222222222 miles away.

...

Enter seconds between
lightning strike and thunder: 1
Lightning strike was approximately
0.2114463888888889 miles away.
```

## 4.10 Using math methods

### Basics

The Math class is part of Java's standard language package, so no import is required.

EX) Using a Math method
```Java
import java.util.Scanner;

public class CalcSquareSide {
 public static void main(String[] args) {
    double sideSquare;
    double areaSquare = 49.0;

    sideSquare = Math.sqrt(areaSquare); // 7.0

    System.out.print("Square root of " + areaSquare);
    System.out.println(" is " + sideSquare);
 }
}
```

- sqrt(x): Square root of x
- pow(x, y): Power x^y
- abs(x): Absolute value of x

### Example: Mass growth
```Java
import java.util.Scanner;

public class MassGrowth {
   public static void main(String[] args) {
      Scanner scnr = new Scanner(System.in);
      double initMass;   // Initial mass of a substance
      double growthRate; // Annual growth rate
      double yearsGrow;  // Years of growth
      double finalMass;  // Final mass after those years

      System.out.print("Enter initial mass: ");
      initMass = scnr.nextDouble();

      System.out.print("Enter growth rate (Ex: 0.05 is 5%/year): ");
      growthRate = scnr.nextDouble();

      System.out.print("Enter years of growth: ");
      yearsGrow = scnr.nextDouble();

      finalMass = initMass * Math.pow(1.0 + growthRate, yearsGrow);
      // Ex: Rate of 0.05 yields initMass * 1.05^yearsGrow
   
      System.out.print(" Final mass after " + yearsGrow);
      System.out.println(" years is: " + finalMass);
   }
}
```
```
Enter initial mass: 10000
Enter growth rate (Ex: 0.05 is 5%/year): 0.06
Enter years of growth: 20
 Final mass after 20.0 years is: 32071.35472212848

...

Enter initial mass: 10000
Enter growth rate (Ex: 0.05 is 5%/year): 0.4
Enter years of growth: 10
 Final mass after 10.0 years is: 289254.6549759998
```

### Division and modulo example: Minutes to hours/minutes

```Java
import java.util.Scanner;

public class TimeConverter {
   public static void main(String[] args) {
      Scanner scnr = new Scanner(System.in);
      int userMinutes; // User input: Minutes
      int outHours;    // Output hours
      int outMinutes;  // Output minutes (remaining)

      System.out.print("Enter minutes: ");
      userMinutes = scnr.nextInt();

      outHours   = userMinutes / 60;
      outMinutes = userMinutes % 60;

      System.out.print(userMinutes  + " minutes is ");
      System.out.print(outHours     + " hours and ");
      System.out.println(outMinutes + " minutes.");
   }
}
```
```
Enter minutes:  367
367 minutes is 6 hours and 7 minutes.

...

Enter minutes:  180
180 minutes is 3 hours and 0 minutes.
```

### Modulo examples

#### Random number in range

- randNum % 10
  - Yields 0 - 9: Possible remainders are 0, 1, ..., 8, 9. Remainder 10 is not possible: Ex: 19 % 10 is 9, but 20 % 10 is 0.
- randNum % 51
  - Yields 0 - 50: Note that % 50 would yield 0 - 49.
- (randNum % 9) + 1
  - Yields 1 - 9: The % 9 yields 9 possible values 0 - 8, so the + 1 yields 1 - 9.
- (randNum % 11) + 20
  - Yields 20 - 30: The % 11 yields 11 possible values 0 - 10, so the + 20 yields 20 - 30.

#### Getting digits

Given a number, % and / can be used to get each digit. For a 3-digit number userVal like 927:
```
onesDigit     = userVal % 10;    // Ex: 927 % 10 is 7. 
tmpVal        = userVal / 10;

tensDigit     = tmpVal % 10;     // Ex: tmpVal = 927 / 10 is 92. Then 92 % 10 is 2.
tmpVal        = tmpVal / 10;

hundredsDigit = tmpVal % 10;     // Ex: tmpVal = 92 / 10 = 9. Then 9 % 10 is 9.
```

#### Get prefix of a phone number

Given a 10-digit phone number stored as an integer, % and / can be used to get any part, such as the prefix. For phoneNum = 1365551212 (whose prefix is 555):
```
tmpVal = phoneNum / 10000; // / 10000 shifts right by 4, so 136555. 
prefixNum = tmpVal % 1000; // % 1000 gets the right 3 digits, so 555.
```

Dividing by a power of 10 shifts a value right. 321 / 10 is 32. 321 / 100 is 3.

% by a power of 10 gets the rightmost digits. 321 % 10 is 1. 321 % 100 is 21.

## 4.12 Type conversions

### Type conversions

A calculation sometimes must mix integer and floating-point numbers. For example, given that about 50.4% of human births are males, then 0.504 * numBirths calculates the number of expected males in numBirths births. If numBirths is an int variable (int because the number of births is countable), then the expression combines a floating-point and integer.

A type conversion is a conversion of one data type to another, such as an int to a double. The compiler automatically performs several common conversions between int and double types, such automatic conversions are known as implicit conversion.

For an arithmetic operator like + or *, if either operand is a double, the other is automatically converted to double, and then a floating-point operation is performed.
For assignments, the right side type is converted to the left side type if the conversion is possible without loss of precision.
int-to-double conversion is straightforward: 25 becomes 25.0.

double-to-int conversion may lose precision, so is not automatic.

### Type casting

Ex: If a program needs a floating-point result from dividing two integers, then at least one of the integers needs to be converted to double so floating-point division is performed. Otherwise, integer division is performed, evaluating to only the quotient and ignoring the remainder. A **type cast** explicitly converts a value of one type to another type.

EX)
```Java
import java.util.Scanner;

public class KidsPerFamily {
   public static void main(String[] args) {
      int kidsInFamily1;       // Should be int, not double
      int kidsInFamily2;       // (know anyone with 2.3 kids?)
      int numFamilies; 

      double avgKidsPerFamily; // Expect fraction, so double

      kidsInFamily1 = 3;
      kidsInFamily2 = 4;
      numFamilies = 2; 

      avgKidsPerFamily = (double)(kidsInFamily1 + kidsInFamily2) 
                         / (double)numFamilies;

      System.out.println("Average kids per family: " + avgKidsPerFamily);
   }
}
```
```
Average kids per family: 3.5
```

### Common errors

EX)
```Java
import java.util.Scanner;

public class KidsPerFamilyBad {
   public static void main(String[] args) {
      int kidsInFamily1;       // Should be int, not double
      int kidsInFamily2;       // (know anyone with 2.3 kids?)
      int numFamilies; 

      double avgKidsPerFamily; // Expect fraction, so double

      kidsInFamily1 = 3;
      kidsInFamily2 = 4;
      numFamilies = 2; 

      avgKidsPerFamily = (kidsInFamily1 + kidsInFamily2) / numFamilies;

      // Should be 3.5, but is 3 instead
      System.out.println("Average kids per family: " + avgKidsPerFamily);
   }
}
```
```
Average kids per family: 3.0
```

## 4.13 Binary

Normally, a programmer can think in terms of base ten numbers. However, a compiler must allocate some finite quantity of bits (e.g., 32 bits) for a variable, and that quantity of bits limits the range of numbers that the variable can represent. Thus, some background on how the quantity of bits influences a variable's number range is helpful.

Because each memory location is composed of bits (0s and 1s), a processor stores a number using base 2, known as a binary number.

For a number in the more familiar base 10, known as a decimal number, each digit must be 0-9 and each digit's place is weighed by increasing powers of 10.

![Screenshot 2024-03-13 at 9 28 28 AM](https://github.com/imjustha/ComputerScience2_Java/assets/76855473/81785676-ab0d-41df-b481-c3d069cb12e5)
![Screenshot 2024-03-13 at 9 28 40 AM](https://github.com/imjustha/ComputerScience2_Java/assets/76855473/157d7c31-1e0a-4426-ab5c-af0597c72d8a)


## 4.14 Characters 

### Basics

A variable of char type, as in ```char myChar;``` A character literal is surrounded with single quotes, as in ```myChar = 'm';```

EX)
```Java
public class CharArrow {
   public static void main(String[] args) {
      char arrowBody;
      char arrowHead;

      arrowBody = '-';
      arrowHead = '>';

      System.out.println(arrowHead);
      System.out.println("" + arrowBody + arrowBody + arrowBody + arrowHead);

      arrowBody = 'o';

      System.out.println("" + arrowBody + arrowBody + arrowBody + arrowHead);
   }
}
```
```
>
--->
ooo>
```

### Getting a character from input

Java does not have a method for getting one character from input. Instead, the following sequence can be used: ```myChar = scnr.next().charAt(0);```

EX)
```Java
import java.util.Scanner;

public class ArrowChars {
   public static void main(String[] args) {
      Scanner scnr = new Scanner(System.in);
      char bodyChar;
      char headChar;

      System.out.print("Enter two characters: ");
      bodyChar = scnr.next().charAt(0);
      headChar = scnr.next().charAt(0);

      // Output arrow body then head
      System.out.print(bodyChar);
      System.out.print(bodyChar);
      System.out.print(bodyChar);
      System.out.println(headChar);
   }
}
```
```
Enter two characters: - >
--->
...
Enter two characters:      *     /
***/
```

### Escape sequences

|Escape sequence|Char|
|---------------|----|
|\n             |newline|
|\t             |tab|
|\'             |single quote|
|\"             |double quote|
|\\             |backslash|

## 4.15 Strings

### Strings and string literals

A string is a sequence of characters. A string literal surrounds a character sequence with double quotes, as in "Hello", "52 Main St.", or "42", vs.

### String variables and assignments

An object consists of some internal data items plus operations that can be performed on that data. Ex: ```String movieTitle = "Frozen";```

A programmer can assign a String variable with a string literal, which creates a new String object. Ex: ```movieTitle = "The Martian";```

Assigning one String variable to another String variable causes both variables to refer to the same String, and does not create a new String. Ex: ```movieTitle = favoriteMovie;``` assigns favoriteMovie's reference to movieTitle.

can initialize a string variable during declaration, as in ```String firstMonth = "January";```

EX)
```Java
public class SentenceFromStrings {
   public static void main(String[] args) {
      String sentenceSubject;
      String sentenceVerb;
      String sentenceObject = "an apple";

      sentenceSubject = "boy";
      sentenceVerb = "ate";

      System.out.print("A ");
      System.out.print(sentenceSubject + " ");
      System.out.print(sentenceVerb + " ");
      System.out.println(sentenceObject + ".");
   }
}
```
```
A boy ate an apple.
```

### Getting a string (without) whitespaces from input

A whitespace character is a character used to represent horizontal and vertical spaces in text, and includes spaces, tabs, and newline characters. Ex: "Oh my goodness!" has two whitespace characters

```userString = scnr.next();``` this approach automatically skips initial whitespace, then gets characters until the next whitespace is seen.

EX) Word game

```Java
userString = scnr.next()import java.util.Scanner;

/* A game inspired by "Mad Libs" where user enters nouns,
   verbs, etc., and then a story using those words is output.
*/

public class StoryGame {
   public static void main(String[] args) {
      Scanner scnr = new Scanner(System.in);
      String wordRelative;
      String wordFood;
      String wordAdjective;
      String wordTimePeriod;

      // Get user's words
      System.out.println("Provide input without spaces.");

      System.out.println("Enter a kind of relative: ");
      wordRelative = scnr.next();

      System.out.println("Enter a kind of food: ");
      wordFood = scnr.next();

      System.out.println("Enter an adjective: ");
      wordAdjective = scnr.next();

      System.out.println("Enter a time period: ");
      wordTimePeriod = scnr.next();

      // Tell the story
      System.out.println();
      System.out.print  ("My " + wordRelative);
      System.out.println(" says eating " + wordFood);
      System.out.println("will make me more " + wordAdjective + ",");
      System.out.println("so now I eat it every " + wordTimePeriod + ".");
   }
}
```
```
Provide input without spaces.
Enter a kind of relative: 
mother
Enter a kind of food: 
apples
Enter an adjective: 
loud
Enter a time period: 
week

My mother says eating apples
will make me more loud,
so now I eat it every week.
```

### Getting a string (with) whitespace from input

The method ```scnr.nextLine()``` gets all remaining text on the current input line, up to the next newline character

EX)
```Java
import java.util.Scanner;

public class NameWelcome {
    public static void main(String[] args) {
        Scanner scnr = new Scanner(System.in);
        String firstName;
        String lastName;
     
        System.out.println("Enter first name: ");
        firstName = scnr.nextLine(); // Gets entire line up to ENTER
        
        System.out.println("Enter first name: ");
        lasttName = scnr.nextLine(); // Gets entire line up to ENTER

        System.out.println();
        System.out.println("Welcome " + firstName + " " + lastName + "!");
        System.out.println("May I call you " + firstName + "?");
    }
}
```
```
Enter first name: 
Betty Sue
Enter last name: 
McKay

Welcome Betty Sue McKay!
May I call you Betty Sue?
````

## 4.18 Random numbers

### Generating a random number

EX)
```Java
import java.util.Random;

public class ThreeRandomValues {
    public static void main(String[] args){
        Random randGen = new Random(); // new random number generator
        
        System.out.println(randGen.nextInt());
        System.out.println(randGen.nextInt());
        System.out.println(randGen.nextInt());
    }
}
```
```
959650663
324135575
1735989143
```

### Specific ranges

EX)
```Java
import java.util.Random;

public class SeatSwap {
   public static void main(String[] args) {
      Random randGen = new Random();
      int rowNumL;
      int colNumL;
      int rowNumR;
      int colNumR;

      // Switch a student
      // from a random seat on the left  (cols  1 to 15)
      //   to a random seat on the right (cols 16 to 30)
      // Seat rows are 1 to 20

      rowNumL = randGen.nextInt(20) + 1;  // 1 to 20
      colNumL = randGen.nextInt(15) + 1;  // 1 to 15

      rowNumR = randGen.nextInt(20) + 1;  // 1 to 20
      colNumR = randGen.nextInt(15) + 16; // 16 to 30

      System.out.print("Move from ");
      System.out.print("row " + rowNumL + " col " + colNumL);
      System.out.print(" to ");
      System.out.println("row " + rowNumR + " col " + colNumR);
   }
}
```
```
Move from row 7 col 6 to row 8 col 16
```

### Pseudo-random

A programmer can specify the seed when the Random object is created, as in Random ```randGen = new Random(5);``` or using the setSeed() method, as in ```randGen.setSeed(5);``` With a specific seed, each program run will yield the same sequence of pseudo-random numbers.

EX)
```Java
import java.util.Random;

public class SeededRandomValues {
   public static void main(String[] args) {
      Random randGen = new Random(15);  // Seed with 15

      System.out.println(randGen.nextInt());
      System.out.println(randGen.nextInt());
      System.out.println(randGen.nextInt());
   }
}
```
```
-1159716814
-898526952
453225476


(next run)


-1159716814
-898526952
453225476
```