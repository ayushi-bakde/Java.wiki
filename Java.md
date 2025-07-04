<ins>Java</ins> is a high-level, object-oriented programming language developed by Sun Microsystems in 1995. It is platform-independent, which means we can write code once and run it anywhere using the Java Virtual Machine (JVM). Java is mostly used for building desktop applications, web applications, Android apps, and enterprise systems.

### Java Datatypes :-
<p align="center" width="100%">
<img src="https://github.com/user-attachments/assets/3f288063-ba12-4d7b-bfb4-bda76de08f49" width="480">
</p>

### Decision Making in Java (if, if-else, switch, break, continue, jump) :- 
A programming language uses control statements to control the flow of execution of a program based on certain conditions. These are used to cause the flow of execution to advance and branch based on changes to the state of a program. Java provides several control statements to manage program flow, including:

 * Conditional Statements: if, if-else, nested-if, if-else-if
 * Switch-Case: For multiple fixed-value checks
 * Jump Statements: break, continue, return

### Java if Statement :-
The if statement is the most simple decision-making statement. It is used to decide whether a certain statement or block of statements will be executed or not i.e. if a certain condition is true then a block of statements is executed otherwise not. 

**Syntax**:                                             

     if(condition)  { 

     // Statements to execute if   

     // condition is true 

     }

### Java if-else Statement :-
The if statement alone tells us that if a condition is true it will execute a block of statements and if the condition is false it won't. But what if we want to do something else if the condition is false? Here, comes the "else" statement. We can use the else statement with the if statement to execute a block of code when the condition is false. 

**Syntax**: 

    if(condition){

    // Executes this block if     

    // condition is true

    }else{

    // Executes this block if     

    // condition is false

    }

### Java nested-if Statement :- 
A nested if is an if statement that is the target of another if or else. Nested if statements mean an if statement inside an if statement. Yes, java allows us to nest if statements within if statements. i.e, we can place an if statement inside another if statement. 

**Syntax:** 

    if (condition1)  {    

    // Executes when condition1 is true    

    if (condition2)

    {       

    // Executes when condition2 is true    

    } 

    }

### Java if-else-if ladder :- 
Here, a user can decide among multiple options.The if statements are executed from the top down. As soon as one of the conditions controlling the if is true, the statement associated with that 'if' is executed, and the rest of the ladder is bypassed. If none of the conditions is true, then the final else statement will be executed. There can be as many as 'else if' blocks associated with one 'if' block but only one 'else' block is allowed with one 'if' block.

**Syntax**:

    if (condition1) {

    // code to be executed if condition1 is true

    } else if (condition2) {

    // code to be executed if condition2 is true

    } else {

    // code to be executed if all conditions are false

    }

### Java Switch Case :- 
The switch statement is a multiway branch statement. It provides an easy way to dispatch execution to different parts of code based on the value of the expression. 

**Syntax**: 

    switch (expression) {

    case value1:

    // code to be executed if expression == value1

    break;

    case value2:

    // code to be executed if expression == value2

    break;

    // more cases...

    default:

    // code to be executed if no cases match

    }

### jump Statements :- 
Java supports three jump statements: break, continue and return. These three statements transfer control to another part of the program. 

***Break***: In Java, a break is majorly used for: 
* Terminate a sequence in a switch statement.
* To exit a loop.
* Used as a "civilized" form of goto.

**Continue**: Sometimes it is useful to force an early iteration of a loop. That is, you might want to continue running the loop but stop processing the remainder of the code in its body for this particular iteration. This is, in effect, a goto just past the body of the loop, to the loop's end. The continue statement performs such an action. 

For eg. :- 

        // Java program to demonstrates the use of continue in an if statement

        import java.util.*;
        class Geeks {
          public static void main(String args[]) {
             for (int i = 0; i < 10; i++) {
          
                // If the number is even
                // skip and continue
                if (i % 2 == 0)
                continue;

                // If number is odd, print it
                System.out.print(i + " ");
             }
          }
       }

### Java Loops

In Java, there are three types of Loops, which are listed below:

* for loop
* while loop
* do-while loop

1. for loop :- 
The for loop is used when we know the number of iterations (we know how many times we want to repeat a task). The for statement includes the initialization, condition, and increment/decrement in one line. 

Syntax:

    for (initialization; condition; increment/decrement) {

    // code to be executed
    }

Enhanced for loop (for each)
This loop is used to iterate over arrays or collections.

Syntax:

    for (dataType variable : arrayOrCollection) {

    // code to be executed
    }

    // Java program to demonstrate 
    // the working of for each loop
    import java.io.*;

    class Geeks {
      public static void main(String[] args) {
         String[] names = { "Sweta", "Gudly", "Amiya" };
         for (String name : names) {
            System.out.println("Name: " + name);
         }
      }
    }

2. while Loop :- 
A while loop is used when we want to check the condition before executing the loop body.

Syntax:

    while (condition) {
    // code to be executed
    }

For eg.

    // Java program to demonstrates 
    // the working of while loop
    import java.io.*;
    class Geeks {
      public static void main(String[] args) {
          int i = 0;
          while (i <= 10) {
            System.out.print(i + " ");
            i++;
          }
       }
    }

3. do-while Loop :- 
The do-while loop ensures that the code block executes at least once before checking the condition.

Syntax:

    do {
     // code to be executed
    } while (condition);

For eg.

     // Java program to demonstrates 
    // the working of do-while loop
    import java.io.*;

     class Geeks {
          public static void main(String[] args) {
              int i = 0;
              do {
                System.out.print(i + " ");
                i++;
              } while (i <= 10);
          }
     }

### Java Continue Statement
In Java, the continue statement is used inside the loops such as for, while, and do-while to skip the current iteration and move directly to the next iteration of the loop.

Example:

       // Java Program to illustrate the use of continue statement
       public class Geeks {
          public static void main(String args[]) {      
           // For loop for iteration
           for (int i = 0; i <=5; i++) {
              // Check condition for continue
              // skip the execution of loop when i==3                  
               if (i == 3)
                  continue;
                  System.out.print(i + " ");
           }
        }
      }

### Java Break Statement :-
The Break Statement in Java is a control flow statement used to terminate loops and switch cases. As soon as the break statement is encountered from within a loop, the loop iterations stop there, and control returns from the loop immediately to the first statement after the loop. 

Example:

             // Java Program to Illustrate break statement
             import java.io.*;
             class GFG {
             public static void main (String[] args) {
             //assigning n as integer value
             int n = 1;
      
            //passing n to switch
           // it will check n and display output accordingly
           switch(n) {
          
           case 1: 
             System.out.println("GFG");
             break;
           case 2:
             System.out.println("Second Case");
             break;
          default:
            System.out.println("default case");
          }
       }
    }


