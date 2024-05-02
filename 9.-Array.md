## 9.1 Array concept (general)

A typical variable stores one data item, like the number 59 or the character 'a'. Instead, sometimes a list of data items should be stored. Ex: A program recording points scored in each quarter of a basketball game needs a list of 4 numbers. Requiring a programmer to declare 4 variables is annoying; 200 variables would be ridiculous. An **array** is a special variable having one name, but storing a list of data items, with each item being directly accessible. Some languages use a construct similar to an array called a **vector**. Each item in an array is known as an **element.**

In an array, each element's location number is called the index, myArray[2] has index 2. An array's key feature is that the index enables direct access to any element, as in myArray[2]; different languages may use different syntax, like myArray(3) or myVector.at(3). In many languages, indices start with 0 rather than 1, so an array with 4 elements has indices 0, 1, 2, and 3.

## 9.2 Arrays

#### **Array declarations and accessing elements**

A programmer commonly needs to maintain a list of items, just as people often maintain lists of items like a grocery list or a course roster. An array is an ordered list of items of a given data type. Each item in an array is called an element.

```dataType[] arrayName = new dataType[numElements];```

The array declaration uses [ ] symbols after the data type to indicate that the variable is an array reference. An **array reference** variable can refer to arrays of various sizes. The **new** keyword creates space in memory to store the array with the specific number of elements. The array reference variable is assigned to refer to that newly allocated array. Ex: ```int[] gameScores = new int[4];``` declares an array reference variable gameScores, allocates an array of four integers, and assigns gameScores to refer to the allocated array.

Terminology note: [ ] are **brackets.** { } are **braces.** In an array access, the number in brackets is called the **index** of the corresponding element. The first array element is at index 0.

#### Separate array reference declaration and array allocation
A programmer can declare an array reference variable without allocating the array at that time and later assign the variable with an allocated array.
```Java
int[] gameScores;

...

gameScores = new int[4];
```
If the size of an array is known, good practice is to combine the array reference variable declaration with the array allocation.


#### Using an expression for an array index

A powerful aspect of arrays is that the index is an expression. Ex: userNums[i] uses the value held in the int variable i as the index. As such, an array is useful to easily lookup the Nth item in a list.

An array's index must be an integer type. The array index cannot be a floating-point type, even if the value is 0.0, 1.0, etc.

The program below allows a user to print the age of the Nth oldest known person to have ever lived. The program quickly accesses the Nth oldest person's age using ```oldestPeople[nthPerson - 1]``` Note that the index is ```nthPerson - 1``` rather than just ```nthPerson``` because an array's indices start at 0, so the 1st age is at index 0, the 2nd at index 1, etc.

####  Array's nth element can be directly accessed using [n-1]: Oldest people program.
```Java
import java.util.Scanner;

public class OldestPeople {
   public static void main(String[] args) {
      Scanner scnr = new Scanner(System.in);
      int[] oldestPeople = new int[5]; 
      int nthPerson;                   // User input, Nth oldest person

      oldestPeople[0] = 122; // Died 1997 in France
      oldestPeople[1] = 119; // Died 1999 in U.S.
      oldestPeople[2] = 117; // Died 1993 in U.S.
      oldestPeople[3] = 117; // Died 1998 in Canada
      oldestPeople[4] = 116; // Died 2006 in Ecuador

      System.out.print("Enter N (1-5): ");
      nthPerson = scnr.nextInt();

      if ((nthPerson >= 1) && (nthPerson <= 5)) {
         System.out.print("The " + nthPerson + "th oldest person lived ");
         System.out.println(oldestPeople[nthPerson - 1] + " years.");
      }
   }
}
```
```
Enter N (1-5): 1
The 1th oldest person lived 122 years.

...

Enter N (1-5): 4
The 4th oldest person lived 117 years.

...

Enter N (1-5): 9

...

Enter N (1-5): 0

...

Enter N (1-5): 5
The 5th oldest person lived 116 years.
```

#### Loops and arrays

A key advantage of arrays becomes evident when used in conjunction with loops. The program below uses a loop to allow a user to enter 8 integer values, storing those values in an array, and then printing those 8 values.

An array's **length** property, accessed by appending .length after the array's name, indicates the number of array elements. Ex: In the program below, ```userVals.length``` is 8 because the array was allocated with 8 elements.

#### Arrays combined with loops are powerful together: User-entered numbers.
```Java
import java.util.Scanner;

public class ArrayPrinter {
   public static void main(String[] args) {
      Scanner scnr = new Scanner(System.in);
      final int NUM_ELEMENTS = 8;             // Number of elements in array
      int[] userVals = new int[NUM_ELEMENTS]; // User numbers
      int i;                                  // Loop index

      System.out.println("Enter " + NUM_ELEMENTS + " integer values...");
      for (i = 0; i < userVals.length; ++i) {
         userVals[i] = scnr.nextInt();
         System.out.println("Value: " + userVals[i]);
      }
      
      System.out.print("You entered: ");
      for (i = 0; i < userVals.length; ++i) {
         System.out.print(userVals[i] + " ");
      }
      System.out.println();
   }
}
```
```
Enter 8 integer values...
Value: 5
Value: 99
Value: -1
Value: -44
Value: 8
Value: 555555
Value: 0
Value: 2
You entered: 5 99 -1 -44 8 555555 0 2
```

#### Array initialization

An array's elements are automatically initialized to default values when using the new keyword to initialize the array reference. The default value for elements of integer and floating-point data types is zero, and the default value for boolean elements is false. For information on default values of other data types, see The Java Language Specification.

A programmer may initialize an array's elements with non-default values by specifying the initial values in braces {} separated by commas. Ex: ```int[] myArray = {5, 7, 11};``` creates an array of three integer elements with values 5, 7, and 11. Such array initialization does not require the use of the new keyword, because the array's size is automatically set to the number of elements within the braces. For larger arrays, initialization may be done by first defining the array, and then using a loop to assign array elements.

## 9.4 Iterating through arrays

### Iterating through an array using loops
Iterating through arrays using loops is commonplace and is an important programming skill to master.

Because array indices are numbered 0 to N - 1 rather than 1 to N, programmers commonly use this for loop structure:
```Java
// Iterating through myArray
for (i = 0; i < myArray.length; ++i) {
   // Loop body accessing myArray[i]
}
```

Note that index variable i is initialized to 0, and the loop expression is i < myArray.length rather than i <= myArray.length. If N were 5, the loop's iterations would set i to 0, 1, 2, 3, and 4, for a total of 5 iterations. The benefit of the loop structure is that each array element is accessed as myArray[i] rather than the more complex myArray[i - 1].

### Determining a quantity about an array's items

Iterating through an array example: Program that computes the sum of an array's elements.
```Java
import java.util.Scanner;

public class ArraySum {
   public static void main(String[] args) {
      Scanner scnr = new Scanner(System.in);
      final int NUM_ELEMENTS = 8;             // Number of elements
      int[] userVals = new int[NUM_ELEMENTS]; // User numbers
      int i;                                  // Loop index
      int sumVal;                             // For computing sum

      // Prompt user to populate array
      System.out.println("Enter " + NUM_ELEMENTS + " integer values...");
      
      for (i = 0; i < userVals.length; ++i) {
         userVals[i] = scnr.nextInt();
         System.out.println("Value: " + userVals[i]);
      }

      // Determine sum
      sumVal = 0;
      for (i = 0; i < userVals.length; ++i) {
         sumVal = sumVal + userVals[i];
      }
      System.out.println("Sum: " + sumVal);
   }
}
```
```
Enter 8 integer values...
Value: 3
Value: 5
Value: 234
Value: 346
Value: 234
Value: 73
Value: 26
Value: -1
Sum: 920

...

Enter 8 integer values...
Value: 3
Value: 5
Value: 234
Value: 346
Value: 234
Value: 73
Value: 26
Value: 1
Sum: 922
```

### Finding the maximum value in an array

Iterating through an array example: Program that finds the max item.
```Java
import java.util.Scanner;

public class ArrayMax {
   public static void main(String[] args) {
      Scanner scnr = new Scanner(System.in);
      final int NUM_ELEMENTS = 8;             // Number of elements
      int[] userVals = new int[NUM_ELEMENTS]; // Array of user numbers
      int i;                                  // Loop index
      int maxVal;                             // Computed max

      // Prompt user to populate array
      System.out.println("Enter " + NUM_ELEMENTS + " integer values...");
      
      for (i = 0; i < userVals.length; ++i) {
         userVals[i] = scnr.nextInt();
         System.out.println("Value: " + userVals[i]);
      }

      // Determine largest (max) number
      maxVal = userVals[0];                   // Largest so far
      
      for (i = 0; i < userVals.length; ++i) {
         if (userVals[i] > maxVal) {
            maxVal = userVals[i];
         }
      }
      System.out.println("Max: " + maxVal);
   }
}
```
```
Enter 8 integer values...
Value: 3
Value: 5
Value: 23
Value: -1
Value: 456
Value: 1
Value: 6
Value: 83
Max: 456

...

Enter 8 integer values...
Value: -5
Value: -10
Value: -44
Value: -2
Value: -27
Value: -9
Value: -27
Value: -9
Max: -2
```

### Common error: Accessing out of range array element

A common error is to try to access an array with an index that is out of the array's index range. Ex: Trying to access highScores[8] when highScores's valid indices are 0-7. Care should be taken whenever a user enters a number that is then used as an array index, and when using a loop index as an array index also, to ensure the index is within the array's valid index range. Checking whether an array index is in range is very important. Trying to access an array with an out-of-range index results in a runtime error that causes the program to terminate.

## 9.5 Multiple arrays

Programmers commonly use multiple same-sized arrays to store related lists. The program below maintains a list of letter weights in ounces, and another list indicating the corresponding postage cost for first class mail (usps.com).

The ```if (userLetterWeight <= letterWeights[i])``` statement compares the user-entered letter weight with the current element in the letterWeights array. If the entered weight is less than or equal to the current element in the letterWeights array, the program prints the element in postageCosts at the same index.

The loop's expression ```(i < letterWeights.length) && (!foundWeight)``` depends on the value of the variable foundWeight. This expression prevents the loop from iterating through the entire array once the correct letter weight has been found. Omitting the check for found from the loop expression would result in an incorrect output; the program would incorrectly print the postage cost for all letter weights greater than the user's letter weight.

Multiple array example: Letter postage cost program.
```Java
import java.util.Scanner;
 
public class PostageCalc {
   public static void main (String [] args) {
      Scanner scnr = new Scanner(System.in);
      // Weights in ounces
      double[] letterWeights = {1.0, 2.0, 3.0, 3.5, 4.0, 5.0, 6.0,
                                7.0, 8.0, 9.0, 10.0, 11.0, 12.0, 13.0};
      // Costs in cents (usps.com 2017)
      int[] postageCosts = {49, 70, 91, 112, 161, 182, 203,
                            224, 245, 266, 287, 308, 329, 350};
      double userLetterWeight;
      boolean foundWeight;
      int i;
 
      // Prompt user to enter letter weight
      System.out.print("Enter letter weight (in ounces): ");
      userLetterWeight = scnr.nextDouble();
 
      // Postage costs is based on smallest letter weight greater than
      // or equal to mailing letter weight
      foundWeight = false;
 
      for (i = 0; (i < letterWeights.length) && (!foundWeight); ++i) {
         if( userLetterWeight <= letterWeights[i] ) {
            foundWeight = true;
            System.out.print("Postage for USPS first class mail is ");
            System.out.print(postageCosts[i]);
            System.out.println(" cents");
         }
      }
 
      if( !foundWeight ) {
         System.out.println("Letter is too heavy for USPS " +
                            "first class mail.");
      }
   }
}
```
```
Enter letter weight (in ounces): 3
Postage for USPS first class mail is 91 cents

...

Enter letter weight (in ounces): 9.5
Postage for USPS first class mail is 287 cents

...

Enter letter weight (in ounces): 16
Letter is too heavy for USPS first class mail.
```

## 9.7 Using a loop to modify or copy an array
### Modifying array elements
Modifying an array during iteration example: Converting negatives to 0 program.
```Java
import java.util.Scanner;

public class NegativeToZero {
   public static void main(String[] args) {
      Scanner scnr = new Scanner(System.in);
      final int NUM_ELEMENTS = 8;             // Number of elements
      int[] userVals = new int[NUM_ELEMENTS]; // User numbers
      int i;                                  // Loop index

      // Prompt user to input values
      System.out.println("Enter " + NUM_ELEMENTS + " integer values...");
      for (i = 0; i < userVals.length; ++i) {
         System.out.print("Value: ");
         userVals[i] = scnr.nextInt();
      }

      // Convert negatives to 0
      for (i = 0; i < userVals.length; ++i) {
         if (userVals[i] < 0) {
            userVals[i] = 0;
         }
      }

      // Print numbers
      System.out.print("New numbers: ");
      for (i = 0; i < userVals.length; ++i) {
         System.out.print(userVals[i] + " ");
      }
   }
}
```
```
Enter 8 integer values...
Value: 5
Value: 67
Value: -5
Value: -4
Value: 5
Value: 6
Value: 6
Value: 4
New numbers: 5 67 0 0 5 6 6 4
```

### Copying an array

Array copying: Converting negatives to 0 program.
```Java
import java.util.Scanner;

public class NegativeToZeroCopy {
   public static void main(String[] args) {
      Scanner scnr = new Scanner(System.in);
      final int NUM_ELEMENTS = 8;               // Number of elements
      int[] userVals = new int[NUM_ELEMENTS];   // User numbers
      int[] copiedVals = new int[NUM_ELEMENTS]; // New numbers
      int i;                                    // Loop index

      // Prompt user for input values
      System.out.println("Enter " + NUM_ELEMENTS + " integer values...");
      for (i = 0; i < userVals.length; ++i) {
         System.out.print("Value: ");
         userVals[i] = scnr.nextInt();
      }

      // Convert nums to newNums
      for (i = 0; i < userVals.length; ++i) {
         copiedVals[i] = userVals[i];
      }

      // Convert negatives to 0
      for (i = 0; i < copiedVals.length; ++i) {
         if (copiedVals[i] < 0) {
            copiedVals[i] = 0;
         }
      }

      // Print numbers
      System.out.println("\nOriginal and new values: ");
      for (i = 0; i < userVals.length; ++i) {
         System.out.println(userVals[i] + " became " + copiedVals[i]);
      }
      System.out.println();
   }
}
```
```
Enter 8 integer values...
Value: 12
Value: -5
Value: 34
Value: 75
Value: -14
Value: 33
Value: 12
Value: -104

Original and new values: 
12 became 12
-5 became 0
34 became 34
75 became 75
-14 became 0
33 became 33
12 became 12
-104 became 0
```

## 9.8 Debugging example: Reversing an array
A common array modification is to reverse an array's elements. One way to accomplish this goal is to perform a series of swaps. For example, starting with an array of numbers 10 20 30 40 50 60 70 80, we could first swap the first item with the last item, yielding 80 20 30 40 50 60 70 10. We could next swap the second item with the second-to-last item, yielding 80 70 30 40 50 60 20 10. The next swap would yield 80 70 60 40 50 30 20 10, and the last would yield 80 70 60 50 40 30 20 10.

With this basic idea of how to reverse an array, we can attempt to write a program to carry out such reversal. Below we develop such a program but we make common mistakes along the way, to aid learning from examples of what not to do.

A first attempt to write a program that reverses an array appears below:

First program attempt to reverse array: Invalid access out of array bounds.
```Java
import java.util.Scanner;

public class ArrayReverseElem {
   public static void main(String[] args) {
      Scanner scnr = new Scanner(System.in);
      final int NUM_ELEMENTS = 8;             // Number of elements
      int[] userVals = new int[NUM_ELEMENTS]; // User numbers
      int i;                                  // Loop index

      // Prompt user to input values
      System.out.println("Enter " + NUM_ELEMENTS
              + " integer values...");
      for (i = 0; i < userVals.length; ++i) {
         System.out.print("Value: ");
         userVals[i] = scnr.nextInt();
      }

      // Reverse array's elements
      for (i = 0; i < userVals.length; ++i) {
         userVals[i] = userVals[userVals.length - i]; // Swap
      }

      // Print numbers
      System.out.print("\nNew values: ");
      for (i = 0; i < userVals.length; ++i) {
         System.out.print(userVals[i] + " ");
      }
   }
}
```
```
Enter 8 integer values...
Value: 10
Value: 20
Value: 30
Value: 40
Value: 50
Value: 60
Value: 70
Value: 80
Exception in thread "main" java.lang.ArrayIndexOutOfBoundsException: 8
        at javaapplication1.ArrayReverseElem.main(ArrayReverseElem.java:22)
```

Something went wrong: The program did not reverse the array, and an array-index-out-of-bounds exception occurred. Let's try to find the code that caused the problem.

The first and third for loops are fairly standard, so let's initially focus attention on the middle for loop that does the reversing. The swap statement inside that loop is ```userVals[i] = userVals[userVals.length - i].``` When i is 0, the statement will execute ```userVals[0] = userVals[8];```. However, userVals has size 8 and thus valid indices are 0..7. userVals[8] does not exist. The program should actually swap elements 0 and 7, then 1 and 6, etc. Thus, let's change the right-side index to ```userVals.length - 1 - i```. The revised program is shown below.

Next program attempt to reverse an array: Doesn't reverse properly; we forgot to swap.
```
import java.util.Scanner;

public class ArrayReverseElem {
   public static void main(String[] args) {
      Scanner scnr = new Scanner(System.in);
      final int NUM_ELEMENTS = 8;             // Number of elements
      int[] userVals = new int[NUM_ELEMENTS]; // User numbers
      int i;                                  // Loop index

      // Prompt user to input values
      System.out.println("Enter " + NUM_ELEMENTS
              + " integer values...");
      for (i = 0; i < userVals.length; ++i) {
         System.out.print("Value: ");
         userVals[i] = scnr.nextInt();
      }

      // Reverse array's elements
      for (i = 0; i < userVals.length; ++i) {
         userVals[i] = userVals[userVals.length - 1 - i]; // Swap
      }

      // Print numbers
      System.out.print("\nNew values: ");
      for (i = 0; i < userVals.length; ++i) {
         System.out.print(userVals[i] + " ");
      }
   }
}
```
```
Enter 8 integer values...
Value: 10
Value: 20
Value: 30
Value: 40
Value: 50
Value: 60
Value: 70
Value: 80

New values: 80 70 60 50 50 60 70 80
```
The last four elements are still wrong. To determine what went wrong, we can manually (i.e., on paper) trace the loop's execution.

- i is 0: userVals[0] = userVals[7]. Array now: 80 20 30 40 50 60 70 80.
- i is 1: userVals[1] = userVals[6]. Array now: 80 70 30 40 50 60 70 80.
- i is 2: userVals[2] = userVals[5]. Array now: 80 70 60 40 50 60 70 80.
- i is 3: userVals[3] = userVals[4]. Array now: 80 70 60 50 50 60 70 80.
- i is 4: userVals[4] = userVals[3]. Array now: 80 70 60 50 50 60 70 80. Uh-oh, where did 40 go?
We failed to actually swap the array elements, instead the code just copies values in one direction. We need to add code to properly swap. We add a variable tempVal to temporarily hold userVals[i] so we don't lose that element's value.

Program with proper swap: However, the program's output shows the array doesn't change.
```Java
import java.util.Scanner;

public class ArrayReverseElem {
   public static void main(String[] args) {
      Scanner scnr = new Scanner(System.in);
      final int NUM_ELEMENTS = 8;             // Number of elements
      int[] userVals = new int[NUM_ELEMENTS]; // User numbers
      int i;                                  // Loop index
      int tempVal;                            // Temp variable for swapping

      // Prompt user to input values
      System.out.println("Enter " + NUM_ELEMENTS
              + " integer values...");
      for (i = 0; i < userVals.length; ++i) {
         System.out.print("Value: ");
         userVals[i] = scnr.nextInt();
      }

      // Reverse array's elements
      for (i = 0; i < userVals.length; ++i) {
         tempVal = userVals[i];                        // Temp for swap
         userVals[i] = userVals[userVals.length - 1 - i]; // First part of swap
         userVals[userVals.length - 1 - i] = tempVal;     // Swap complete
      }

      // Print numbers
      System.out.print("\nNew values: ");
      for (i = 0; i < userVals.length; ++i) {
         System.out.print(userVals[i] + " ");
      }
   }
}
```
```
Enter 8 integer values...
Value: 10
Value: 20
Value: 30
Value: 40
Value: 50
Value: 60
Value: 70
Value: 80

New values: 10 20 30 40 50 60 70 80
```

The new values are not reversed. Again, let's manually trace the loop iterations.

- i is 0: userVals[0] = userVals[7]. Array now: 80 20 30 40 50 60 70 10.
- i is 1: userVals[1] = userVals[6]. Array now: 80 70 30 40 50 60 20 10.
- i is 2: userVals[2] = userVals[5]. Array now: 80 70 60 40 50 30 20 10.
- i is 3: userVals[3] = userVals[4]. Array now: 80 70 60 50 40 30 20 10. Looks reversed.
- i is 4: userVals[4] = userVals[3]. Array now: 80 70 60 40 50 30 20 10. Why are we still swapping?
Tracing makes clear that the for loop should not iterate over the entire array. The reversal is completed halfway through the iterations. The solution is to set the loop expression to ```i < (userVals.length / 2)```.

Program with correct loop bound: Running the program yields the correct output.
```Java
import java.util.Scanner;

public class ArrayReverseElem {
   public static void main(String[] args) {
      Scanner scnr = new Scanner(System.in);
      final int NUM_ELEMENTS = 8;             // Number of elements
      int[] userVals = new int[NUM_ELEMENTS]; // User numbers
      int i;                                  // Loop index
      int tempVal;                            // Temp variable for swapping

      // Prompt user to input values
      System.out.println("Enter " + NUM_ELEMENTS
              + " integer values...");
      for (i = 0; i < userVals.length; ++i) {
         System.out.print("Value: ");
         userVals[i] = scnr.nextInt();
      }

      // Reverse array's elements
      for (i = 0; i < (userVals.length / 2); ++i) {
         tempVal = userVals[i];                           // Temp for swap
         userVals[i] = userVals[userVals.length - 1 - i]; // First part of swap
         userVals[userVals.length - 1 - i] = tempVal;     // Swap complete
      }

      // Print numbers
      System.out.print("\nNew values: ");
      for (i = 0; i < userVals.length; ++i) {
         System.out.print(userVals[i] + " ");
      }
   }
}
```
```
Enter 8 integer values...
Value: 10
Value: 20
Value: 30
Value: 40
Value: 50
Value: 60
Value: 70
Value: 80

New values: 80 70 60 50 40 30 20 10
```

We should ensure the program works if the number of elements is odd rather than even. Suppose the array has 5 elements (0-4) with values 10 20 30 40 50. ```userVals.length / 2 would be 5 / 2 = 2```, meaning the loop expression would be i < 2. The iteration when i is 0 would swap elements 0 and 4 (5-1-0), yielding 50 20 30 40 10. The iteration for i = 1 would swap elements 1 and 3, yielding 50 40 30 20 10. The loop would then not execute again because i is 2. So the results are correct for an odd number of elements, because the middle element will just not move.

The mistakes made above are each very common when dealing with loops and arrays, especially for beginning programmers. An incorrect (in this case out-of-range) index, an incorrect swap, and an incorrect loop expression. The lesson is that loops and arrays require attention to detail, greatly aided by manually executing the loop to determine what is happening on each iteration. Ideally, a programmer will take more care when writing the original program, but the above mistakes are quite common.

## 9.9 Two-dimensional arrays
An array can be declared with two dimensions. ```int[][] myArray = new int[R][C]``` represents a table of int variables with R rows and C columns, so R*C elements total. For example, ```int[][] myArray = new int[2][3]``` creates a table with 2 rows and 3 columns, for 6 int variables total. Example accesses are ```myArray[0][0] = 33;``` or ```num = myArray[1][2]```.

Conceptually, a two-dimensional array is a table with rows and columns. However, a two-dimensional array is implemented as an array of arrays. Ex: ```int[][] myArray = new int[2][3]``` allocates a 2-element array, where each array element is itself a 3 element array.

Using a two-dimensional array: A driving distance between cities example.
```Java
import java.util.Scanner;

/* Direct driving distances between cities, in miles */
/* 0: Boston  1: Chicago  2: Los Angeles */
public class CityDist {
   public static void main(String[] args) {
      Scanner scnr = new Scanner(System.in);
      int cityA;                                 // Starting city
      int cityB;                                 // Destination city
      int [][] drivingDistances = new int[3][3]; // Driving distances

      // Initialize distances array
      drivingDistances[0][0] = 0;
      drivingDistances[0][1] = 960;  // Boston-Chicago
      drivingDistances[0][2] = 2960; // Boston-Los Angeles
      drivingDistances[1][0] = 960;  // Chicago-Boston
      drivingDistances[1][1] = 0;
      drivingDistances[1][2] = 2011; // Chicago-Los Angeles
      drivingDistances[2][0] = 2960; // Los Angeles-Boston
      drivingDistances[2][1] = 2011; // Los Angeles-Chicago
      drivingDistances[2][2] = 0;

      System.out.println("0: Boston 1: Chicago  2: Los Angeles");

      System.out.print("Enter city pair (Ex: 1 2) -- ");
      cityA = scnr.nextInt();
      cityB = scnr.nextInt();

      if ((cityA >= 0) && (cityA <= 2) && (cityB >= 0) && (cityB <= 2)) {
         System.out.print("Distance: " + drivingDistances[cityA][cityB]);
         System.out.println(" miles.");
      }
   }
}
```
```
0: Boston 1: Chicago  2: Los Angeles
Enter city pair (Ex: 1 2) -- 1 2
Distance: 2011 miles.

...

0: Boston 1: Chicago  2: Los Angeles
Enter city pair (Ex: 1 2) -- 2 0
Distance: 2960 miles.

...

0: Boston 1: Chicago  2: Los Angeles
Enter city pair (Ex: 1 2) -- 1 1
Distance: 0 miles.
```

Initializing a two-dimensional array during declaration.
```Java
// Initializing a 2D array
int[][] numVals = { {22, 44, 66}, {97, 98, 99} };

// Use multiple lines to make rows more visible
int[][] numVals = {
      {22, 44, 66}, // Row 0
      {97, 98, 99}  // Row 1
};
```

Arrays of three or more dimensions can also be declared, as in: ```int[][][] myArray = new int[2][3][5]```, which declares a total of 2*3*5 or 30 elements. Note the rapid growth in size -- an array declared as ```int[][][][] myArray = new int[100][100][5][3]``` would have 100*100*5*3 or 150,000 elements. A programmer should make sure not to unnecessarily occupy available memory with a large array.

## 9.10 Enhanced for loop: Arrays

### Enhanced for loop

The **enhanced for loop** is a for loop that iterates through each element in an array. An enhanced for loop is also known as a **for each loop**. The enhanced for loop declares a new **loop variable**, whose scope is limited to the for loop, that will be assigned with each successive element of an array. The enhanced for loop only allows elements to be accessed forward from the first element to the last element.

### Improved code readability

Compared to a regular for loop, an enhanced for loop decreases the amount of code needed to iterate through arrays, thus enhancing code readability and clearly demonstrating the loop's purpose. An enhanced for loop also prevents a programmer from writing code that incorrectly accesses elements outside of the array's range.

Enhanced for loop decreases the amount of code needed to iterate through an array.
Enhanced for loop:
```Java
String[] teamRoster = new String[3];

// Setting player names
teamRoster[0] = "Mike";
teamRoster[1] = "Scottie";
teamRoster[2] = "Toni";

System.out.println("Current roster:");

for (String playerName : teamRoster) {
   System.out.println(playerName);
}
```

Equivalent regular for loop:
```Java
String[] teamRoster = new String[3];

// Setting player names
teamRoster[0] = "Mike";
teamRoster[1] = "Scottie";
teamRoster[2] = "Toni";

System.out.println("Current roster:");

for (int i = 0; i < teamRoster.length; ++i) {
   String playerName = teamRoster[i];
   System.out.println(playerName);
}
```

### Common error: Modifying the loop variable

A common error is modifying the loop variable in an attempt to modify the array's elements. The loop variable is a copy of the current array element in the iteration. Thus, assigning the loop variable with a value only modifies the loop variable and does not change the array element.

## 9.11 Java example: Annual salary tax rate calculation with arrays

Various tax rates.

Arrays are useful to process tabular information. Income taxes are based on annual salary, usually with a tiered approach. Below is an example of a simple tax table:
|Annual Salary|Tax Rate|
|-------------|--------|
|0 to 20000|10%|
|Above 20000 to 50000|20%|
|Above 50000 to 100000|30%|
|Above 100000|40%|

The below program uses an array salaryBase to hold the cutoffs for each salary level and a parallel array taxBase that has the corresponding tax rate.

Run the program and enter annual salaries of 40000 and 60000, then enter 0.
Modify the program to use two parallel arrays named annualSalaries and taxesToPay, each with 10 elements. Array annualSalaries holds up to 10 annual salaries entered; array taxesToPay holds up to 10 corresponding amounts of taxes to pay for those annual salaries. Print the total annual salaries and taxes to pay after all input has been processed.
Run the program again with the same annual salary numbers as above.
Challenge: Modify the program from the previous step to use a 2-dimensional array of 10 elements named salariesAndTaxes instead of two one-dimensional parallel arrays. The 2D array's first column will hold the salaries, the second the taxes to pay for each salary.

```Java
import java.util.Scanner;

public class IncomeTax {                         
   public static void main (String [] args) {    
      final int MAX_ELEMENTS = 10;
      Scanner scnr = new Scanner(System.in);
      int annualSalary;
      double taxRate;
      int taxToPay;
      int totalSalaries;
      int totalTaxes;
      int numSalaries;
      boolean keepLooking;
      int i;

      int []    salaryBase     = { 20000,     50000,     100000,     999999999 };
      double [] taxBase        = {   .10,       .20,        .30,           .40 };
      int []    annualSalaries = new int[MAX_ELEMENTS];
      int []    taxesToPay     = new int[MAX_ELEMENTS];
          
      numSalaries = 0;

      System.out.println("\nEnter annual salary (0 to exit): ");
      annualSalary = scnr.nextInt();

      while ((annualSalary > 0) && (numSalaries < MAX_ELEMENTS)) { 
         i = 0;
         taxRate = 0;
         keepLooking = true;

         // Search for appropriate table row for given annualSalary
         while ((i < salaryBase.length) && keepLooking) {
            if (annualSalary <= salaryBase[i]) {
               taxRate = taxBase[i];
               keepLooking = false;
            }
            else {
               ++i;
            }
         } // End inner while loop (search for appropriate table row)

         taxToPay = (int)(annualSalary * taxRate); // Truncate tax to an integer amount
         annualSalaries[numSalaries] = annualSalary;
         taxesToPay[numSalaries] = taxToPay;

         System.out.println("Annual salary: " + annualSalaries[numSalaries] +
                            "\tTax rate: " + taxRate +
                            "\tTax to pay: " + taxesToPay[numSalaries]);
         ++numSalaries;
         
         // Get the next annual salary
         if (numSalaries < MAX_ELEMENTS) {
            System.out.println("\nEnter annual salary  (0 to exit): ");
            annualSalary = scnr.nextInt();
         }
      } // End outer while loop (valid annualSalary entered)

      // Sum the annual salaries and taxes to pay and print the totals
      totalSalaries = 0;
      totalTaxes = 0;
      
      for (i = 0; i < numSalaries; ++i) {
         totalSalaries += annualSalaries[i];
         totalTaxes    += taxesToPay[i];
      }
      System.out.println("\nTotal salaries: " + totalSalaries +
                         "\tTotal taxes: " + totalTaxes);
   }
}
```
40000 60000 0
```

Enter annual salary (0 to exit): 
Annual salary: 40000	Tax rate: 0.2	Tax to pay: 8000

Enter annual salary  (0 to exit): 
Annual salary: 60000	Tax rate: 0.3	Tax to pay: 18000

Enter annual salary  (0 to exit): 

Total salaries: 100000	Total taxes: 26000
```

## 9.12 Java example: Domain name validation with arrays

Validate domain names with arrays.

Arrays are useful to process lists.

A top-level domain (TLD) name is the last part of an Internet domain name like .com in example.com. A core generic top-level domain (core gTLD) is a TLD that is either .com, .net, .org, or .info. A restricted top-level domain is a TLD that is either .biz, .name, or .pro. A second-level domain is a single name that precedes a TLD as in apple in apple.com.

The following program repeatedly prompts for a domain name, and indicates whether that domain name consists of a second-level domain followed by a core gTLD. Valid core gTLD's are stored in an array. For this program, a valid domain name must contain only one period, such as apple.com, but not support.apple.com. The program ends when the user enters -1.

Run the program and enter domain names to validate.
Extend the program to also recognize restricted TLDs using an array, and statements to validate against that array. The program should also report whether the TLD is a core gTLD or a restricted gTLD. Run the program again.

```Java
import java.util.Scanner;

public class GtldValidation_Solution {
   public static void main (String [ ] args) { 
      Scanner scnr = new Scanner(System.in);
      
      // Define the list of valid core gTLDs
      String [ ] validCoreGtld       = { ".com", ".net", ".org", ".info" };
      String [ ] validRestrictedGtld = { ".biz", ".name", ".pro" };
      String inputName;
      String searchName;
      String theGtld;
      boolean isValidDomainName;
      boolean isCoreGtld;
      boolean isRestrictedGtld;
      int periodCounter;
      int periodPosition;
      int i;

      System.out.println("\nEnter the next domain name (-1 to exit): ");
      inputName  = scnr.nextLine();

      while (!inputName.equals("-1")) {

         searchName        = inputName.toLowerCase();
         theGtld = "";
         isValidDomainName = false;
         isCoreGtld        = false;
         isRestrictedGtld  = false;

         // Count the number of periods in the domain name
         periodCounter = 0;
         periodPosition = 0;

         for (i = 0; i < searchName.length(); ++i) {
            if (searchName.charAt(i) == '.') {
               ++periodCounter;
               periodPosition = i;
            }
         }

         // If there is exactly one period that is not at the start
         // or end of searchName, check if the TLD is a core gTLD or a restricted gTLD
         if ((periodCounter == 1)          &&
             (searchName.charAt(0) != '.') &&
             (searchName.charAt(searchName.length() - 1) != '.')) {
             isValidDomainName = true;
         }
         if (isValidDomainName) {
            // Extract the Top-level Domain name starting at the period's position. Ex:
            // If searchName = "example.com", the next statement extracts ".com"
            theGtld = searchName.substring(periodPosition);

            i = 0;
            while ((i < validCoreGtld.length) && (!isCoreGtld)) {
               if(theGtld.equals(validCoreGtld[i])) {
                  isCoreGtld = true;
               }
               else {
                  ++i;
               }
            }
            
            i = 0;
            while ((i < validRestrictedGtld.length) && (!isRestrictedGtld)) {
               if(theGtld.equals(validRestrictedGtld[i])) {
                  isRestrictedGtld = true;
               }
               else {
                  ++i;
               }
            }
         }
  
         System.out.print("\"" + inputName + "\" ");
         if (isValidDomainName) {
            System.out.print("is a valid domain name and ");
            if (isCoreGtld) {
               System.out.println("has a core gTLD of \"" + theGtld + "\".");
            }
            else if (isRestrictedGtld) {
               System.out.println("has a restricted gTLD of \"" + theGtld + "\".");
            }
            else {
               System.out.println("does not have a core or restricted gTLD.");
            }
         }
         else {         
            System.out.println("is not a valid domain name.");
         }

         System.out.println("\nEnter the next domain name (-1 to exit): ");
         inputName  = scnr.nextLine();
      }
   } 
}
```
apple.com
APPLE.com
apple.comm
apple.biz
www.apple.info
-1
```

Enter the next domain name (-1 to exit): 
"apple.com" is a valid domain name and has a core gTLD of ".com".

Enter the next domain name (-1 to exit): 
"APPLE.com" is a valid domain name and has a core gTLD of ".com".

Enter the next domain name (-1 to exit): 
"apple.comm" is a valid domain name and does not have a core or restricted gTLD.

Enter the next domain name (-1 to exit): 
"apple.biz" is a valid domain name and has a restricted gTLD of ".biz".

Enter the next domain name (-1 to exit): 
"www.apple.info" is not a valid domain name.

Enter the next domain name (-1 to exit): 
```

## 9.13 Array parameters

A variable of primitive type (like int or char) is passed to a method by passing the value of the variable, meaning the argument's value is copied into a local variable for the parameter. As such, any assignments to parameters do not affect the arguments, because the parameter is a copy.

#### Modifying an array parameter: A method that reverses an array.
```Java
import java.util.Scanner;

public class ArrayReversal {

   public static void reverseVals(int[] arrVals) {
      int i;             // Loop index
      int tempValue;

      for (i = 0; i < (arrVals.length / 2); ++i) {
         tempValue = arrVals[i]; // Do swap
         arrVals[i] = arrVals[arrVals.length - 1 - i];
         arrVals[arrVals.length - 1 - i] = tempValue;
      }
   }

   public static void main(String[] args) {
      Scanner scnr = new Scanner(System.in);
      final int NUM_VALUES = 8;              // Array size
      int[] userVals = new int[NUM_VALUES];  // User values
      int i;                                 // Loop index

      // Prompt user to populate array
      System.out.println("Enter " + userVals.length + " values...");
      for (i = 0; i < userVals.length; ++i) {
         System.out.print("Value:  ");
         userVals[i] = scnr.nextInt();
      }

      // Call method to reverse array values
      reverseVals(userVals);

      // Print updated arrays
      System.out.print("\nNew values: ");
      for (i = 0; i < userVals.length; ++i) {
         System.out.print(userVals[i] + " ");
      }
      System.out.println();
   }
}
```
```
Enter 8 values...
Value:  10
Value:  20
Value:  30
Value:  40
Value:  50
Value:  60
Value:  70
Value:  80

New values: 80 70 60 50 40 30 20 10
```

While the contents of an array (or object) parameter can be changed in a method, the array reference passed to the method cannot. Assigning the array parameter only updates the local reference, leaving the argument unchanged. Above, setting parameter  ```arrVals = something```  would have no impact on the userVals argument. A common error is to assign a method's array (or object) parameter believing that assignment will update the array argument.

## 9.14 Perfect size arrays

### Perfect size arrays

A perfect size array is an array where the number of elements is exactly equal to the memory allocated. Ex: The maximum temperature for each day in the week could be stored in an array with 7 integer values.

Perfect size arrays can be created by an array initializer, which sets both the array's length and initializes each element in the array to the given values. Ex: ```int[] highTemps = {93, 80, 62, 75, 74, 89, 97};``` creates an integer array with 7 elements initialized with the 7 integer values. Array initialization can only occur when the reference is declared.

### When to use perfect size arrays

Perfect size arrays are used when the size of the array is fixed by the context of the program. For example, having the names of the days of the week in a perfect size array makes sense because the number of days in a week will not change. Because the names of the days of the week are also unlikely to change, the array should be constant. Ex: ```final String[] daysOfWeek = {"Monday", "Tuesday", "Wednesday", "Thursday", "Friday", "Saturday", "Sunday"};``` An array that contains the list of cities where a company has locations would not be perfect size because companies can both add and subtract locations over time.

### Methods with perfect size arrays

A perfect size array is passed to a method using only the array's reference. The number of array elements and the array's data are both accessed from the array reference. Ex: The fill() method below takes an array reference and a given value and stores the given value at each element of the array.

```Java
public static void fill(int[] arrayRef, int initializedValue) {
   int index;

   for (index = 0; index < arrayRef.length; ++index) {
      arrayRef[index] = initializedValue;
   }
}
```

### Methods returning perfect size arrays

Perfect size arrays can be returned from methods. Ex: ```double[] createInitializedArray(int numberElements, double initializeValue)``` declares a method with two parameters. The first parameter, numberElements, contains the number of elements that will be put in the array constructed inside the method. The second parameter, initializeValue, contains the value assigned to each array element. The method returns a new perfect size array constructed inside the method.

The method declaration implicitly tells a programmer that perfect size arrays are used because the method returns an array. A method cannot return two items , so returning the array reference means the size cannot be returned.

Reading between the lines of method signatures can be hard to do at first, but is an important skill to develop, especially when using the Java API.

The signature of the joinArrays() method in the example below takes two perfect size arrays as parameters and returns a perfect size array. The method does not have parameters for the arrays' sizes. So the size of the arrays must come from the length field of the array, which indicates that the arrays are perfect size.

#### Join two perfect size arrays of double values into a single array.
```Java
import java.util.Arrays;

public class JoinArrays {

   public static void main(String[] args) {
      double[] mondayTemperatures = {85.3, 95.8, 72.9}; // perfect size array
      double[] tuesdayTemperatures = {68.3, 81.4, 74.8}; // perfect size array

      // The toString() method in the Arrays class returns a String containing
      // the contents of the array, comma separated, in square brackets.
      // Alternatively, a for loop could be used to print the array contents.
      System.out.println("The temperatures on Monday were: " +    
         Arrays.toString(mondayTemperatures));
      System.out.println("The temperatures on Tuesday were: " + 
         Arrays.toString(tuesdayTemperatures));
              
      double[] earlyWeekTemperatures = joinArrays(mondayTemperatures, 
         tuesdayTemperatures);
              
      System.out.println("The temperatures on Monday and Tuesday were: " + 
         Arrays.toString(earlyWeekTemperatures));
   }
         
   /** Take two arrays and construct a new array that contains the contents of first, 
    *  followed by second.
    *
    *  @param first A perfect size array whose contents will be transferred 
    *  to the lower indices of the new array.
    *  @param second A perfect size array whose contents will be transferred 
    *  to the higher indices of the new array.
    *  @return A new array containing the contents of first followed by the 
    *  contents of second.
    */
   public static double[] joinArrays (double[] firstArray, double[] secondArray) {
      // The array to be returned will need to hold elements from both arrays
      double[] resultArray = new double[firstArray.length + secondArray.length];
      int index;

      // Move in the elements from first
      for (index = 0; index < firstArray.length; ++index) {
         resultArray[index] = firstArray[index];
      }
              
      // Move in the elements from second--remember to put them in result after 
      // the elements from first
      for (index = 0; index < secondArray.length; ++index) {
         resultArray[index + firstArray.length] = secondArray[index];
      }
              
      // Return the perfect size result array
      return resultArray;
   }
}
```
```
The temperatures on Monday were: [85.3, 95.8, 72.9]
The temperatures on Tuesday were: [68.3, 81.4, 74.8]
The temperatures on Monday and Tuesday were: [85.3, 95.8, 72.9, 68.3, 81.4, 74.8]
```

## 9.15 Oversize arrays

### Oversize array introduction
An oversize array is an array where the number of elements used is less than or equal to the memory allocated. Since the number of elements used in an oversize array is usually less than the array's length, a separate integer variable is used to keep track of how many array elements are currently used. The code below shows an array declaration and associated variable declaration that create an oversize array with 1000 elements allocated but zero elements used (yet).

```Java
int[] salesTransactions = new int[1000];
int salesTransactionsSize = 0;
```

Oversize arrays are useful when the number of elements stored in the array is not known in advance, or when the number of elements stored in an array varies over time. Ex: An oversize array would be used for a shopping list since the number of elements in the list increases when items are added to list and decreases when items are removed or purchased.

### Size of an oversize array

Selecting the number of elements to be allocated for an oversize array can be difficult. If the array is too small, the program will fail when the number of required elements exceeds the number of allocated elements. Making oversize arrays ridiculously large is wasteful, and on some systems can degrade performance. The balance between not large enough and ridiculously large can be hard to find. Ex: Suppose you were writing a program that keeps track of a list of things to do. For most people 1000 array elements would be sufficient. However, if a company manager keeps track of hundreds of people, 1000 elements might not be enough.

### Variables for oversize arrays

In practice, oversize arrays typically use three variables including: the array reference, the current size, and a constant for the array capacity. These three variables can be given similar identifiers to indicate that they belong together. The array capacity is stored as a constant to clarify the meaning of the number. Ex: If a program needs to store the answers to a true/false quiz, three variables could be declared for the array capacity, the array itself, and current size, as shown below.

#### Variable declaration for oversize array
```Java
final int QUIZ_ANSWER_CAPACITY = 200;
boolean[] quizAnswers = new boolean[QUIZ_ANSWER_CAPACITY];
int quizAnswerSize = 0;
```

## 9.16 Methods with oversize arrays

### Methods with oversize arrays
When oversize arrays are passed to a method, two parameters are needed for both the array reference and the current size. Ex: The printOversizeArray() method below needs to use arraySize in the for loop instead of arrayRef.length, because using arrayRef.length would print unused array elements.

#### Method with oversize array has parameters for array reference and current size.
```Java
public static void printOversizeArray(String[] arrayRef, int arraySize) {
   int index;

   System.out.print("[");
   for (index = 0; index < arraySize; ++index) {
      System.out.print(arrayRef[index]);
      if (index != arraySize - 1) {  // Don't print trailing , for last element
         System.out.print(", ");
      }
   }
   System.out.println("]");
}
```

### Methods updating oversize arrays: Adding elements

If the array size is changed by a method, then the new array size needs to be returned by the method. The addElement() method in the animation below adds an element to an oversize array. Notice that addElement() first checks if an unused element is available in arrayRef. If arrayRef is full, the method returns without taking any action. If unused elements are available in arrayRef, addElement() assigns the array element at the next available index with the new element and increases currentSize. The value of the parameter currentSize is returned from addElement() to provide the calling method with the array's new size.

The value returned by addElement() must be stored as the oversize array's current size. The code below shows an oversize array being created and given two elements and the addElement method being called. If toDoListSize is not updated, the element that was just added will appear to be lost because toDoListSize will hold 0 instead of 1. The element is still in the array, but the program will not know the element exists because the array's current size will be incorrect.

### Methods updating oversize arrays: Removing elements

The removeFirst() method below removes the first element from an oversize array whose value is equal to targetVal. removeFirst() steps through the array one index at a time until the matching element is found. When the matching element is found, the boolean targetFound is set to true. Subsequent loop iterations assign each element to the previous index. At the end of the method, targetFound is used to determine if an element was removed and the array size has decreased.

#### Removing an element from an oversize array.
```Java
public static int removeFirst(int[] arrayRef, int arraySize, int targetVal) {
   boolean targetFound;
   int index;

   targetFound = false;

   // Step through the array one element at a time
   for (index = 0; index < arraySize; ++index) {
      // If matching element found, move each element to the previous index
      if (targetFound) {
         arrayRef[index-1] = arrayRef[index];
      }

      // Check if matching element found
      if (arrayRef[index] == targetVal) {
         targetFound = true;
      }
   }

   // If matching element found, array size is one element smaller
   // otherwise array size hasn't changed 
   if (targetFound) {
      return arraySize - 1;
   }
   else {
      return arraySize;
   }
}
```

### Common errors: Methods with oversize arrays

A common error is to not return the new size of an oversize array that was modified in a method. This mistake occurs because programmers forget that primitive data values, like the size of an array, cannot be modified within methods.

The animation below shows an incorrect addElementWrong() method being executed. Even though currentSize is updated in the addElementWrong() method, currentSize is a local variable of the method, which is distinct from the toDoListSize. Updates to currentSize do not update toDoListSize, so toDoListSize is never updated.

## 9.17 Comparing perfect size and oversize arrays

### Comparing method signatures for perfect size and oversize arrays
A method signature can tell a programmer whether a perfect size or oversize array is expected as an argument.

- A method that expects a perfect size array as an argument will have one parameter for the array reference, but no parameter for the array size. Ex:  ```int findIndexMax(String[] arrayReference)```  expects a perfect size array.
- A method that expects an oversize array as an argument will have two parameters to pass the array: one for the array reference and one for the array size. Ex:  ```int binarySearch(String[] arrayReference, int arraySize, String searchKey)```  expects an oversize array.
The return type can also help a programmer determine whether a method uses a perfect size or an oversize array.

If a method returns an array reference, the method constructs a perfect size array. An oversize array cannot be constructed inside a method because the method would need to return both an array reference and array size, which is not permitted in Java.
If a method returns an int, the method may use an oversize array, where the return value indicates the new array size. Ex:  ```int removeAll(String[] arrayReference, int arraySize, String target)``` removes all of the occurrences of target from an oversize array. Because the method has an arraySize parameter and returns an int, a programmer can determine that the method uses an oversize array.

#### Passing a perfect size array to method expecting oversize array
A programmer can often pass a perfect size array to a method expecting an oversize array. Ex: For the method ```int search(String[] arrayReference, int fromIndex, int toIndex, String target)```, a programmer can pass a perfect size array by passing 0 to fromIndex and passing the array's length field to toIndex, such as: ```foundIndex = search(carsNames, 0, carNames.length, "VW");```

### Perfect size and oversize arrays in the Java API

Perfect size and oversize arrays are commonly used in the Java API. The Java API does not directly state whether a perfect size or oversize array is being used, however a programmer can figure out whether an array is oversize or perfect size by examining the method signature using the rules explained in the previous section. Ex: The method ```char[] toCharArray()``` in the String class converts a String to an array of char. The method returns an array that must be perfect size because a programmer would have no other way to determine the array's length.

The Java API often provides one method for perfect size arrays and another for oversize arrays. Ex: The Arrays class' ```fill()``` is heavily overloaded to support both perfect size and oversize arrays of different data types : two versions each for 9 different data types. The fill() method assigns all array elements the same value. For int arrays, ```fill(int[] a, int val)``` is for perfect size arrays, and ```fill(int[] a, int fromIndex, int toIndex, int val)``` is for oversize arrays and ranges within arrays.

### Choosing method signatures for perfect and oversize arrays
Whether an array is perfect size or oversize has to be considered when writing method signatures. Perfect size arrays can be passed to a method with only the array reference. Oversize arrays have to pass both the array reference and size. Ex: The signature for a method that converts an oversize array to a String could be either ```String toString(int[] a, int size)``` or ```String toString(int[] a, int fromIndex, int toIndex)```. The second signature is better because the method can be used to print any range in the array, not just the first elements. The second signature also more closely matches the method signatures in the Arrays class.

An oversize array cannot be returned by a method. Oversize arrays need two data items: the array reference and the size. If one of these items is returned, the other cannot be since methods return at most one item. So, an oversize array must be constructed before being passed to a method. The method can change the contents of the oversize array and return the new array size.

The table below summarizes the parameters and return values needed for a method depending on three possible things that can happen to an array inside the method.

The fill() method below fills an oversize array with a given value. The method modifies the array contents and may modify the array size, so the method has parameters for the array reference and the array size and returns the new array size.

#### Method updating all elements in an oversize array.
```Java
public static int fill(int[] arrayRef, int arraySize, int value) {
   // Stop at the end of the array, even if arraySize is too big
   int size = Math.min(arrayRef.length, arraySize);
        
   for (int index = 0; index < size; ++index) {
      arrayRef[index] = value;
   }
        
   return size;
}
```

### Advantages of perfect size arrays
Perfect size arrays have two advantages over oversize arrays. First, methods that use perfect size arrays have fewer parameters than methods that use oversize arrays. Second, a perfect size array contains no excess elements. A disadvantage of using perfect size arrays is that if the number of array elements needs to change, a new array will have to be constructed. Ex: Suppose an array contained three days of sales from an internet store:  double[] dailySales = {34.25, 98.57, 140.83};. If a fourth day of sales is added, an array with four elements must be constructed. Then, the data from the three element array must be copied to the new four element array. Creating a new array and copying elements can be time consuming, especially for very large arrays.

The two methods below show the difference between adding a new element to a perfect size array and adding a new element to an oversize array.

#### Methods for adding elements to perfect size and oversize arrays.
```Java
// Method uses a perfect size array.
public static String[] addElement(String[] arrayRef, String addMe) {
   String[] returnArray = new String[arrayRef.length + 1];
   int index;
           
   // Copy the array elements to the newly constructed array
   for (index = 0; index < arrayRef.length; ++index) {
      returnArray[index] = arrayRef[index];
   }

   // Add in the new element to the end of the array
   returnArray[arrayRef.length] = addMe;
         
   return returnArray;
}

// Method uses an oversize array.
public static int addElement(String[] arrayRef, int currentSize, String addMe) {
   if (currentSize == arrayRef.length) return currentSize;
   
   arrayRef[currentSize] = addMe;
   ++currentSize;

   return currentSize;
}
```

## 9.18 Using references in methods

### Storage of primitive data types and arrays
Arrays can be used in methods just like int and double values. However, an array is stored in memory differently than variables of primitive data types, like int or double. An int and double variable is stored directly in the stack frame. An array is stored indirectly in the heap, and only the reference to the array is stored in the stack frame. This subtle difference in storage means that arrays behave differently in methods than int and double variables.

Passing an int variable as an argument to a method results in the parameter having a separate copy of the int variable's value. If this value is changed inside the method, the value of the argument will not be changed because primitive data types are passed by value. Ex: A method cannot swap two variables of primitive data types such as two int variables.

### Passing array references
Arrays behave differently in methods because a copy of the array reference is stored in the method stack frame, and the array elements are stored on the heap. The array references in the stack frames of calling and called methods refer to the same array and have access to the array elements. Both methods can use and modify array elements. Ex: The method below determines whether two arrays of Strings contain exactly the same elements in the same order.

```Java
String[] plannedCities = {"Ann Arbor", "Dexter", "Chelsea"};
String[] myVisits = {"Ann Arbor", "Chelsea", "Dexter"};

if (equals(plannedCities, myVisits)) {
   System.out.println("My visit was exactly the same as the plan.");
}

...

public static boolean equals(String[] firstArray, String[] secondArray) {
   int index;

   // If the arrays are not the same length, the arrays cannot have the same contents
   if (firstArray.length != secondArray.length)
        return false;

   // Both arrays are now known to be the same length 
   for (index = 0; index < firstArray.length; ++index) {
      if (!firstArray[index].equals(secondArray[index])) {
         return false;
      }
   }
   // Both arrays are known to be the same length and have 
   // exactly the same items in the same order
   return true;
}
```

### Modifying an array in a method
When an array is passed to a method, the array's reference is copied to the method's stack frame. Changes made to an array parameter in a method changes the contents of the array argument because the argument and parameter both refer to the same array. Thus, two array elements can be swapped in a method, as shown in the animation below.

### Common error: Modifying an array reference in a method
A common error is trying to modify an array reference in a method. When an array reference is passed to a method, the reference itself is passed by value. A method cannot change the argument's array reference, since separate copies of the array reference are stored in two different stack frames. Changing the array reference in the method does not change the argument. The animation below shows an imaginative, but wrong, way to reverse an array.


## 9.19 Returning arrays from methods

### Constructing an array in a method

An array can be constructed within a method. If the array needs to be used after the method returns, the array's reference can be returned. When an array reference is returned from a method, nothing else can be returned because a method can return at most one item.

The split() method in the String class splits a single String into an array of Strings based on a programmer defined separator(s). The method returns a reference to an array of String objects. Ex: For a String containing "I have promises to keep" with a space (" ") as a separator, the split() method returns the reference to an array that contains {"I", "have", "promises", "to", "keep"}.

### Modifying an array's size in a method

Methods often need to modify an array's size, but an array's length cannot be modified. Instead a new array with the modified size must be constructed. For example, an array's length cannot be directly increased because the adjacent memory locations may hold other data, or may be used by other programs.

If a method needs to modify an array's size, the method must construct a new array with the new size, copy the existing array's elements to the new array, and return a reference to the newly constructed array. The original array reference must be assigned with the reference to the new array returned by the method. Ex: The resize() method below changes an array's size by constructing a new array and copying the old array's elements to the new array. After the resize() method is called, the originalArray has 5 elements: {"Raven", "Daisy", "Jasmine", null, null}.

#### resize() method changes the size of an array by constructing a new array and copying the array's elements.
```Java
String[] originalArray = {"Raven", "Daisy", "Jasmine"};
originalArray = resize(originalArray, 5);

...

public static String[] resize(String[] arrayReference, int newSize) {
   String[] resultArray = new String[newSize];
   int index;
   int numToCopy;

   // Determine the number of array elements to copy
   numToCopy = Math.min(newSize, arrayReference.length);

   // Copy elements from arrayReference to resultArray
   for (index = 0; index < numToCopy; ++index) {
      resultArray[index] = arrayReference[index];
   }
   
   return resultArray;
}
```

## 9.20 Common errors: Methods and arrays

### Method signature errors
A programmer sometimes forgets that method signatures can be wrong. Errors made in method signatures are hard to find because programmers forget to look for those errors. If the method signature is incorrect, no amount of writing and testing the method body will fix the error.

A method should be designed with a single purpose. If the purpose is to change an array's contents, then the method should not perform a secondary calculation that returns a value. A method that uses arrays typically has one of three purposes, each of which can often be identified by the method signature.

1. Calculates a value based on the array, leave the array unchanged. If a method does not change the array contents, then the method must be calculating some other value that must be returned. Ex: The Arrays class' method ``int binarySearch(int[] arrayReference, int target)``` determines whether target exists in the array data. The returned value is the index of target in the array, or a negative number if target is not in the array.
2. Changes an array's contents, but not the array's size. If a method changes the array's contents, the method usually has a void return type. Ex: The Arrays class' method ```void sort(int[] arrayReference)``` changes the array contents to be in ascending order.
3. Creates a new array or changes the array's size (and possibly contents). Since array references cannot be changed inside a method, a method that returns a newly constructed array must return an array reference. Ex: The Arrays class' method ```double[] copyOf(double[] arrayReference, int newLength)``` creates a copy of the arrayReference with the length newLength.

### Errors with array references

A method signature mistake error often occurs in tandem with errors in handling array parameters. Ex: The copyOfRange() method below contains numerous errors resulting from an erroneous method signature.

Fixing this error has three parts. First, the method signature must be fixed to return int[]. Second, the method must return tempArray instead of assigning arrayReference with tempArray. Third, hoursWorked must be assigned with the returned array reference.

#### Corrected copyOfRange method.
```Java
int[] hoursWorked = {0, 7, 9, 5};
hoursWorked = copyOfRange(hoursWorked, 1, 3);   // 3. Store returned array

...

// 1. Correct method signature
public static int[] copyOfRange(int[] arrayReference, int start, int end) {
   int[] tempArray = new int[end - start];
   int index;

   for (index = start; index < end; ++index) {
       tempArray[index - start] = arrayReference[index];
   }
   return tempArray;    //2. Return array reference
}
```

### Common error: Unintended side effects

An error that unintentionally modifies data is known as a side effect. A common side effect is a method that calculates values based on an array, but unintentionally modifies the array. Methods should perform exactly one task. A method can calculate something or change the array contents, but should not do both. Ex: The findMostFrequent() method below calculates the correct result but has the side effect of altering the order of array elements by sorting the data.

A side effect may not seem like a bug, since the return value is calculated correctly, but changing the order of the contents of the array may be catastrophic in some programs. Side effects can be difficult to find, especially if your method testing strategy does not include making sure that side effects don't occur.

#### Method returns most common element in an array but unintentionally modifies the array elements.
```Java
public static String findMostFrequent(String[] arrayReference) {
   String mostCommon;
   int times;     // The number of times the current element has appeared previously
   int mostTimes; // The number of times the most common element has appeared
   int index;

   // Zero length arrays don't contain anything
   if (arrayReference.length == 0) {  
       return null;
   }

   // Sort the array
   Arrays.sort(arrayReference);
            
   mostCommon = arrayReference[0]; // Make sure method works with 1-element arrays
   times = 0; 
   mostTimes = 0; 
         
   // Start loop at one in order to use index - 1
   for (index = 1; index < arrayReference.length; ++index) {
                    
      // The next element matches the last one
      if (arrayReference[index - 1].equals(arrayReference[index])) {
         ++times;
      }
      else {  // new element was found, restart the count
         times = 0;
      } 
                    
      // Check to see if old element was most common so far
      if (times > mostTimes) {
         mostTimes = times;
         mostCommon = arrayReference[index - 1];
      }
   } 
           
   return mostCommon;
}
```
Fixing the bug in the findMostFrequent() method above can be accomplished in several ways. Two options for correcting this method include:

- Use a different algorithm that does not require sorting the array.
- Make a copy of the array and perform the calculation using the copy.

#### Method using an alternative algorithm to compute the most common array element without sorting the array.
```Java
public static String findMostFrequent(String[] arrayReference) {
   String mostCommon = null;
   int mostFrequentCount;
   int index;
   int count;
   int frequency;
         
   mostFrequentCount = 0;

   for (index = 0; index < arrayReference.length; ++index) {
      frequency = 1;
           
      // Count the number of times arrayReference[index] occurs
      for (count = index + 1; count < arrayReference.length; ++count){
         if (arrayReference[count].equals(arrayReference[index])) {
            ++frequency;
         }
      }
                    
      // Check to see if this is the most frequent element so far
      if (frequency > mostFrequentCount) {
         mostCommon = arrayReference[index];
         mostFrequentCount = frequency;
      }
   } 

   return mostCommon;
}
```
#### Method that uses a copy of the array to compute the most common array element.
```Java
public static String findMostFrequent(String[] arrayReference) {
   String mostCommon;
   int times;     // The number of times the current element has appeared previously
   int mostTimes; // The number of times the most common element has appeared
   int index;
   String[] arrayCopy;

   if (arrayReference.length == 0) {
      return null;
   }
            
   // Make a copy of arrayReference to avoid a side effect
   arrayCopy = Arrays.copyOf(arrayReference, arrayReference.length);         
   Arrays.sort(arrayCopy);  // Sort the array copy
            
   mostCommon = arrayCopy[0]; // Make sure method works with 1-element arrays
   times = 0;
   mostTimes = 0;
            
   // Have to start loop at one in order to use index - 1
   for (index = 1; index < arrayCopy.length; ++index) {
                    
      // The next element matches the last one
      if (arrayCopy[index - 1].equals(arrayCopy[index])) {
         ++times;
      } 
      else {  // new element was found, restart the count
         times = 0;
      } 
                    
      // Check to see if old element was most common so far
      if (times > mostTimes) { 
         mostTimes = times;
         mostCommon = arrayCopy[index - 1];
      }
   } 
            
   return mostCommon;
}
```

