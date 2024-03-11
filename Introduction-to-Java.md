## 3.1 Programming(general)


### Computer program basics

Computer programs are abundant in many people's lives today, carrying out applications on smartphones, tablets, and laptops, powering businesses like Amazon and Netflix, helping cars drive and planes fly, and much more.

A computer program consists of instructions executing one at a time. Basic instruction types are:

- Input: A program gets data, perhaps from a file, keyboard, touchscreen, network, etc.
- Process: A program performs computations on that data, such as adding two values like x + y.
- Output: A program puts that data somewhere, such as to a file, screen, network, etc.

## 3.2 Programming basics

### A first program
A simple Java program appears below.

- A program starts in main(), executing the statements within main's braces { }, one at a time.
- Each statement typically appears alone on a line and ends with a semicolon, as English sentences end with a period.
- The ```int wage``` statement creates an integer variable named wage. The ```wage = 20``` statement assigns wage with 20.
- The print and println statements output various values.


```Java 
public class Salary {                       

  public static void main (String [] args) {
      int wage;

      wage = 20;                        

      System.out.print("Salary is ");       
      System.out.println(wage * 40 * 52);   
  }
}
```
```
Input:
20
Output:
Salary is 41600
```
### Basic input

Programs commonly get input values, perform some processing on that input, and put output values to a screen or elsewhere. Input is commonly gotten from a keyboard, a file, fields on a web form or app, etc.

The following code at the top of a file enables the program to get input:
```import java.util.Scanner;```
A **Scanner** is a text parser that can get numbers, words, or phrases from an input source such as the keyboard. Getting input is achieved by first creating a Scanner object via the statement: ```Scanner scnr = new Scanner(System.in);```. System.in corresponds to keyboard input. Then, given Scanner object scnr, the following statement gets an input value and assigns x with that value: ```x = scnr.nextInt() ;```

```Java
import java.util.Scanner;

public class Salary {
   public static void main(String [] args) {
      int wage;

      Scanner scnr = new Scanner(System.in);
      wage = scnr.nextInt();

      System.out.print("Salary is ");
      System.out.println(wage * 40 * 52);
   }
}
```
```
Input:
20
Output:
Salary is 41600
```

```Java
import java.util.Scanner;

public class DogYears {
   public static void main(String [] args) {
      Scanner scnr = new Scanner(System.in);
      int dogYears;
      int humanYears;

      dogYears = scnr.nextInt();
      humanYears = 7 * dogYears;

      System.out.print(dogYears);
      System.out.print(" dog years is about ");
      System.out.print(humanYears);
      System.out.println(" human years.");
   }
}
```
```
Input:
3
Output:
3 dog years is about 21 human years.
```

### Basic output: Text

The **System.out.print** construct supports output. Outputting text is achieved via: ```System.out.print("desired text");``` Text in double quotes " " is known as a **string literal**. Multiple output statements continue printing on the same output line.

System.out.println (note the ln at the end, short for "line"), starts a new output line after the outputted values, called a **newline.** A common error is to type the number "1" or a capital I, as in "in", instead of a lower case l as in "print line".

```Java
public class KeepCalm {
   public static void main (String [] args) {

      System.out.print("Keep calm");
      System.out.print("and");
      System.out.print("carry on");
   }
}
```
```
Keep calmandcarry on
```
```Java
public class KeepCalm {
   public static void main (String [] args) {

      System.out.println("Keep calm"); 
      System.out.println("and");       
      System.out.println("carry on");
   }
}
```
```
Keep calm
and
carry on
```

### Outputting a variable's value

Outputting a variable's value is achieved via: ```System.out.print(x);``` Note that no quotes surround x. println() could also be used.

```Java
public class Salary {
  public static void main (String [] args) {
     int wage;

     wage = 20;

     System.out.print("Wage is: "); 
     System.out.println(wage);
     System.out.println("Goodbye.");
  }
}
```
```
Wage is: 20
Goodbye.
```

### Outputting multiple items with one statement

Programmers commonly use a single output statement for each line of output by combining the outputting of text, variable values, and a new line. **The programmer simply separates the items with a + symbol.** Such combining can improve program readability because the program's code corresponds more closely to the program's output.

ex) Single output statement
Modify the program to use only two output statements, one for each output sentence.

``` 
In 2014, the driving age is 18. 
10 states have exceptions.
```
Do not type numbers directly in the output statements; use the variables. ADVICE: Make incremental changes—Change one code line, run and check, change another code line, run and check, repeat. Don't try to change everything at once.

```Java
public class DrivingAge {
   public static void main (String [] args) {
      int drivingYear;
      int drivingAge;
      int numStates;

      drivingYear = 2014;
      drivingAge = 18;
      numStates = 10;

      System.out.print("In ");
      System.out.print(drivingYear);
      System.out.print(", the driving age is ");
      System.out.print(drivingAge);
      System.out.println(".");
      System.out.print(numStates);
      System.out.println(" states have exceptions.");
   }
}
```
```
In 2014, the driving age is 18.
10 states have exceptions.
```

## Comments and whitespace

### Comments
A comment is text a programmer adds to code, to be read by humans to better understand the code but ignored by the compiler. Two common kinds of comments exist:

- **A single-line comment starts with //** and includes all the following text on that line. Single-line comments commonly appear after a statement on the same line.
- **A multi-line comment starts with /* and ends with */**, where all text between /* and */ is part of the comment. A multi-line comment is also known as a block comment.

### Whitespace
Whitespace refers to blank spaces (space and tab characters) between items within a statement and blank lines between statements (called newlines). A compiler ignores most whitespace.

Good practice is to deliberately and consistently use whitespace to make a program more readable. Programmers usually follow conventions defined by their company, team, instructor, etc., such as:

- Use blank lines to separate conceptually distinct statements.
- Indent lines the same amount.
- Align items to reduce visual clutter.
- Use a single space before and after any operators like =, +, *, or / to make statements more readable.

## Errors and warnings

### Syntax errors
Syntax error, is to violate a programming language's rules on how symbols can be combined to create a program. **An example is forgetting to end a statement with a semicolon.**

### Unclear error messages
Compiler error messages are often unclear or even misleading. The message is like the compiler's "best guess" of what is really wrong.

```Java
public class Traffic {
   public static void main(String [] args) {

      System.out.print "Traffic today ";
      System.out.println("is very light.");
   }
}
```
```
Traffic.java:4: error: not a statement
        System.out.print "Traffic today ";
                  ^
Traffic.java:4: error: ';' expected
        System.out.print "Traffic today ";
                        ^

The compiler indicates a missing semicolon ';'. But the real error is the missing parentheses.
```
Sometimes the compiler error message refers to a line that is actually many lines past where the error actually occurred. Not finding an error at the specified line, the programmer should look to previous lines.

### Fixing the first error
Some errors create an upsettingly long list of error messages. Good practice is to focus on fixing just the first error reported by the compiler and then recompiling. The remaining error messages may be real but are more commonly due to the compiler's confusion caused by the first error and are thus irrelevant.

1. Focus on FIRST error message, ignoring the rest.
2. Look at reported line of first error message. If error found, fix. Else, look at previous few lines.
3. Compile, repeat.

### Logic errors
Because a syntax error is detected by the compiler, a syntax error is known as a type of compile-time error.

New programmers commonly complain: "The program compiled perfectly but isn't working." Successfully compiling means the program doesn't have compile-time errors, but the program may have other kinds of errors. A logic error, also called a bug, is an error that occurs while a program runs. For example, a programmer might mean to type numBeans * numJars but accidentally types numBeans + numJars (+ instead of *). The program would compile but would not run as intended.

```Java
public class BeansInJars {
   public static void main (String [] args) {
      int numBeans;
      int numJars;
      int totalBeans;

      numBeans = 500;
      numJars = 3;
   
      System.out.print(numBeans + " beans in ");
      System.out.print(numJars + " jars yields "); 
      totalBeans = numBeans + numJars; // Oops, used + instead of *
      System.out.println(totalBeans + " total");  
   }
}
```

### Compiling frequently

Good practice, especially for new programmers, is to compile after writing only a few lines of code, rather than writing tens of lines and then compiling. New programmers commonly write tens of lines before compiling, which may result in an overwhelming number of compilation errors and warnings and logic errors that are hard to detect and correct.

### Compiler warnings

A compiler will sometimes report a warning, which doesn't stop the compiler from creating an executable program but indicates a possible logic error. Ex: Some compilers will report a warning like "Warning, dividing by 0 is not defined" if encountering code like: ```totalItems = numItems / 0``` (running that program does result in a runtime error). Even though the compiler may create an executable program, good practice is to write programs that compile without warnings.

By default, Java compilers don't print every possible warning. Ex: A programmer's Java code may use something old that has a newer, better alternative. The compiler recognizes this, but since the code may still run fine, no warning is given. So, many programmers recommend the good practice of configuring compilers to be more picky with warnings than the default. Ex: javac can be run as ```javac -Xlint yourfile.java``` to enable all recommended warnings. Programmers often feel more confident about code that compiles with no warnings when -Xlint is used.

## 3.5 Computers and programs (general)

### Switches

When people in the 1800s began using electricity for lights and machines, they created switches to turn objects on and off. A switch controls whether or not electricity flows through a wire. In the early 1900s, people created special switches that could be controlled electronically, rather than by a person moving the switch up or down. In an electronically controlled switch, a positive voltage at the control input allows electricity to flow, while a zero voltage prevents the flow. Such switches were useful, for example, in routing telephone calls. Engineers soon realized they could use electronically controlled switches to perform simple calculations. The engineers treated a positive voltage as a "1" and a zero voltage as a "0". 0s and 1s are known as bits (binary digits). They built connections of switches, known as circuits, to perform calculations such as multiplying two numbers.

### Processors and memory
