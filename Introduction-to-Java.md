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
