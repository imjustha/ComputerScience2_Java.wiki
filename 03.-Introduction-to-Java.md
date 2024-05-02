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

## 3.3 Comments and whitespace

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

## 3.4 Errors and warnings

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

These circuits became increasingly complex, leading to the first electronic computers in the 1930s and 1940s, consisting of about ten thousand electronic switches and typically occupying entire rooms as in the above figure. Early computers performed thousands of calculations per second, such as calculating tables of ballistic trajectories.

### Processors and memory

To support different calculations, circuits called processors were created to process (aka execute) a list of desired calculations, with each calculation called an instruction. The instructions were specified by configuring external switches, as in the figure above. Processors used to take up entire rooms but today fit on a chip about the size of a postage stamp, containing millions or even billions of switches.

Instructions are stored in a memory. A memory is a circuit that can store 0s and 1s in each of a series of thousands of addressed locations, like a series of addressed mailboxes that each can store an envelope (the 0s and 1s). Instructions operate on data, which is also stored in memory locations as 0s and 1s.

Thus, a computer is basically a processor interacting with a memory, as depicted in the following example. In the example, a computer's processor executes program instructions stored in memory, also using the memory to store temporary results. The example program converts an hourly wage ($20/hr) into an annual salary by multiplying by 40 (hours/week) and then by 52 (weeks/year), outputting the final result to the screen.

### Instructions

- Add X, #num, Y: Adds data in memory location X to the number num, storing result in location Y.
- Sub X, #num, Y: Subtracts num from data in location X, storing result in location Y.
- Mul X, #num, Y: Multiplies data in location X by num, storing result in location Y.
- Div X, #num, Y: Divides data in location X by num, storing result in location Y.
- Jmp Z: Tells the processor that the next instruction to execute is in memory location Z.

For example, the instruction "Mul 97, #9, 98" would multiply the data in memory location 97 by the number 9, storing the result into memory location 98. So if the data in location 97 were 20, then the instruction would multiply 20 by 9, storing the result 180 into location 98. That instruction would actually be stored in memory as 0s and 1s, such as "011 1100001 001001 1100010", where 011 specifies a multiply instruction and 1100001, 001001, and 1100010 represent 97, 9, and 98 (as described previously). The following animation illustrates the storage of instructions and data in memory for a program that computes F = (9*C)/5 + 32, where C is memory location 97 and F is memory location 99.

The programmer-created sequence of instructions is called a program, application, or just app.

When powered on, the processor starts by executing the instruction at location 0, then location 1, then location 2, etc. The above program performs the calculation over and over again. If location 97 is connected to external switches and location 99 to external lights, then the computer programmer (like the women operating the ENIAC computer in the earlier picture) could set the switches to represent a particular Celsius number, and the computer would automatically output the Fahrenheit number using the lights.

### Writing computer programs

In the 1940s, programmers originally wrote each instruction using 0s and 1s, such as "001 1100001 001001 1100010". Instructions represented as 0s and 1s are known as machine instructions, and a sequence of machine instructions together form an executable program (sometimes just called an executable). Because 0s and 1s are hard to comprehend, programmers soon created programs called assemblers to automatically translate human readable instructions, such as "Mul 97, #9, 98", known as assembly language instructions, into machine instructions. The assembler program thus helped programmers write more complex programs.

In the 1960s and 1970s, programmers created high-level languages to support programming using formulas or algorithms, so a programmer could write a formula like: F = (9 / 5) * C + 32. Early high-level languages included FORTRAN (for "Formula Translator") or ALGOL (for "Algorithmic Language"), which were more closely related to how humans thought than were machine or assembly instructions.

To support high-level languages, programmers created compilers, which are programs that automatically translate high-level language programs into executable programs.

Using the above approach, an executable can only run on a particular processor type (like an x86 processor); to run a program on multiple processor types, the programmer must have the compiler generate multiple executables. Some newer high-level languages like Java use an approach that allows the same executable to run on different processor types. The approach involves having the compiler generate an executable using machine instructions of a "virtual" processor; such an executable is sometimes called bytecode. Then, the real processor runs a program, sometimes called a virtual machine, that executes the instructions in the bytecode. Such an approach may yield slower program execution, but has the advantage of portable executables.

Note (mostly for instructors): Why introduce machine-level instructions in a high-level language book? Because a basic understanding of how a computer executes programs can help students master high-level language programming. The concept of sequential execution (one instruction at a time) can be clearly made with machine instructions. Even more importantly, the concept of each instruction operating on data in memory can be clearly demonstrated. Knowing these concepts can help students understand the idea of assignment (x = x + 1) as distinct from equality, why x = y; y = x does not perform a swap, what a pointer or variable address is, and much more.

## Computer tour


The term computer has changed meaning over the years. The term originally referred to a person that performed computations by hand, akin to an accountant ("We need to hire a computer.") In the 1940s/1950s, the term began to refer to large machines like in the earlier photo. In the 1970s/1980s, the term expanded to also refer to smaller home/office computers known as personal computers or PCs ("personal" because the computer wasn't shared among multiple users like the large ones) and to portable/laptop computers. In the 2000s/2010s, the term may also cover other computing devices like pads, book readers, and smart phones. The term computer even refers to computing devices embedded inside other electronic devices such as medical equipment, automobiles, aircraft, consumer electronics, military systems, etc.

In the early days of computing, the physical equipment was prone to failures. As equipment became more stable and as programs became larger, the term software became popular to distinguish a computer's programs from the hardware on which they ran.

A computer typically consists of several components (see animation below):

- Input/output devices: A screen (or monitor) displays items to a user. The above examples displayed textual items, but today's computers display graphical items, too. A keyboard allows a user to provide input to the computer, typically accompanied by a mouse for graphical displays. Keyboards and mice are increasingly being replaced by touchscreens. Other devices provide additional input and output means, such as microphones, speakers, printers, and USB interfaces. I/O devices are commonly called peripherals.

- Storage: A disk (aka hard drive) stores files and other data, such as program files, song/movie files, or office documents. Disks are non-volatile, meaning they maintain their contents even when powered off. They do so by orienting magnetic particles in a 0 or 1 position. The disk spins under a head that pulses electricity at just the right times to orient specific particles (you can sometimes hear the disk spin and the head clicking as the head moves). New flash storage devices store 0s and 1s in a non-volatile memory, rather than disk by tunneling electrons into special circuits on the memory's chip and removing them with a "flash" of electricity that draws the electrons back out.

- Memory: RAM (random-access memory) temporarily holds data read from storage and is designed such that any address can be accessed much faster than disk, in just a few clock ticks (see below) rather than hundreds of ticks. The "random access" term comes from being able to access any memory location quickly and in arbitrary order, without having to spin a disk to get a proper location under a head. RAM is costlier per bit than disk, due to RAM's higher speed. RAM chips typically appear on a printed-circuit board along with a processor chip. RAM is volatile, losing its contents when powered off. Memory size is typically listed in bits or in bytes, where a byte is 8 bits. Common sizes involve megabytes (million bytes), gigabytes (billion bytes), or terabytes (trillion bytes).

- Processor: The processor runs the computer's programs, reading and executing instructions from memory, performing operations, and reading/writing data from/to memory. When powered on, the processor starts executing the program whose first instruction is (typically) at memory location 0. That program is commonly called the BIOS (basic input/output system), which sets up the computer's basic peripherals. The processor then begins executing a program called an operating system (OS). The operating system allows a user to run other programs and interfaces with the many other peripherals. Processors are also called CPUs (central processing units) or microprocessors (a term introduced when processors began fitting on a single chip, the "micro-" suggesting something small). Because speed is so important, a processor may contain a small amount of RAM on its own chip, called cache memory, accessible in one clock tick rather than several, for maintaining a copy of the most-used instructions/data.

- Clock: A processor's instructions execute at a rate governed by the processor's clock, which ticks at a specific frequency. Processors have clocks that tick at rates such as 1 MHz (1 million ticks/second) for an inexpensive processor ($1) like those found in a microwave oven or washing machine, to 1 GHz (1 billion ticks/second) for costlier ($10-$100) processors like those found in mobile phones and desktop computers. Executing about 1 instruction per clock tick, processors thus execute millions or billions of instructions per second.

Computers typically run multiple programs simultaneously, such as a web browser, an office application, a photo editing program, etc. The operating system actually runs a little of program A, then a little of program B, etc., switching between programs thousands of times a second.

After computers were invented and occupied entire rooms, engineers created smaller switches called transistors, which in 1958 were integrated onto a single chip called an integrated circuit, or IC. Engineers continued to make transistors smaller, leading to Moore's Law: the doubling of IC capacity roughly every 18 months, which continued for several decades.

Note: Moore actually said every 2 years. And the actual trend has varied from 18 months. The key is that doubling occurred roughly every two years, causing much improvement over time. [Wikipedia: Moore's law](http://en.wikipedia.org/wiki/Moore's_law) .

By 1971, Intel produced the first single-IC processor named the 4004, called a microprocessor (micro- suggesting something small), having 2,300 transistors. New, more powerful microprocessors appeared every few years, and by 2012, a single IC had several billion transistors containing multiple processors (each called a core).

A side note: A common way to make a PC faster is to add more RAM. A processor spends much of its time moving instructions/data between memory and storage, because not all of a program's instructions/data may fit in memory—akin to a chef who spends most of his/her time walking back and forth between a stove and pantry. Just as adding a larger table next to the stove allows more ingredients to be kept close by, a larger memory allows more instructions/data to be kept close to the processor. Moore's Law results in RAM being cheaper a few years after buying a PC, so adding RAM to a several-year-old PC can yield good speedups for little cost.

## 3.7 Language history

In 1978, Brian Kernighan and Dennis Ritchie at AT&T Bell Labs (which used computers extensively for automatic phone call routing) published a book describing a new high-level language with the simple name C, being named after another language called B (whose name came from a language called BCPL). C became the dominant programming language in the 1980s and 1990s.

In 1985, Bjarne Stroustrup published a book describing a C-based language called C++, adding constructs to support a style of programming known as object-oriented programming, along with other improvements. The unusual ++ part of the name comes from ++ being an operator in C that increases a number, so the name C++ suggests an increase or improvement over C.

In 1991, James Gosling and a team of engineers at Sun Microsystems (acquired by Oracle in 2010) began developing the Java language with the intent of creating a language whose executable could be ported to different processors, with the first public release in 1995.

The language had a C/C++ style and for portability reasons was designed to execute on a virtual machine. Java was initially intended to be run on consumer appliances like interactive TVs. Web browsers like Netscape Navigator began providing support for running Java programs within the browser, bringing much attention to the language. The Java language continues to evolve for the programming of traditional computers and consumer devices. Java should not be confused with JavaScript, which is an entirely different language used for developing web applications that was named similarly.

A January 2023 survey ranking languages by their popularity, based on programming related searches using popular search engines, yielded the following:

## 3.8 Problem solving

### Programming languages vs. problem solving

A chef may write a new recipe in English, but creating a new recipe involves more than just knowing English. Similarly, creating a new program involves more than just knowing a programming language. Programming is largely about problem solving: creating a methodical solution to a given task.

The following are real-life problem-solving situations encountered by one of this material's authors.

EX) Solving a (nonprogramming) problem: Matching socks.

A person stated a dislike for mismatching socks after doing laundry, indicating there were three kinds of socks. A friend suggested just putting the socks in a drawer and finding a matching pair each morning. The person said that finding a matching pair could take forever: Pulling out a first sock and then pulling out a second, placing them back and repeating until the second sock matches the first could go on many times (5, 10, or more).

The friend provided a better solution approach: Pull out a first sock, then pull out a second, and repeat (without placing back) until a pair matches. In the worst case, if three kinds of socks exist, then the fourth sock will match one of the first three.

EX) Sorting name tags

1,000 name tags were printed and sorted by first name into a stack. A person wishes to instead sort the tags by last name. Two approaches to solving the problem are:

- Solution approach 1: For each tag, insert that tag into the proper location in a new last-name-sorted stack.
- Solution approach 2: For each tag, place the tag into one of 26 substacks, one for last names starting with A, one for B, etc. Then, for each substack's tags (like the A stack), insert that tag into the proper location of a last-name-sorted stack for that letter. Finally combine the stacks in order (A's stack on top, then B's stack, etc.).

Solution approach 1 will be very hard; finding the correct insertion location in the new sorted stack will take time once that stack has about 100 or more items. Solution approach 2 is faster, because initially dividing into the 26 stacks is easy, and then each stack is relatively small, so insertions are easier to do.
In fact, sorting is a common problem in programming, and solution approach 2 is similar to a well-known sorting approach called radix sort.

## 3.9 Why programming

### Computing careers

While careers in law, medicine, and engineering have existed for hundreds of years, computers are relatively new so careers in computing are new too. Today, computing jobs are often ranked among the best jobs, in terms of opportunity, salary, work-life balance, job security, job satisfaction, work conditions, etc. Nearly all computing jobs require some training in programming; some jobs then focus on programming, while others instead focus on related aspects.

In a 2022 ranking (below), the top job is information security analyst (in the field of cybersecurity) and software developer is #5. [In another ranking](https://www.glassdoor.com/List/Best-Jobs-in-America-LST_KQ0,20.htm), half of the top 20 were computing jobs. Note: Rankings from different sources vary greatly; some have more engineers, human resources managers, data scientists, marketing, etc. Also, the specific ordering in a ranking is not usually substantial (like rank #2 vs. #5), and rankings change every year. However, note that most rankings consistently have several computing jobs in the top tier.

## 3.10 Why whitespace matters

### Whitespace and precise formatting

For program output, **whitespace** is any blank space or newline. Most coding activities strictly require a student program's output to exactly match the expected output, including whitespace. Students learning programming often complain:
``` "My program is correct, but the system is complaining about output whitespace. " ```

### Programming is all about precision

Programming is all about precision. Programs must be created precisely to run correctly. Ex:

- = and == have different meanings.
- Using i where j was meant can yield a hard-to-find bug.
- Declaring a variable as int when char was needed can cause confusing errors.
- Not considering that n could be 0 in sum/n can cause a program to fail entirely in rare but not insignificant cases.
- The difference between typing x/2 vs. x/2.0 can have huge impacts.
- Counting from i being 0 to i < 10 vs. i <= 10 can mean the difference between correct output and a program outputting garbage.

In programming, every little detail counts. Programmers must get in a mindset of paying extreme attention to detail.

Thus, another reason for caring about whitespace in program output is to help new programmers get into a "precision" mindset when programming. Paying careful attention to details like whitespace instructions, carefully examining feedback regarding whitespace differences, and then modifying a program to exactly match expected whitespace is an exercise in strengthening attention to detail. Such attention can lead programmers to make fewer mistakes when creating programs, thus spending less time debugging, and instead creating programs that work correctly.

## 3.11 Java example: Married-couple names

Pat Smith and Kelly Jones are engaged. What are possible last name combinations for the married couple (listing Pat first)?

Run the program below to see three possible married-couple names.
Extend the program to print the two hyphenated last name options (Smith-Jones, and Jones-Smith). Run the program again.

```Java
import java.util.Scanner;

public class ShowMarriedNames {
   public static void main(String[] args) {
      Scanner scnr = new Scanner(System.in);
      String firstName1;
      String lastName1;
      String firstName2;
      String lastName2;
      
      System.out.println("What is the first person's first name?");
      firstName1 = scnr.nextLine();
      System.out.println("What is the first person's last name?");
      lastName1  = scnr.nextLine();

      System.out.println("What is the second person's first name?");
      firstName2 = scnr.nextLine();
      System.out.println("What is the second person's last name?");
      lastName2  = scnr.nextLine();

      System.out.println("Here are some common married-couple names:");
      System.out.println(firstName1 + " " + lastName1 + " and " +
                         firstName2 + " " + lastName2);
      System.out.println(firstName1 + " and " + firstName2 + " " + lastName1);
      System.out.println(firstName1 + " and " + firstName2 + " " + lastName2);
      // FIXME: Print two hyphenated last name options, with either last name
      //        appearing first. (A hyphen can be written as "-")
      
   }
}
```
**Solution**
```Java
import java.util.Scanner;

public class ShowMarriedNames_Solution {
   public static void main(String[] args) {
      Scanner scnr = new Scanner(System.in);
      String firstName1;
      String lastName1;
      String firstName2;
      String lastName2;
      
      System.out.println("What is the first person's first name?");
      firstName1 = scnr.nextLine();
      System.out.println("What is the first person's last name?");
      lastName1  = scnr.nextLine();

      System.out.println("What is the second person's first name?");
      firstName2 = scnr.nextLine();
      System.out.println("What is the second person's last name?");
      lastName2  = scnr.nextLine();

      System.out.println("Here are some common married-couple names:");
      System.out.println(firstName1 + " " + lastName1 + " and " +
                         firstName2 + " " + lastName2);
      System.out.println(firstName1 + " and " + firstName2 + " " + lastName1);
      System.out.println(firstName1 + " and " + firstName2 + " " + lastName2);
      System.out.println(firstName1 + " and " + firstName2 + " " + lastName1 +
                         "-" + lastName2);
      System.out.println(firstName1 + " and " + firstName2 + " " + lastName2 +
                         "-" + lastName1);
   }
}
```

```
Input:
Pat
Smith
Kelly
Jones

Output:
What is the first person's first name?
What is the first person's last name?
What is the second person's first name?
What is the second person's last name?
Here are some common married-couple names:
Pat Smith and Kelly Jones
Pat and Kelly Smith
Pat and Kelly Jones
Pat and Kelly Smith-Jones
Pat and Kelly Jones-Smith
```


