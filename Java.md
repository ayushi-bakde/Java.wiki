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

# Java Strings

In Java, a String is the type of object that can store a sequence of characters enclosed by double quotes, and every character is stored in 16 bits, i.e., using UTF 16-bit encoding. A string acts the same as an array of characters. Java provides a robust and flexible API for handling strings, allowing for various operations such as concatenation, comparison, and manipulation.

Example:  

String name = "Geeks";

String num = "1234"

### Ways of Creating a Java String

There are two ways to create a string in Java: 

* String Literal
* Using new Keyword
Syntax:  <String_Type> <string_variable> = "<sequence_of_string>";  

### 1. String literal (Static Memory)
To make Java more memory efficient (because no new objects are created if it exists already in the string constant pool). 

**Example: String demoString = “GeeksforGeeks”;**

### 2. Using new keyword (Heap Memory)

* String s = new String("Welcome");
* In such a case, JVM will create a new string object in normal (non-pool) heap memory and the literal "Welcome" will be placed in the string constant pool. The variable s will refer to the object in the heap (non-pool)

In the given example only one object will be created. Firstly JVM will not find any string object with the value "Welcome" in the string constant pool, so it will create a new object. After that it will find the string with the value "Welcome" in the pool, it will not create a new object but will return the reference to the same instance.

**Example: String demoString = new String (“GeeksforGeeks”);**

## Interfaces and Classes in Strings in Java

1. CharBuffer: This class implements the CharSequence interface. This class is used to allow character buffers to be used in place of CharSequences. An example of such usage is the regular-expression package java.util.regex.
2. String: It is a sequence of characters. In Java, objects of String are immutable which means a constant and cannot be changed once created.

## CharSequence Interface

CharSequence Interface is used for representing the sequence of Characters in Java. Classes that are implemented using the CharSequence interface are mentioned below and these provides much of functionality like substring, lastoccurence, first occurence, concatenate , toupper, tolower etc.

1. String
2. StringBuffer
3. StringBuilder

### 1. String

String is an immutable class which means a constant and cannot be changed once created and if wish to change , we need to create an new object and even the functionality it provides like toupper, tolower, etc all these return a new object , its not modify the original object. It is automatically thread safe.

Syntax:

            // Method 1
            String str= "geeks";

           // Method 2 
           String str= new String("geeks")

### 2. StringBuffer

StringBuffer is a peer class of String, it is mutable in nature and it is thread safe class , we can use it when we have multi threaded environment and shared object of string buffer i.e, used by mutiple thread. As it is thread safe so there is extra overhead, so it is mainly used for multithreaded program.

Syntax:

                StringBuffer demoString = new StringBuffer("GeeksforGeeks");

### 3. StringBuilder

StringBuilder in Java represents an alternative to String and StringBuffer Class, as it creates a mutable sequence of characters and it is not thread safe. It is used only within the thread , so there is no extra overhead , so it is mainly used for single threaded program.

Syntax:

                StringBuilder demoString = new StringBuilder(); demoString.append("GFG"); 

### 4. StringTokenizer

StringTokenizer class in Java is used to break a string into tokens. 

Example:
<p align="center" width="100%">
<img width="400" height="250" alt="image" src="https://github.com/user-attachments/assets/f4c900cd-163e-469f-a32c-31069ab5e332" />
</p>

## String Methods in Java


String Methods | Description
-- | --
[int length()](https://www.geeksforgeeks.org/java-string-length-method-with-examples/) | Returns the number of characters in the String.
[Char charAt(int i)](https://www.geeksforgeeks.org/java-string-charat-method-example/) | Returns the character at ith index.
[String substring (int i)](https://www.geeksforgeeks.org/substring-in-java/) | Return the substring from the ith  index character to end.
[String substring (int i, int j)](https://www.geeksforgeeks.org/substring-in-java/) | Returns the substring from i to j-1 index.
[String concat( String str)](https://www.geeksforgeeks.org/java-string-concat-examples/) | Concatenates specified string to the end of this string.
[int indexOf (String s)](https://www.geeksforgeeks.org/java-string-indexof/) | Returns the index within the string of the first occurrence of the specified string.If String s is not present in input string then -1 is returned as the default value.
[int indexOf (String s, int i)](https://www.geeksforgeeks.org/java-string-indexof/) | Returns the index within the string of the first occurrence of the specified string, starting at the specified index.
[Int lastIndexOf( String s)](https://www.geeksforgeeks.org/java-lang-string-lastindexof-method/) | Returns the index within the string of the last occurrence of the specified string.If String s is not present in input string then -1 is returned as the default value.
[boolean equals( Object otherObj)](https://www.geeksforgeeks.org/boolean-equals-method-in-java-with-examples/) | Compares this string to the specified object.
[boolean  equalsIgnoreCase (String anotherString)](https://www.geeksforgeeks.org/java/java-string-equalsignorecase-method-with-examples/) | Compares string to another string, ignoring case considerations.
[int compareTo( String anotherString)](https://www.geeksforgeeks.org/java-lang-string-compareto/) | Compares two string lexicographically.
[int compareToIgnoreCase( String anotherString) ](https://www.geeksforgeeks.org/java-string-compareto-method-with-examples/) | Compares two string lexicographically, ignoring case considerations.Note: In this case, it will not consider case of a letter (it will ignore whether it is uppercase or lowercase).
[String toLowerCase()](https://www.geeksforgeeks.org/java-string-tolowercase-examples/) | Converts all the characters in the String to lower case.
[String toUpperCase()](https://www.geeksforgeeks.org/java-touppercase-examples/) | Converts all the characters in the String to upper case.
[String trim()](https://www.geeksforgeeks.org/java-string-trim-method-example/) | Returns the copy of the String, by removing whitespaces at both ends. It does not affect whitespaces in the middle.
[String replace (char oldChar, char newChar)](https://www.geeksforgeeks.org/java-lang-string-replace-method-java/) | Returns new string by replacing all occurrences of oldChar with newChar.Note: s1 is still feeksforfeeks and s2 is geeksgorgeeks
[boolean contains(CharSequence sequence)](https://www.geeksforgeeks.org/java-string-contains-method-example/) | Returns true if string contains contains the given string.
[Char[] toCharArray():](https://www.geeksforgeeks.org/java-string-tochararray-example/) | Converts this String to a new character array.
[boolean startsWith(String prefix)](https://www.geeksforgeeks.org/string-startswith-method-in-java-with-examples/) | Return true if string starts with this prefix.

# StringBuffer Class in Java

### Features of StringBuffer Class

The key features of StringBuffer class are listed below:

* Unlike String, we can modify the content of the StringBuffer without creating a new object.
* StringBuffer has an initial capacity, and it can also be adjusted later with the help of the ensureCapacity() method.
* With the help of the append() method, we can add characters, strings, or objects at the end of the StringBuffer.
* With the help of the insert() method, we can insert characters, strings, or objects at a specified position in the StringBuffer.
* With the help of the delete() method, we can remove characters from the StringBuffer.
* With the help of reverse() method, we can reverse the order of characters in the StringBuffer.

                  //Demonstrating String Buffer
                  public class Geeks {
                   public static void main(String[] args){
      
      	             // Creating StringBuffer
                     StringBuffer s = new StringBuffer();
      
      	            // Adding elements in StringBuffer
                    s.append("Hello");
                    s.append(" ");
                    s.append("world");
        
      	            // String with the StringBuffer value
      	            String str = s.toString();
                    System.out.println(str);
                }
              }

### Examples of Java StringBuffer Method

**1. append() Method**

The append() method concatenates the given argument with this string.

Example: 

                  import java.io.*;
                    class Geeks {
                    public static void main(String args[]) {
                      StringBuffer sb = new StringBuffer("Hello ");
                      sb.append("Java"); // now original string is changed
                      System.out.println(sb);
                    }
                  } Output: Hello Java


**2. insert() Method**

The insert() method inserts the given string with this string at the given position. 

Example:


                    import java.io.*;
                    class Geeks {
                    public static void main(String args[]) {
                      StringBuffer sb = new StringBuffer("Hello ");
                      sb.insert(1, "Java"); // now original string is changed
                      System.out.println(sb);
                    }
                  } Output: HJavaello


**3. replace() Method**

The replace() method replaces the given string from the specified beginIndex and endIndex-1.

Example: 


                    import java.io.*;
                    class Geeks {
                    public static void main(String args[]) {
                      StringBuffer sb = new StringBuffer("Hello");
                      sb.replace(1, 3, "Java");
                      System.out.println(sb);
                    }
                  } Output: HJavalo

               

**4. delete() Method**

The delete() method is used to delete the string from the specified beginIndex to endIndex-1.

Example:


                   
                    import java.io.*;
                    class Geeks {
                    public static void main(String args[]) {
                      StringBuffer sb = new StringBuffer("Hello");
                      sb.delete(1, 3);
                      System.out.println(sb);
                    }
                  } Output: Hlo


**5. reverse() Method**

The reverse() method of the StringBuffer class reverses the current string. 

Example: 

                   import java.io.* ;
                   class Geeks {
                     public static void main(String args[]) {
                       StringBuffer sb = new StringBuffer("Hello");
                       sb.reverse();
                       System.out.println(sb);
                     }
                   } Output: olleH

# Collections in Java

In Java, the Collection interface **(java.util.Collection)** and Map interface **(java.util.Map)** are the two main “root” interfaces of Java collection classes.

## Interfaces that Extend the Java Collections Interface

**1. List Interface**

This is a child interface of the collection interface. This interface is dedicated to the data of the list type in which we can store all the ordered collections of the objects. This also allows duplicate data to be present in it. This list interface is implemented by various classes like ArrayList, Vector, Stack, etc. Since all the subclasses implement the list, we can instantiate a list object with any of these classes. 

For example: 

                 List <T> al = new ArrayList<> (); 
                 List <T> ll = new LinkedList<> (); 
                 List <T> v = new Vector<> (); 
                 Where T is the type of the object 


### The classes which implement the List interface are as follows:

**i). ArrayList**

ArrayList provides us with dynamic arrays in Java. Though, it may be slower than standard arrays but can be helpful in programs where lots of manipulation in the array is needed. The size of an ArrayList is increased automatically if the collection grows or shrinks if the objects are removed from the collection. Java ArrayList allows us to randomly access the list. ArrayList can not be used for primitive types, like int, char, etc. We will need a wrapper class for such cases. 

**Let's understand the ArrayList with the following example:**

                       // Java program to demonstrate the
                      // working of ArrayList
                      import java.io.*;
                      import java.util.*;
                      class GFG {
                         // Main Method
                         public static void main(String[] args) {

                         // Declaring the ArrayList with
                        // initial size n
                        ArrayList<Integer> al = new ArrayList<Integer>();

                        // Appending new elements at
                       // the end of the list
                       for (int i = 1; i <= 5; i++)
                       al.add(i);

                       // Printing elements
                       System.out.println(al);

                      // Remove element at index 3
                      al.remove(3);

                      // Displaying the ArrayList
                     // after deletion
                     System.out.println(al);

                     // Printing elements one by one
                     for (int i = 0; i < al.size(); i++)
                        System.out.print(al.get(i) + " ");
                  }
             }
             Output : [1, 2, 3, 4, 5]
                      [1, 2, 3, 5]
                       1 2 3 5 

**ii). LinkedList**

The LinkedList class is an implementation of the LinkedList data structure which is a linear data structure where the elements are not stored in contiguous locations and every element is a separate object with a data part and address part. The elements are linked using pointers and addresses. Each element is known as a node. 

**Let's understand the LinkedList with the following example:**


    import java.io.*;
    import java.util.*;
    class GFG {

    // Main Method
    public static void main(String[] args)
    {

        // Declaring the LinkedList
        LinkedList<Integer> ll = new LinkedList<Integer>();

        // Appending new elements at
        // the end of the list
        for (int i = 1; i <= 5; i++)
            ll.add(i);

        // Printing elements
        System.out.println(ll);

        // Remove element at index 3
        ll.remove(3);

        // Displaying the List
        // after deletion
        System.out.println(ll);

        // Printing elements one by one
        for (int i = 0; i < ll.size(); i++)
            System.out.print(ll.get(i) + " ");
    }
    }
             Output : [1, 2, 3, 4, 5]
                      [1, 2, 3, 5]
                       1 2 3 5 

**iii). Vector**
A vector provides us with dynamic arrays in Java. Though, it may be slower than standard arrays but can be helpful in programs where lots of manipulation in the array is needed. This is identical to ArrayList in terms of implementation. However, the primary difference between a vector and an ArrayList is that a Vector is synchronized and an ArrayList is non-synchronized. 

**Let's understand the Vector with an example:**


    import java.io.*;
    import java.util.*;

    class GFG {

    // Main Method
    public static void main(String[] args)
    {

        // Declaring the Vector
        Vector<Integer> v = new Vector<Integer>();

        // Appending new elements at
        // the end of the list
        for (int i = 1; i <= 5; i++)
            v.add(i);

        // Printing elements
        System.out.println(v);

        // Remove element at index 3
        v.remove(3);

        // Displaying the Vector
        // after deletion
        System.out.println(v);

        // Printing elements one by one
        for (int i = 0; i < v.size(); i++)
            System.out.print(v.get(i) + " ");
    }
    }
             Output : [1, 2, 3, 4, 5]
                      [1, 2, 3, 5]
                       1 2 3 5 


**iv). Stack**

Stack class models and implements the Stack data structure. The class is based on the basic principle of last-in-first-out. In addition to the basic push and pop operations, the class provides three more functions empty, search, and peek. The class can also be referred to as the subclass of Vector. 

**Let's understand the stack with an example:**


     import java.util.*;
     public class GFG {

    // Main Method
    public static void main(String args[])
    {
        Stack<String> stack = new Stack<String>();
        stack.push("Geeks");
        stack.push("For");
        stack.push("Geeks");
        stack.push("Geeks");

        // Iterator for the stack
        Iterator<String> itr = stack.iterator();

        // Printing the stack
        while (itr.hasNext()) {
            System.out.print(itr.next() + " ");
        }

        System.out.println();

        stack.pop();

        // Iterator for the stack
        itr = stack.iterator();

        // Printing the stack
        while (itr.hasNext()) {
            System.out.print(itr.next() + " ");
        }
      }
    } 
      Output : Geeks For Geeks Geeks 
               Geeks For Geeks 

**2. Set Interface**

A set is an unordered collection of objects in which duplicate values cannot be stored. This collection is used when we wish to avoid the duplication of the objects and wish to store only the unique objects. This set interface is implemented by various classes like HashSet, TreeSet, LinkedHashSet, etc. Since all the subclasses implement the set, we can instantiate a set object with any of these classes. 

For example:

           Set<T> hs = new HashSet<> (); 
           Set<T> lhs = new LinkedHashSet<> (); 
           Set<T> ts = new TreeSet<> (); 
           Where T is the type of the object

**The following are the classes that implement the Set interface:**

**i). HashSet**

The HashSet class is an inherent implementation of the hash table data structure. The objects that we insert into the HashSet do not guarantee to be inserted in the same order. The objects are inserted based on their hashcode. This class also allows the insertion of NULL elements.
 
**Let's understand HashSet with an example:**

      // Java program to demonstrate the
     // working of a HashSet
     import java.util.*;

     public class HashSetDemo {

    // Main Method
    public static void main(String args[])
    {
        // Creating HashSet and
        // adding elements
        HashSet<String> hs = new HashSet<String>();

        hs.add("Geeks");
        hs.add("For");
        hs.add("Geeks");
        hs.add("Is");
        hs.add("Very helpful");

        // Traversing elements
        Iterator<String> itr = hs.iterator();
        while (itr.hasNext()) {
            System.out.println(itr.next());
        }
    }
    } Output : Very helpful
               Geeks
               For
               Is

**ii). LinkedHashSet**

A LinkedHashSet is very similar to a HashSet. The difference is that this uses a doubly linked list to store the data and retains the ordering of the elements. 

**Let's understand the LinkedHashSet with an example:**

        // Java program to demonstrate the
        // working of a LinkedHashSet
        import java.util.*;

        public class LinkedHashSetDemo {

    // Main Method
    public static void main(String args[])
    {
        // Creating LinkedHashSet and
        // adding elements
        LinkedHashSet<String> lhs
            = new LinkedHashSet<String>();

        lhs.add("Geeks");
        lhs.add("For");
        lhs.add("Geeks");
        lhs.add("Is");
        lhs.add("Very helpful");

        // Traversing elements
        Iterator<String> itr = lhs.iterator();
        while (itr.hasNext()) {
            System.out.println(itr.next());
        }
    }
    }
     Output : Geeks
              For
              Is
              Very helpful

**3. Map Interface**

A map is a data structure that supports the key-value pair for mapping the data. This interface doesn't support duplicate keys because the same key cannot have multiple mappings, however, it allows duplicate values in different keys. A map is useful if there is data and we wish to perform operations on the basis of the key. This map interface is implemented by various classes like HashMap, TreeMap etc. Since all the subclasses implement the map, we can instantiate a map object with any of these classes. 

For example:

         Map<T> hm = new HashMap<> (); 
         Map<T> tm = new TreeMap<> ();
         Where T is the type of the object. 

**The frequently used implementation of a Map interface is a HashMap:**

**HashMap :**

HashMap provides the basic implementation of the Map interface of Java. It stores the data in (Key, Value) pairs. To access a value in a HashMap, we must know its key. HashMap uses a technique called Hashing. Hashing is a technique of converting a large String to a small String that represents the same String so that the indexing and search operations are faster. HashSet also uses HashMap internally. 

Let's understand the HashMap with an example:

      // Java program to demonstrate the
     // working of a HashMap
     import java.util.*;

    public class HashMapDemo {

    // Main Method
    public static void main(String args[])
    {
        // Creating HashMap and
        // adding elements
        HashMap<Integer, String> hm
            = new HashMap<Integer, String>();

        hm.put(1, "Geeks");
        hm.put(2, "For");
        hm.put(3, "Geeks");

        // Finding the value for a key
        System.out.println("Value for 1 is " + hm.get(1));

        // Traversing through the HashMap
        for (Map.Entry<Integer, String> e : hm.entrySet())
            System.out.println(e.getKey() + " "
                               + e.getValue());
    }
    }

