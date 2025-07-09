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


# Arrays in Java

Arrays in Java are one of the most fundamental data structures that allow us to store multiple values of the same type in a single variable. They are useful for storing and managing collections of data. Arrays in Java are objects, which makes them work differently from C/C++ in terms of memory management. For primitive arrays, elements are stored in a contiguous memory location, For non-primitive arrays, references are stored at contiguous locations, but the actual objects may be at different locations in memory.

### Key features of Arrays:

* Contiguous Memory Allocation (for Primitives): Java array elements are stored in continuous memory locations, which means that the elements are placed next to each other in memory.
* Zero-based Indexing: The first element of the array is at index 0.
* Fixed Length: Once an array is created, its size is fixed and cannot be changed.
* Can Store Primitives & Objects: Java arrays can hold both primitive types (like int, char, boolean, etc.) and objects (like String, Integer, etc.)

Example: This example demonstrates how to initialize an array and traverse it using a for loop to print each element.

           public class Main {
             public static void main(String[] args) {

             // initializing array
            int[] arr = { 1, 2, 3, 4, 5 };

            // size of array
            int n = arr.length;

            // traversing array
            for (int i = 0; i < n; i++)
                System.out.print(arr[i] + " ");
            }
          }

# Basics of Arrays in Java
There are some basic operations we can start with as mentioned below:

### 1. Array Declaration
To declare an array in Java, use the following syntax: 
    
        type[] arrayName;

* type: The data type of the array elements (e.g., int, String).
* arrayName: The name of the array.

Note: The array is not yet initialized.

### 2. Create an Array
To create an array, you need to allocate memory for it using the [new keyword].

        // Creating an array of 5 integers
        int[] numbers = new int[5]; 

This statement initializes the numbers array to hold 5 integers. The default value for each element is 0.

### 3. Access an Element of an Array
We can access array elements using their index, which starts from 0:

        // Setting the first element of the array
        numbers[0] = 10; 

        // Accessing the first element
        int firstElement = numbers[0]; 

The first line sets the value of the first element to 10. The second line retrieves the value of the first element.

### 4. Change an Array Element
To change an element, assign a new value to a specific index:

           // Changing the first element to 20
           numbers[0] = 20; 

### 5. Array Length
We can get the length of an array using the length property:

           // Getting the length of the array
          int length = numbers.length; 
 
Now, we have completed with basic operations so let us go through the in-depth concepts of Java Arrays, through the diagrams, examples, and explanations.

# In-Depth Concepts of Java Array
Following are some important points about Java arrays.

### Array Properties
* In Java, all arrays are dynamically allocated.
* Arrays may be stored in contiguous memory [consecutive memory locations].
* Since arrays are objects in Java, we can find their length using the object property length. This is different from C/C++, where we find  length using size of.
* A Java array variable can also be declared like other variables with [] after the data type.
* The variables in the array are ordered, and each has an index beginning with 0.
* Java array can also be used as a static field, a local variable, or a method parameter.

An array can contain primitives (int, char, etc.) and object (or non-primitive) references of a class, depending on the definition of the array. In the case of primitive data types, the actual values might be stored in contiguous memory locations (JVM does not guarantee this behavior). In the case of class objects, the actual objects are stored in a heap segment.

Java Arrays

![image](https://github.com/user-attachments/assets/e804518a-15b3-4b22-836a-6b0773c29b40)

Note: This storage of arrays helps us randomly access the elements of an array [Support Random Access].

### Creating, Initializing, and Accessing an Arrays in Java

For understanding the array we need to understand how it actually works. To understand this follow the flow mentioned below:

* Declare
* Initialize
* Access

### 1. Declaring an Array
The general form of array declaration is 

          Method 1:
          type var-name[]; 

          Method 2:
          type[] var-name;

The element type determines the data type of each element that comprises the array. Like an array of integers, we can also create an array of other primitive data types like char, float, double, etc., or user-defined data types (objects of a class).

### 2. Initialization an Array in Java
When an array is declared, only a reference of an array is created. The general form of new as it applies to one-dimensional arrays appears as follows: 

           var-name = new type [size];

Here, type specifies the type of data being allocated, size determines the number of elements in the array, and var-name is the name of the array variable that is linked to the array. To use new to allocate an array, you must specify the type and number of elements to allocate.

Example: 

           // declaring array 
           int intArray[];

           // allocating memory to array 
           intArray = new int[20];   

           // combining both statements in one 
           int[] intArray = new int[20]; 

Note: The elements in the array allocated by new will automatically be initialized to zero (for numeric types), false (for boolean), or null (for reference types).

## Array Literal in Java
In a situation where the size of the array and variables of the array are already known, array literals can be used. 

           // Declaring array literal  
           int[] intArray = new int[]{ 1,2,3,4,5,6,7,8,9,10 }; 

* The length of this array determines the length of the created array.
* There is no need to write the new int[] part in the latest versions of Java.

### 3. Accessing Java Array Elements using for Loop
Now , we have created an Array with or without the values stored in it. Access becomes an important part to operate over the values mentioned within the array indexes using the points mentioned below:

* Each element in the array is accessed via its index.
* The index begins with 0 and ends at (total array size)-1.
* All the elements of array can be accessed using Java for Loop.
* Let us check the syntax of basic for loop traverse an array:

              // Accessing the elements of the specified array
              for (int i = 0; i < arr.length; i++)
                    System.out.println("Element at index " + i + " : "+ arr[i]);

### Common Operations
The below table demonstrates the common array operations


Operation | Example
-- | --
Sort | Arrays.sort(arr);
Search | Arrays.binarySearch(arr, key);
Copy | int[] copy = Arrays.copyOf(arr, len);
Fill | Arrays.fill(arr, 0);

***

## Advantages of Java Arrays

_**Efficient Access**_ :- Accessing an element by its index is fast and has constant time complexity, O(1).

_**Memory Management**_ :- Arrays have fixed size, which makes memory management straightforward and predictable.

_**Data Organization**_ :- Arrays help organize data in a structured manner, making it easier to manage related elements.

## Disadvantages of Java Arrays

_**Fixed Size**_ :- Once an array is created, its size cannot be changed, which can lead to memory waste if the size is overestimated or insufficient storage if underestimated.

_**Type Homogeneity**_ :- Arrays can only store elements of the same data type, which may require additional handling for mixed types of data.

_**Insertion and Deletion**_ :- Inserting or deleting elements, especially in the middle of an array, can be costly as it may require shifting elements.

## Common Mistakes To Avoid

The common mistakes that can occur when working with arrays in Java are listed below:

_**Accessing Out-of-Bounds Index**_ :- When we try to access an index that is outside the range of the array (i.e, negative index or index greater than or equal to the array's length) it will thrown an index ArrayIndexOutOfBoundsException. Always ensure that the index is within the bounds, which should be between 0 and array.length - 1.

_**Assuming Array Size Can Change**_ :- Java arrays are fixed in size. Attempting to change the size of an array (like adding or removing elements) is not possible directly.

_**Not Initializing Array Elements**_ :- If we create an array but do not explicitly initialize its elements, Java will automatically assign default values based on the type.

* For numeric types (e.g., int, double): The default value is 0.
* For boolean arrays: The default value is false.
* For object arrays: The default value is null.

## Best Practices
The best practices when working with arrays in Java are listed below:

* Use For-Each Loop When Possible (Avoids Index Errors): 
The for-each loop is a best way to iterate over arrays elements without worrying about index-out-of-bounds errors. It reduces the risk of accessing invalid indices.

* Check Array Length Before Accessing Elements: 
Always check the length of the array using array.length before attempting to access an element. This helps prevent ArrayIndexOutOfBoundsException.

* Use Arrays.copyOf() Instead of Manual Copying: 
If you need to copy an array, use Arrays.copyOf() rather than manually copying each element with a loop.

* Prefer ArrayList if Dynamic Resizing is Needed: 
If you require a collection that can dynamically resize (add or remove elements), consider using ArrayList instead of an array.

