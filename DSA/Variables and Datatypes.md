# Creating a Java File 

Java's file has the extensions of the .java , Whenever you are willing to create java file or file you want to to be identified as java file simply end the file name with the extension of .java  
# Boilerplate Code

Every coding language has the boilerplate code or you can say a starter code that is basic structure code for that language.

**Boilerplate code** is a section of code that you must include in many different places with little or no change.

It does not actually solve your specific problem. It simply sets up the environment so your program can run. Think of it as the standard "legal fine print" or a pre-printed form that you must fill out before you can start writing your actual content. 

Why Do We Need It?

- **Initial Setup:** It tells the computer how to load and start the program.
- **Standard Rules:** It connects the necessary tools and libraries behind the scenes.
- **Structural Requirement:** The programming language strictly requires it to function

``` 
// BOILERPLATE: You must write this every single time public class Main { 
	public static void main(String[] args) { 
	// ACTUAL CODE: This is the only part doing real work 
	System.out.println("Hello"); } 
 } // BOILERPLATE
```

This is the example code of java's boilerplate code that need to be always written down for every code file that you are defining as Java's Compiler that JVM (Java's Virtual machine) look for the main function and usually you will find main function in almost every code file of any language cause this is the function from the execution of the code actual start's.

# Output in Java 

To print an output in java you have the statement or line that magically print the output for you . **Note Every thing in java is in the form of classes or objects which we'll explore in OOP's concepts.**

So , this magical statement goes like this 

**System.out.print("Hello World")**; // Anything that written inside the "" is treated as string and printed as it is.

Now here 
	System goes for class that has the out object and with the help of this out object we access the print function which helps us to print any statement in the output console.

To execute the java code there are major two commands that allows to execute the code and that is 

1. javac filename.java 
2. java filename 

**NOTE : after every statement in java a  (;) semicolon symbol is compulsory as it denotes the end of the statement**

you have two to print statements 

1. print()
2. println() which print an out put and move the cursor to the next line.

# Print Pattern 

So , lets explore our very first implementation of the print statement to print the pattern.

![[Pasted image 20260822111424.png|205]]

So here we will practically print out stars with the help of our print statement that we learned. **NOTE : the asterisk key on your keyboard is treated as the start in programming**

```
public class JavaPttern{
	public static void main (String args[]){
		System.out.println("****");
		System.out.println("***");
		System.out.println("**");
		System.out.println("*");
	}
}
```

# Variables in Java


![[Pasted image 20260822112100.png]]

So , here we are understanding the fundamental concept of the programming that is **Variables**.

Variables means to say this are value that changes over the period of time in the program.

Other most important term that goes here is of **Literals** and this are the values that never changes or remains as it is . 

for example 2 will remain 2 it won't become 3 or 4 so its there universal truth . 

So there are multiple types of literals in java this are :

1. Number literals : 1,2,3,4,5,6
2. Character literals : a , b, c ,d , @

#### How to define variables in the java 

So , in order to define the variables in java you need to first define there datatypes and the definition goes something like this 

**int a = 10 ;** 

1. int stands as integer type value
2. "a" is an name for that value 
3. 10 is the value assigned to the variable name "a"

![[Pasted image 20260822112907.png]]

So , you can visualize how values are stored in memory.
As you can see the image above that shows the memory representation of variables were every variables value gets the reserved place to store the value and the name to that memory location is given as the variable name.
Here every memory blocks has the memory address like 1003 , 104 , 200010 etc.

```
public class javaVariables{
	public static void main(Stirng args[]){
		int a = 10 ;
		int b = 5 ;
		System.out.println(a);
		System.out.println(b);
		String name = "Tony Strak";
		System.out.println(name);
		
		// you can also change the value for any variable were you need the 
		change in the value.
		
		a = 50 ;
		System.out.println(a);
	}
} 
```

# Datatype in Java

There are two categories of datatypes in java 

1. Primitive types that are already pre -defined by the java.
2. Non - primitive types that are explicitly created by the developers .

![[Pasted image 20260822113920.png]]

In our basic programming initially we'll be discussing Primitive Datatypes first. 

Java is the typed language which means you need to explicitly define the types of the values first in order for java compiler to understand what type of variable you are trying to define and the memory it needs.

So languages were you need to explicitly define the types are C++ , JAVA , PYTHON , C# etc . 

Languages that need not to define the types explicitly is JAVASCRIPT (popularly know as JS).

```
public class javaDatatypes{
	public static voud main(String args[]){
		byte b = 8;
		System.out.println(b);
		char a = 'a';
		System.out.println(ch);
		boolean var = true ;
		float price = 10.5;
		int number = 25;
		//long 
		//double 
		short n = 240 // not used very often.
	} 
}
```

#### Size of Datatype 

Now the question here comes is that why do we have this many datatypes existing , why can't we have only few of them to represent or define the values. 

The Reason here is every datatypes has its significant type size and as per that size the memory allocations is done.

The size in the memory is measured in terms of bytes were :

0 or 1 =  1 bits 

therefore the combination 8 bits such 0's and 1's form 1 byte in the computer.


![[Pasted image 20260822115217.png]]


# Sum of a & b 

So here let us solve a small problem that finding the sum of a and b 


```
public class Sum{
	public static void main(String args[]){
		int a = 10;
		int b = 20;
		int sum = a+b;
		System.out.println(sum);
	}
}
```

memory visualization 

![[Pasted image 20260822115542.png]]


# Comments in Java

Comments are lines of code ignored by the compiler or interpreter, written solely to help developers understand what a specific piece of code does.

![[Pasted image 20260822120045.png|234]]

So , therefore whenever I want to explain an developer or communicate what the specific piece of code does for me it is defined with  the help  of comment.

There are two of defining comment that is shown in the image above. 

# inputs in java 

![[Pasted image 20260822120551.png|234]]

Now here we are trying to learn how the values can be taken from the user side.

```
import java.util.*;
public class javaInput{
	public static void main(String args[]){
		Scanner sc = new Scanner(System.in){
			String input = sc.next();
			System.out.println(input);
		}
	}
}
```

**Note : define the definition of every piece of code written in above code block and also the single line explanation for the input in java image in the starting explaining what is next , nextInt , nextFloat**


So , The **Scanner class** in Java is ==a built-in tool used to **read user input** from the keyboard or a file==.
#### How to Use It (3 Steps)

1. **Import it:** Add `import java.util.Scanner;` at the very top of your file.
2. **Create it:** Create a Scanner object connected to the keyboard: `Scanner input = new Scanner(System.in);`.
3. **Read it:** Use a built-in command to capture the data.

# Sum of a & b (Input from User)

Earlier to this we have seen same problem statement of adding up a two numbers but this we'll make a small change in the process and that is by taking input from the user.

```
import java.util.*;

public class Sum{
	public static void main(String args[]){
		Scanner sc = new Scanner(System.in);
		int a = sc.nextInt();
		int b = sc.nextInt();
		int sum = a+b;
		System.out.prinltn("Sum of two number is " + sum); 
	}
}
```

So , here by simply using the Scanner class which help us to take input , we got the input value for two variables and performed the addition of two numbers.

# Product of a& b 

Similar to how we found the sum of two number , here we'll me finding the product of two numbers .

```
import java.util.*;

public class Product{
	public static void main(String args[])
	{
		Scanner sc = new Scanner(System.in);
		int a = sc.nextInt();
		int b = sc.nextInt();
		int prod = a*b;
		System.out.println("Product of two number is " + prod);	
	}
}
```

So , simply in place of addition we performed multiplication of two numbers using the asterisk sign.

# Area of Circle

The area of a circle is calculated using the formula **Area = pi r^2**.

📐 Understanding the Mathematical Elements

- **Radius (\(r\)):** The distance from the exact center of the circle to its outer edge.
- **Diameter (\(d\)):** The straight-line distance across the entire circle passing through the center (\(d = 2r\)).
- **Pi :** A mathematical constant roughly equal to **3.14159**. It represents the ratio of any circle's circumference to its diameter **pi = c/d**

---
So to find the area of circle we have the simple formula of pi x r ^ 2 

```
import java.util.*;

public class Area{
	public static void main(String args[]){
		Scanner sc = new Scanner(System.in);
		float rad = sc.nextFloat();
		float area = 3.14f * rad * rad;
		System.out.println("area of the circle is " + area); 
	}
}
```

**Note : here 3.14f is explicitly defined because java by default considers every decimal number as double , whereas both float and double represents decimal point number but java default considers it be double dues we need to explicitly define the f after the decimal point number for it be considered as floating point number. **

# Type Conversion 

Type conversion in java is basically changing or converting the value of one type to other type 
for e.g integer to float or long etc. 

Conversion happens when;
a. type compatible 
b. destination type > source type (this means the destinations type must be bigger in size then the source type ) 

![[Pasted image 20260822153746.png]]

#### 1. What is Possible (Allowed Conversions)

🟢 Widening Conversion (Implicit / Automatic)

This happens automatically when passing a **smaller data type to a larger data type** size. Because the destination type is larger, there is no risk of losing data.

- **The Direction:** `byte` ➔ `short` ➔ `char` ➔ `int` ➔ `long` ➔ `float` ➔ `double`

Example 

**JAVA**
```
int myInt = 9; 
double myDouble = myInt; // Automatic conversion: 9 becomes 9.0
```

# Type Casting 

Now , this is the type of conversion which we explicitly that even when we know this could be lossy conversion still we try to make the conversion possible form larger to smaller datatype with the loss of some data.
#### Narrowing Conversion (Explicit / Type Casting)

This must be done manually when converting a **larger data type to a smaller data type**. You must explicitly put the target type in parentheses `()` before the value.

- **The Direction:** `double` ➔ `float` ➔ `long` ➔ `int` ➔ `char` ➔ `short` ➔ `byte`
- **Example:**

**JAVA**
```
double myDouble = 9.78; int myInt = (int) myDouble; // Manual casting: 9.78 becomes 9 (decimal is chopped off)
```

```
import java.util.*;

public class Conversion{
	public static void main(String args[])
	{
		Scanner sc = new Scanner(System.in);
		float a = 25.15f;
		int b = (int)a;
		System.out.println(b);	
	}
}
```

In above example we trying to make lossy type of conversion which removes the after point digits from variable a and explicitly converts it into the b variable which is integer type of variable.
#### What is NOT Possible (Forbidden Conversions)

Java is a strictly type-safe language. Certain conversions will cause a **compile-time error** because the types are fundamentally incompatible.

❌ Boolean to Anything Else (and vice versa)

In Java, `boolean` is strictly `true` or `false`. Unlike C or C++, it has no numerical relationship with `0` or `1`.

- **Not Possible:** `int x = (int) true;`
- **Not Possible:** `boolean flag = (boolean) 1;`

❌ Direct Text to Numeric Casting

You cannot force a `String` into a primitive numeric type using standard casting parentheses.

- **Not Possible:** `int num = (int) "123";`
- _(Note: You must use helper methods like `Integer.parseInt("123")` instead)._

❌ Incompatible Object Classes

You cannot cast objects belonging to completely unrelated class hierarchies (e.g., casting a `Dog` object directly into a `Car` object).

---
Summary Matrix

|From Type|To Type|Type of Conversion|Possible?|Risk of Data Loss?|
|---|---|---|---|---|
|`int`|`double`|Widening|**YES**|❌ No|
|`double`|`int`|Narrowing|**YES** (with casting)|⚠️ Yes (loses decimals)|
|`int`|`byte`|Narrowing|**YES** (with casting)|⚠️ Yes (if number > 127)|
|`boolean`|`int`|Incompatible|**NO**|❌ Blocked by Compiler|
|`String`|`int`|Incompatible|**NO** (via casting)|❌ Blocked by Compiler|

![[Pasted image 20260822155314.png]]

This is possible because computers do not actually understand letters like `'a'`; they only understand numbers. Behind the scenes, Java uses a standard numbering system called **ASCII / Unicode** where every single character is assigned a unique numerical code.

Here is why your specific code works perfectly:

🪙 1. The Behind-the-Scenes Value

The lowercase character `'a'` has an official numerical value of **`97`** in the Unicode table.

🟢 2. Automatic Widening Conversion

As we just discussed in our previous turn, Java allows **Widening Conversion** automatically.

- A `char` takes up **2 bytes** of memory.
- An `int` takes up **4 bytes** of memory.

Since an `int` is larger than a `char`, Java safely copies the numerical value (`97`) from `ch` into `number` without any risk of losing data. No manual casting `(int)` is required.

# Type Promotion in Expression 

![[Pasted image 20260822155602.png]]

![[Pasted image 20260822155645.png]]

**Type promotion** is ==a rule Java uses when you perform math or operations with different data types in the **same expression**==.

1: The `int` Safety Net

Whenever you use `byte`, `short`, or `char` in an expression, Java automatically upgrades them to an `int` before doing any math.

```
byte a = 40;
byte b = 50;
// byte c = a * b; // ❌ ERROR! a * b is automatically promoted to an int.
int c = a * b;     //  Correct! 40 * 50 = 2000 (which fits perfectly in an int)
```

- **Why?** The maximum value a `byte` can hold is 127. Since \(40 \times 50 = 2000\), the result would overflow a byte. Java protects you by automatically turning them into `int` values during the calculation.

---

2: The Largest Type Wins

If an expression contains different types, Java looks for the largest, most precise type in that line and upgrades _everything else_ to match it.

The hierarchy looks like this: **`int` ➔ `long` ➔ `float` ➔ `double`**

```
int i = 10;
float f = 5.5f;
double d = 2.5;

// int result = i + f + d; // ❌ ERROR! The largest type here is 'double'.
double result = i + f + d; //  Correct! Everything gets promoted to a double.

```

Here is exactly what Java does step-by-step behind the scenes:

1. It looks at `i (int)` + `f (float)`. It promotes `i` to a `float` to do the math.
2. Then it looks at the result + `d (double)`. It promotes everything to a `double`.
3. The final answer is calculated as a `double`

![[Pasted image 20260822160544.png]]

here it might look appropriate example that we are trying to assign byte type value to byte type only , which you might thing that ideally the rang of the byte type -127 to 128 and as per that 

b = 5 
a = b* 2 ; which will be 5 *  2 will be 10 

so it lays within the rang but still it give us the exception that is because as we learned just now it type promotes the byte type in the expression to integer and then calculates due to which we get the lossy type conversion error .

# How Does Java Code run?

![[Pasted image 20260822160947.png|459]]

![[Pasted image 20260822161226.png]]

![[Pasted image 20260822161428.png]]