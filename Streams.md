## 5.2 File input

### Opening and reading from a file

To read file input, a programmer can create a new input stream that comes from a file, rather than the predefined input stream System.in that comes from the standard input

The statement ```fileByteStream = new FileInputStream(str);``` creates a file input stream and opens the file denoted by a String variable, str, for reading.

FileInputStream's constructor also allows a programmer to pass the filename as a String literal. Ex: ```fileByteStream = new FileInputStream("numFile.txt");```

EX)
```Java
import java.util.Scanner;
import java.io.FileInputStream;
import java.io.IOException;

public class FileReadNums {
   public static void main (String[] args) throws IOException {
      FileInputStream fileByteStream = null; // File input stream
      Scanner inFS = null;                   // Scanner object
      int fileNum1;                       // Data value from file
      int fileNum2;                       // Data value from file

      // Try to open file
      System.out.println("Opening file numFile.txt.");
      fileByteStream = new FileInputStream("numFile.txt");
      inFS = new Scanner(fileByteStream);
      
      // File is open and valid if we got this far 
      // (otherwise exception thrown)
      // numFile.txt should contain two integers, else problems
      System.out.println("Reading two integers.");
      fileNum1 = inFS.nextInt();
      fileNum2 = inFS.nextInt();

      // Output values read from file
      System.out.println("num1: " + fileNum1);
      System.out.println("num2: " + fileNum2);
      System.out.println("num1+num2: " + (fileNum1 + fileNum2));

      // Done with file, so try to close it
      System.out.println("Closing file numFile.txt.");
      // close() may throw IOException if fails
      fileByteStream.close(); 
   }
}
```
numFile.txt with two integers:
```
5
10
```
```
Opening file numFile.txt.
Reading two integers.
num1: 5
num2: 10
num1 + num2: 15
Closing file numFile.txt.
```

### Reading until the end of the file
 
The ```hasNextInt()``` method returns true if an integer is available for reading.
If the next item in the file is not an integer or if the previous stream operation reached the end of the file, the method returns false. The Scanner class offers multiple hasNext() methods for various data types such as int, double, String, etc.

EX)
```Java
import java.util.Scanner;
import java.io.FileInputStream;
import java.io.IOException;

public class FileReadVaryingAmount {
   public static void main(String[] args) throws IOException {
      FileInputStream fileByteStream = null; // File input stream
      Scanner inFS = null;                   // Scanner object
      int fileNum;                           // Data value from file

      // Try to open file
      System.out.println("Opening file myfile.txt.");
      fileByteStream = new FileInputStream("myfile.txt");
      inFS = new Scanner(fileByteStream);
 
      // File is open and valid if we got this far (otherwise exception thrown)
      System.out.println("Reading and printing numbers.");

      while (inFS.hasNextInt()) {
         fileNum = inFS.nextInt();
         System.out.println("num: " + fileNum);
      }

      // Done with file, so try to close it
      System.out.println("Closing file myfile.txt.");
      fileByteStream.close(); // close() may throw IOException if fails
   }
}
```
myfile.txt with variable number of integers:
```
111
222
333
444
555
```
```
Opening file myfile.txt.
Reading and printing numbers.
num: 111
num: 222
num: 333
num: 444
num: 555
Closing file myfile.txt.
```

### Example: Counting instances of a specific word

```Java
import java.util.Scanner;
import java.io.FileInputStream;
import java.io.IOException;

public class CountingWords {
   public static void main(String[] args) throws IOException {
      Scanner scnr = new Scanner(System.in);
      FileInputStream fileByteStream = null; // File input stream
      Scanner inFS = null;                   // Scanner object
      String userWord;
      int wordFreq = 0;
      String currWord;

      // Try to open file
      System.out.println("Opening file wordFile.txt.");
      fileByteStream = new FileInputStream("wordFile.txt");
      inFS = new Scanner(fileByteStream);

      // Word to be found
      System.out.print("Enter a word: ");
      userWord = scnr.next();

      while (inFS.hasNext()) {
         currWord = inFS.next();
         if(currWord.equals(userWord)) {
            ++wordFreq;
         }
      }

      System.out.println(userWord + " appears in the file " +
                         wordFreq + " times.");

      // Done with file, so try to close it
      fileByteStream.close(); // close() may throw IOException if fails
   }
}
```
wordFile.txt with a list of words:
```
twenty
associable
twenty
unredacted
associable
folksay
twenty
```
```
Opening file wordFile.txt.
Enter a word: twenty
twenty appears in the file 3 times.
```

### Example: Business reviews

```Java
import java.util.ArrayList;
import java.util.Scanner;
import java.io.FileInputStream;
import java.io.IOException;

public class ReviewSystem {
   
   public static String readReviews(ArrayList<String> userNames,
                                    ArrayList<Integer> userRatings)
                                    throws IOException {
      FileInputStream fileByteStream = null; // File input stream
      Scanner inFS = null;                   // Scanner object
      String restaurantName;
      String userName;
      int userRating;

      // Try to open file
      System.out.println("Opening file Trattoria_Reviews.txt.");
      fileByteStream = new FileInputStream("Trattoria_Reviews.txt");
      inFS = new Scanner(fileByteStream);

      restaurantName = inFS.nextLine();

      while(inFS.hasNext()) {
         userName = inFS.next();
         userRating = inFS.nextInt();

         userNames.add(userName);
         userRatings.add(userRating);
      }

      fileByteStream.close(); // close() may throw IOException if fails

      return restaurantName;
   }
   
   public static double calcAvgRating(ArrayList<Integer> userRatings) {
      int i;
      double ratingAvg = 0;

      for(i = 0; i < userRatings.size(); ++i) {
         ratingAvg += userRatings.get(i);
      }
      return ratingAvg /= userRatings.size();
   }

   public static void displayReviews(String restaurantName,
                                     ArrayList<String> userNames,
                                     ArrayList<Integer> userRatings,
                                     double ratingAvg) {
      int i;

      System.out.println("\n" + restaurantName);
      System.out.println("Average rating: " + ratingAvg);
      System.out.println("--------------------");

      for(i = 0; i < userNames.size(); ++i) {
         System.out.println("User name: " + userNames.get(i));
         System.out.println("   Rating: " + userRatings.get(i));
         System.out.println();
      }
   }

   public static void main(String [] args) throws IOException {
      Scanner scnr = new Scanner(System.in);
      double ratingAvg;
      ArrayList<String> userNames = new ArrayList<String>();
      ArrayList<Integer> userRatings = new ArrayList<Integer>();
      String restaurantName;
      
      // Reads restaurant name and reviews from input file at program start
      restaurantName = readReviews(userNames, userRatings);

      ratingAvg = calcAvgRating(userRatings);
      displayReviews(restaurantName, userNames, userRatings, ratingAvg);
   }
}
```
Trattoria_Reviews.txt with a list of usernames and ratings:
```
Trattoria Italian Bistro

sunny8trophy
4

Angelcopter
2

Mogoodid24
5

Elixirnoel8626
5

gobbledygook
1

Friderday912
3
```
```
Trattoria Italian Bistro 
Average rating: 3.3333333333333335
--------------------
User name: sunny8trophy
   Rating: 4

User name: Angelcopter
   Rating: 2

User name: Mogoodid24
   Rating: 5

User name: Elixirnoel8626
   Rating: 5

User name: gobbledygook
   Rating: 1

User name: Friderday912
   Rating: 3
```

## 5.3 File output

### Opening and writing to a file

| Action | Sample code |
|--------|-------------|
| Open the file helloWorld.txt for writing | ```FileOutputStream fileStream = new FileOutputStream("helloWorld.txt");``` |
| Create a PrintWriter to write to the file | ```PrintWriter outFS = new PrintWriter(fileStream);``` |
| Write the string "Hello World!" to the file | ```outFS.println("Hello World!");``` |
| Close the file after writing all desired data | ``` outFS.close();``` |

### Example: Writing a text file

```Java
import java.io.PrintWriter;
import java.io.FileOutputStream;
import java.io.IOException;

public class TextFileWriteSample {
  public static void main(String[] args) throws IOException {
     FileOutputStream fileStream = null;
     PrintWriter outFS = null;

     // Try to open file
     fileStream = new FileOutputStream("myoutfile.txt");
     outFS = new PrintWriter(fileStream);

     // Arriving here implies that the file can now be written
     // to, otherwise an exception would have been thrown.
     outFS.println("Hello");
     outFS.println("1 2 3");

     // Done with file, so try to close
     // Note that close() may throw an IOException on failure
     outFS.close();
  }
}
```
Contents of myoutfile.txt:
```
Hello
1 2 3
```

### Example: Writing a simple HTML file

```Java
import java.io.PrintWriter;
import java.io.FileOutputStream;
import java.io.IOException;

public class HTMLFileWriteSample {
  static void writeHTMLFile(PrintWriter printer, String innerHTML) {
     printer.println("<!DOCTYPE html>");
     printer.println("<html>");
     printer.println("  <body>");
     printer.println("    <p>" + innerHTML + "</p>");
     printer.println("  </body>");
     printer.println("</html>");
  }
  public static void main(String[] args) throws IOException {
     // Open an output file stream and create a PrintWriter
     FileOutputStream fileStream = new FileOutputStream("simple.html");
     PrintWriter filePrinter = new PrintWriter(fileStream);
  
     // Write the HTML file, then close filePrinter
     writeHTMLFile(filePrinter, "Hello <b>HTML</b> world!");
     filePrinter.close();

     // Use the same function, writeHTMLFile, to write to the console
     PrintWriter systemOutPrinter = new PrintWriter(System.out);
     writeHTMLFile(systemOutPrinter, "Hello <b>HTML</b> world!");     
     systemOutPrinter.close();
  }
}
```
Console:
```
<!DOCTYPE html>
<html>
<body>
<p>Hello <b>HTML</b> world!</p>
</body>
</html>
```
simple.html file contents:
```
<!DOCTYPE html>
<html>
<body>
<p>Hello <b>HTML</b> world!</p>
</body>
</html>
```

## 5.4 Output formatting

### printf() and format() methods

EX)
```Java
String account = "Prime";
double total = 210.35;
int years = 5;

System.out.printf("The %s account saved you $%f over %d years\n",
    account, total, years);
```
```
The Prime account saved 
you $210.350000 over 5 
years
```
| Format specifier | Data type(s) | Notes |
|------------------|--------------|-------|
| %c | char | Prints a single Unicode character |
| %d | int, long, short | Prints a decimal integer value |
| %o | int, long, short | Prints an octal integer value |
| %h | int, char, long, short | Prints a hexadecimal integer value |
| %f | float, double | Prints a floating-point value |
| %e | float, double | Prints a floating-point value in specific notation |
| %s | String | Prints the character in a String variable or literal |
| %% | | Prints the "%" character |
| %n | | Prints the platform-specific new-line character |

### Floating-point values

Formatting floating-point output is commonly done using sub-specifiers. A sub-specifier provides formatting options for a format specifier and are included between the % and format specifier character. Ex: The .1 sub-specifier in ```printf("%.1f", myFloat);``` causes the floating-point variable myFloat to be output with only 1 digit after the decimal point; if myFloat is 12.34, the output would be 12.3. Format specifiers and sub-specifiers use the following form:
``` %(flags)(width)(.precision)specifier ```

![Screenshot 2024-03-13 at 12 35 58 PM](https://github.com/imjustha/ComputerScience2_Java/assets/76855473/54c16002-10ce-4773-8997-0446905ceb59)

EX)
```Java
import java.util.Scanner;

public class FlyDrive {
   public static void main(String[] args) {
      Scanner scnr = new Scanner(System.in);
      double miles;          // User defined distance
      double hoursFly;       // Time to fly distance
      double hoursDrive;     // Time to drive distance

      // Prompt user for distance
      System.out.print("Enter a distance in miles: ");
      miles = scnr.nextDouble();
      // Calculate the correspond time to fly/drive distance

      hoursFly = miles / 500.0;
      hoursDrive = miles / 60.0;

      // Output resulting values
      System.out.printf("%.2f miles would take:\n", miles);
      System.out.printf("%.2f hours to fly\n", hoursFly);
      System.out.printf("%.2f hours to drive\n", hoursDrive);
   }
}
```
```
Enter a distance in miles: 10.3
10.30 miles would take:
0.02 hours to fly
0.17 hours to drive
```

### Integer values
![Screenshot 2024-03-13 at 12 37 11 PM](https://github.com/imjustha/ComputerScience2_Java/assets/76855473/69d9d1f8-c9f2-4a46-b46e-622d7a6810ca)

EX)
```Java
public class CelestialBodyDist {
   public static void main(String[] args) {
      final long KM_EARTH_TO_SUN = 149598000;    // Dist from Earth to sun
      final long KM_SATURN_TO_SUN = 1433449370;  // Dist from Saturn to sun

      // Output distances with min number of characters
      System.out.printf("Earth is %12d", KM_EARTH_TO_SUN);
      System.out.printf(" kilometers from the sun.\n");
      System.out.printf("Saturn is %11d", KM_SATURN_TO_SUN);
      System.out.printf(" kilometers from the sun.\n");
   }
}
```
```
Earth is    149598000 kilometers from the sun.
Saturn is  1433449370 kilometers from the sun.
```

### Strings

![Screenshot 2024-03-13 at 12 37 46 PM](https://github.com/imjustha/ComputerScience2_Java/assets/76855473/e32e6d65-d45b-42ea-b322-404e51630867)

EX)
```Java
public class DogAge {
   public static void main(String[] args) {

      System.out.printf("Dog age in human years (dogyears.com)\n\n");
      System.out.printf("-------------------------\n");

         // set num char for each column, left aligned
      System.out.printf("%-10s | %-12s\n", "Dog age", "Human age");
      System.out.printf("-------------------------\n");

      // set num char for each column, first col left aligned
      System.out.printf("%-10s | %12s\n", "2 months", "14 months");
      System.out.printf("%-10s | %12s\n", "6 months", "5 years");
      System.out.printf("%-10s | %12s\n", "8 months", "9 years");
      System.out.printf("%-10s | %12s\n", "1 year", "15 years");
      System.out.printf("-------------------------\n");
   }
}
```
```
Dog age in human years (dogyears.com)

-------------------------
Dog age    | Human age   
-------------------------
2 months   |    14 months
6 months   |      5 years
8 months   |      9 years
1 year     |     15 years
-------------------------
```

## 5.5 Streams using Strings

### Input string stream

EX)
```Java
import java.util.Scanner;

public class StringInputStream {
   public static void main(String[] args) {
      String userInfo;                  // Input string
      String firstName;                 // First name
      String lastName;                  // Last name
      int userAge;                      // Age

      userInfo = "Amy Smith 19";

      // Create new scanner object with String
      Scanner inSS = new Scanner(userInfo);

      // Parse name and age values from string
      firstName = inSS.next(); // next() extracts all characters in a String before whitespace is encountered.
      lastName = inSS.next(); // next() extracts all characters in a String before whitespace is encountered.
      userAge = inSS.nextInt();

      // Output parsed values
      System.out.println("First name: " + firstName);
      System.out.println("Last name: " + lastName);
      System.out.println("Age: " + userAge);
   }
}
```
```
First name: Amy
Last name: Smith
Age: 19
```

### Line-by-line input processing

```Java
import java.util.Scanner;

public class ProcessInputText {
   public static void main(String[] args) {
      Scanner scnr = new Scanner(System.in); // Input stream for standard input
      Scanner inSS = null;                   // Input string stream
      String lineString;                     // Holds line of text
      String firstName;                      // First name
      String lastName;                       // Last name
      int userAge;                           // Age
      boolean inputDone;                     // Flag to indicate next iteration

      inputDone = false;

      // Prompt user for input
      System.out.println("Enter \"firstname lastname age\" on each line");
      System.out.println("(\"Exit\" as firstname exits).\n");

      // Grab data as long as "Exit" is not entered
      while (!inputDone) {

         // Entire line into lineString
         lineString = scnr.nextLine();

         // Create new input string stream
         inSS = new Scanner(lineString);

         // Now process the line
         firstName = inSS.next();

         // Output parsed values
         if (firstName.equals("Exit")) {
            System.out.println("   Exiting.");

            inputDone = true;
         }
         else {
            lastName = inSS.next();
            userAge = inSS.nextInt();

            System.out.println("   First name: " + firstName);
            System.out.println("   Last name: " + lastName);
            System.out.println("   Age: " + userAge);
            System.out.println();
         }
      }
   }
}
```
```
Enter "firstname lastname age" on each line
("Exit" as firstname exits).

Mary Jones 22
   First name: Mary
   Last name: Jones
   Age: 22

Mike Smith 24
   First name: Mike
   Last name: Smith
   Age: 24

Exit
   Exiting.
```
