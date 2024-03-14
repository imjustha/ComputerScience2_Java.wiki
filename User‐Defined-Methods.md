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