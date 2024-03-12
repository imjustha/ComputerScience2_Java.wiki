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

A common error by new programmers is to write an assignment statement in reverse. Ex: numKids + numAdults = numPeople, or 9 = beansCount. Those statements won't compile, but writing numCats = numDogs in reverse will compile, leading to a hard-to-find bug.

