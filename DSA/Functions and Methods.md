
# Introduction to Functions

what are functions ?

A **function** is a reusable block of code designed to perform a **specific task**. Instead of writing the same logic multiple times, we can write it once inside a function and call it whenever needed.

##### Example:

Here is the simple, direct explanation of a **TV remote** example to understand how functions work.

A TV remote has different buttons, and **each individual button has one specific job** to do.

---
### How the Buttons Work as Functions

 1. The Power Button (A Simple Function)

- **What it does:** You press it, and the TV turns on or off.
- **In Code:** It doesn't need any outside information from you, and it doesn't give you a calculation back. It just performs an action.

2. The Channel Number Buttons (Function with Input)

- **What it does:** You press a number (like `5` or `7`), and the TV switches directly to that specific channel.
- **In Code:** This function **requires input data** (the channel number) from you to do its job properly.

3.  The Battery Check Button (Function with Output)

- **What it does:** You press it, the remote checks its internal power, and it **sends back a result** to show you (like `85%`).
- **In Code:** This function returns a data value back to the program.

# Syntax - Function Code Demo

Syntax of writing function in our code .

![[Screenshot 2026-08-29 175620.png|265]]

The image shows the **standard blueprint (syntax) for creating a function** in programming.

It breaks down a function into four distinct parts that tell the computer how to execute a specific task:

---

Breakdown of the Syntax

- **`returnType`**: This defines the **type of data** the function will hand back to you when it finishes its job (such as an `int` for numbers, a `String` for text, or `void` if it doesn't give anything back).
- **`name`**: The unique, descriptive name you give to the function so you can call and run it later in your code.
- **`()` (Parentheses)**: The intake slot where you place inputs (parameters) that the function needs to do its job. In this specific image, it is empty, meaning this function requires no inputs.
- **`//body`**: The actual code lines and calculations that are written inside the curly braces `{ }`. This is where the real work happens.
- **`return statement;`**: The exit command that flings the final computed result back out of the function to whoever called it.

---

**Note : In short functions allows you to create reusable part of your code that can be called multiple time in your code making it easier for you to avoid duplicating the task again & again in your code **

Functions those are defined in the class are called as methods in java. But the meaning of functions and methods is one and the same.

# Syntax with Parameters 

![[Screenshot 2026-08-29 180337.png]]

Parameters are the functions input one which we want to perform something or some task.

So functions with parameters is the input of that function. Just like shown above in image **type param1 and type param2**  are the input for thee function .

### Sum of two numbers 
```
import java.util.*;

public class Sum{
	
	public static int calculateSum(int num1 , int num2){
			int sum = num1+num2;
			return sum;
	}	

	public static void main(String args[]){
		Scanner sc = new Scanner(System.in);
		int a = sc.nextInt();
		int b = sc.nextInt();
		int sum = calculateSum(a , b);
		System.out.println("Sum of two number is = " + sum);
	}
}
```

# Parameters v/s Arguments 

The Difference

- **Parameters(formal params):** The variable names written in the function's **definition (blueprint)**. They act like empty slots waiting for data.
- **Arguments(actual params):** The real values or data you pass into the function when you **call (run)** it.

---

# What happens in memory 

What happens in the memory when we define functions and call them in the code.
Functions to also occupy some part of memory.

![[Pasted image 20260829181638.png|506]]

The image illustrates the **Call Stack**, which is a special memory structure that tracks which function is currently running and where to return when that function finishes.

Think of it like a **stack of plates**: you add new frames to the top, and you must remove the top plate before accessing the ones underneath (Last-In, First-Out).

---
Stack is special way of visualizing our memory and understand its working . We'll be learning this data structure in special type of concept called as recursion  and there we'll be solving majority of the problem by visualizing the call stack.

### How the Example Works in Memory

Each time a function is called, Java creates a **Call Frame (or Stack Frame)** allocated inside this vertical block of memory.

1. The Starting Frame (`main`)

When your program starts, Java executes the `main` method first.

- **In Memory:** A block for `main()` is pushed onto the **very bottom slot** of the stack box. This block holds the `String args[]` variable.

2. The Next Frame (`sum`)

Inside the `main` method, the code calls `sum()`.

- **In Memory:** Java pauses `main()` and pushes a brand new block for `sum()` **directly on top** of `main()`. This new top block handles the parameters `a`, `b`, and the local variable `int sum`.
- **Execution:** Java only looks at the very top block of the stack. Therefore, it executes the code `a + b`.

3. Clearing Memory (Popping off)

Once the `sum` function finishes its last line (`}`):

- **In Memory:** Its block is instantly destroyed and erased (**popped off**) from the top of the stack.
- **Return:** Java drops back down to the `main()` block underneath and resumes execution from exactly where it left off.

---

# Call by Value (in Java)

1. Call by Value (Copying the Data)

The function receives a **brand new copy** of the variable's value. Any changes made inside the function stay inside the function. The original variable outside remains completely untouched.

- **Real-world Analogy:** Giving someone a photocopy of a document. If they scribble on their photocopy, your original document remains perfectly clean.
- **In Code:** Java uses this for all primitive types (`int`, `double`, `boolean`, etc.).

2. Call by Reference (Sharing the Original)

The function receives the **actual memory address (link)** of the original variable. Any changes made inside the function directly modify the original variable outside.

- **Real-world Analogy:** Sharing a Google Doc link. If someone edits the text through their link, the document changes for everyone.
- **In Code:** Languages like C++ support true call by reference.

---

#### ⚠️ The Tricky Java Truth

**Java is strictly 100% Call by Value.**

When you pass an Object (like an Array or a Class) into a Java function, it looks like Call by Reference because changes stick. However, Java is actually passing a **copy of the memory address**. Because both the original variable and the function copy point to the exact same object in memory, edits to the object's properties affect both.

**Look into the practical example of this code.**

# Find Product of a & b

```
import java.util.*;

public class Product{
	
	public static int ProductOfNum(int a , int b){
		int prod = a*b;
		return  prod;
	}

	public static void main(String args[]){
		Scanner sc = new Scanner(System.in);
		int a = sc.nextInt();
		int b = sc.nextInt();
		System.out.println(ProductOfNum(a,b));
	}
}
```

# Find Factorial

n! this means factorial of num

n = 4  , which means  n * (n-1) * (n-2) * (n-3)
n  4 , 4 * 3 * 2 * 1 

```
public class factorial{

  public static int factOfNum(int num){
    int f = 1;
    for(int i = 1 ; i<=num ; i++){
      f *= i;
    }
    return f;
  }

  public static void main(String args[]){
    int n = 5;
    int fact = factOfNum(n);
    System.out.println("Factorial of number is = " + fact);
  }

}
```


# Binomial Coefficient 

We are not going in detail of what this formula does for us we just need to look into how to calculate the answer for this formula 

![[Pasted image 20260830175415.png]]

So , we have already defined the function for calculating the factorial of the number , so we'll simply call factorial function for the number for which we need the factorial.

Factorial function acts here as our helper function to calculate the binomial coefficient.

```
public class BinomalCofficient {

    public static int factorial(int num) {
        int f = 1;
        for (int i = 1; i <= num; i++) {
           f *= i;
        }
        return f;

    }

    public static int binCoeff(int n, int r) {
        int factN = factorial(n);
        int factR = factorial(r);
        int factNmr = factorial(n - r);
        return factN / (factR * factNmr);

    }

    public static void main(String[] args) {
        System.out.println(binCoeff(5, 2));
    }

}
```

# Inbuilt V/S User Defined Methods

Methods in java are of two types 

1. User Defined methods 
2. Inbuilt methods 

In Java, a **method** (also called a function) is a block of code that performs a specific task. Java divides these into two main categories: **Inbuilt (Built-in) Methods** and **User-Defined Methods**.

##### 1. Inbuilt Methods (Pre-made Tools)

These are ready-to-use methods that are already written by the creators of Java. They are stored inside standard Java libraries, so you do not need to write the logic yourself—you just call them.

- **Purpose:** To save you time on common, standard programming tasks.
- **Examples:**
    - `Math.max(10, 20)`: Calculates the higher number automatically.
    - `System.out.println("Hello")`: Handles printing text to your screen.
    - `str.length()`: Counts the exact number of characters in a piece of text.

 **Simple Inbuilt Example**
```
public class Main {
    public static void main(String[] args) {
        String text = "Java";
        
        // Calling an inbuilt method to make text uppercase
        String result = text.toUpperCase(); 
        
        System.out.println(result); // Outputs: JAVA
    }
}
```

##### 2. User-Defined Methods (Custom Tools)

These are custom methods that **you write from scratch**. You define the name, what data it requires, and exactly what logic it executes.

- **Purpose:** Used when you have a specific, unique business logic or task that Java doesn't provide a pre-made tool for.
- **Key Steps:** You must **define** the method first, and then **call** it to make it run.

**Simple User-Defined Example**
```
public class Main {
    
    // 1. DEFINING the custom method
    public static void checkVotingEligibility(int age) {
        if (age >= 18) {
            System.out.println("You can vote!");
        } else {
            System.out.println("Too young to vote.");
        }
    }

    public static void main(String[] args) {
        // 2. CALLING the custom method with an argument
        checkVotingEligibility(20); // Outputs: You can vote!
    }
}
```

# Function Overloading

![[Pasted image 20260830181627.png]]

**Function Overloading** (or method overloading) in Java is a feature that allows a class to have **more than one method with the same name**, as long as their parameter lists are different.
It lets you use a single, consistent name for behaviors that do the same conceptual job but operate on different data types or quantities.

## The Golden Rule of Overloading

For Java to allow overloading, the methods **must change their parameter signatures**. Java identifies which method to run based entirely on what you pass into the parentheses.

You can change the parameters in three ways:

1. **Number of parameters:** (e.g., passing 2 numbers vs. 3 numbers).
2. **Type of parameters:** (e.g., passing `int` numbers vs. `double` numbers).
3. **Sequence of parameter types:** (e.g., passing `(int, String)` vs. `(String, int)`).

_⚠️ **Note:** Changing just the return type (like changing `void` to `int`) without changing the parameters is **not** allowed and will cause a compiler error._

---

**Example**
```
public class Calculator {

    // Method 1: Adds TWO integers
    public static int add(int a, int b) {
        return a + b;
    }

    // Method 2: Overloaded by changing the DATA TYPE (handles decimals)
    public static double add(double a, double b) {
        return a + b;
    }

    // Method 3: Overloaded by changing the NUMBER of parameters
    public static int add(int a, int b, int c) {
        return a + b + c;
    }

    public static void main(String[] args) {
        // Java automatically picks Method 1
        System.out.println(add(5, 10));       // Outputs: 15

        // Java automatically picks Method 2
        System.out.println(add(5.5, 4.5));   // Outputs: 10.0

        // Java automatically picks Method 3
        System.out.println(add(2, 4, 6));     // Outputs: 12
    }
}
```

*** 
### Real-World Example of Inbuilt Overloading

You have already been using overloaded methods without realizing it! Java's **`System.out.println()`** is heavily overloaded. You can pass a string, an integer, a character, or a boolean to it, and it prints it seamlessly because the Java creators overloaded the method for every data type:

- `println(String x)`
- `println(int x)`
- `println(boolean x)`

---

# Overloading Using Parameters 

![[Pasted image 20260830182504.png]]

An same example of creating calculator is used and the sum function is used 

```
public class Calculator {

    // Method 1: Adds TWO integers
    public static int add(int a, int b) {
        return a + b;
    }

    // Method 3: Overloaded by changing the NUMBER of parameters to add         the 3 numbers 
    public static int add(int a, int b, int c) {
        return a + b + c;
    }

    public static void main(String[] args) {
        // Java automatically picks Method 1
        System.out.println(add(5, 10));       // Outputs: 15

        // Java automatically picks Method 3
        System.out.println(add(2, 4, 6));     // Outputs: 12
    }
}
```

# Overloading using Data types 

![[Pasted image 20260830182803.png]]

```
public class Calculator {

    // Method 1: Adds TWO integers
    public static int add(int a, int b) {
        return a + b;
    }

    // Method 2: Overloaded by changing the DATA TYPE (handles decimals value)
    public static float add(float a, float b) {
        return a + b;
    }


    public static void main(String[] args) {
        // Java automatically picks Method 1
        System.out.println(add(5, 10));       // Outputs: 15

        // Java automatically picks Method 2
        System.out.println(add(5.5f, 4.5f));   // Outputs: 10.0
    }
}
```

# Check if a number is Prime or not 

![[Pasted image 20260830184009.png]]

checking the condition of n%2 == 0;

from this point onwards just writing the function and main function rest of the logic is same no need to write entire code define that function and main function that's it

```
public static boolean isPrima(int n){
	boolean is Prime = true;
	for(int i = 0; i<=n-1 ; i++){
		if(n%i == 0){
			isPrime = false;
			break;
		}
	}
	
	return isPrime;
}


public static void main(String ags[]){
	System.out.println(isPrime(5));
}
```

Special Cases or Corner Cases in Prime Number

```
public static boolean isPrima(int n){

	//Corner case
	if(n==2){
		return true;
	}

	boolean is Prime = true;
	for(int i = 0; i<=n-1 ; i++){
		if(n%i == 0){
			isPrime = false;
			break;
		}
	}
	
	return isPrime;
}
```

#  Check Prime(Optimized) // doubt

Optimized or simple way of defining the prime number.

factors repeat themselves.
![[Pasted image 20260830184921.png]]

```
public static boolean isPrima(int n){
	if(n == 2){
		return true;
	}

    for(int i = 2 ; i<=Math.sqrt(n) ; i++){
	    if(n % i ==0){
		    return false;
	    }
    }
	return true;
}
```

# Prime in Range

Printing the prime number is given range of numbers 

```
helper function isPrime defined above will be used in this code 

public static void PrimeRange(int n){
	for(int i=2 , i<=n ; i++){
		if(isPrime(i)){
			System.out.println(i + " ");
		}
	}
	System.out.println();
}
```

#  Binary to Decimal

![[Pasted image 20260830185708.png]]

The **binary number system** is ==a base-2 numbering system that uses only two digits: **0** and **1**==.

It is the foundational language of all modern computers.

---

##### Why Do Computers Use Binary?

Computers run on electricity. Inside a computer processor are billions of tiny electronic switches called transistors.

- **0** represents **OFF** (no electrical current flow)
- **1** represents **ON** (electrical current flow)

By combining millions of these simple on/off switches, a computer can process complex text, images, videos, and games.

---


```
public static void binToDec(int binNum){
	int pow = 0;
	int decNum = 0;
	int original = binNum;
	while(binNum >0 ){
	 int ld =  binNum%10;
	 decNum = decNum + (ld * (int)Math.pow(2,pow));
	 pow++;
	 binNum = binNum/10; 
	}
	System.out.println("decimal of " + original + " = " + decNum);
}
```

Binary vs. Decimal (How It Works)

To understand binary, compare it to the **decimal system** (base-10) we use every day.

- **Decimal (Base-10):** Every column increases by a power of 10 (1s, 10s, 100s, 1000s).
- **Binary (Base-2):** Every column increases by a power of 2 (1s, 2s, 4s, 8s, 16s). You double the value of the place-holder each time you move left.

|Place Value Value|8|4|2|1|Total Value|
|---|---|---|---|---|---|
|**Example A**|0|1|0|1|**5** (4 + 1)|
|**Example B**|1|1|0|0|**12** (8 + 4)|
|**Example C**|1|1|1|1|**15** (8 + 4 + 2 + 1)|

---

📦 Key Computer Sizes

- **Bit:** A single binary digit (**0** or **1**). It is the smallest unit of data.
- **Byte:** A group of **8 bits** (e.g., `01001011`). A single byte can represent a number from 0 to 255 or a single character on your keyboard.

To convert a number from **binary (base-2)** to **decimal (base-10)**, you ==multiply each digit by its corresponding positional value (a power of 2) and add the results together==.

Always read your binary number from **right to left**, starting with a positional value of **1**, and doubling the value each time you move one step to the left.

***
##### Step-by-Step Conversion Examples

Example 1: Convert `1011` to Decimal

1. **Write out the binary digits:** Align them under their positional values starting from the right.
2. **Turn on the values:** Keep the numbers where a `1` is present, and ignore the columns with a `0`.

|Positional Value|8|4|2|1|
|---|---|---|---|---|
|**Binary Digits**|**1**|**0**|**1**|**1**|
|**Math Setup**|8 × 1|4 × 0|2 × 1|1 × 1|
|**Calculated Values**|**8**|**0**|**2**|**1**|

3. **Add them up:**  
    \(8+0+2+1=\mathbf{11}\)  
    _The binary number `1011` is equal to **11** in decimal._

---

# Decimal To Binary

To convert a number from **decimal (base-10)** to **binary (base-2)**, you ==break the number down by dividing it by 2 repeatedly and tracking the remainders==.

There are two popular methods to do this. The **Division Method** is best for raw calculations, while the **Subtraction Shortcut** is excellent for mental math.

##### Method 1: The Division-by-2 Method (Best for Paper)

Divide your decimal number by 2 repeatedly until you reach 0. Write down the remainder (which will always be either 0 or 1) for each step.

**Critical Rule:** Read the final remainders from **bottom to top** to get your binary answer.

🔎 Example: Convert `13` to Binary

1. **13 ÷ 2** = 6 with a remainder of **1** _(This is the last digit)_
2. **6 ÷ 2** = 3 with a remainder of **0**
3. **3 ÷ 2** = 1 with a remainder of **1**
4. **1 ÷ 2** = 0 with a remainder of **1** _(This is the first digit)_

Now, read the remainders from the **bottom up**: **`1101`**

- _The decimal number 13 is equal to **1101** in binary._

---

```
public static void decToBin(int decNum){
	int pow = 0;
	int binNum = 0;
	int original = decNum;
	
	while(decNum>0){
		int rem = n%2;
		binNum = bin + (rem * (int)Math.pow(10,pow))
		pow++;
		decNum = decNum/2;
	}
	System.out.println("Binary Number of " + decNum + " = " + binNum);
}
```

# Method Scope & Block Scope

In Java, **scope** ==defines the visibility and lifetime of your variables==. It determines exactly where in your code a variable can be accessed or modified.

The core rule of Java scope is simple: **A variable is only accessible within the block of curly braces `{ }` where it was declared.**

---
The 4 Types of Scope in Java

🧱 1. Block Scope (Local Variables)

Variables declared inside any pair of curly braces `{ }`—such as an `if` statement, a `for` loop, or a `while` loop—are local to that specific block. They are destroyed as soon as the block finishes execution.

java

```
if (true) {
    int blockScore = 100; // Block Scope starts here
    System.out.println(blockScore); // 🟢 Allowed
} 
// System.out.println(blockScore); // ❌ ERROR! blockScore is destroyed out here
```

Use code with caution.

📦 2. Method Scope (Parameter & Local Variables)

Variables declared inside a method (including the method parameters) are accessible anywhere **inside that specific method**, but nowhere else.

java

```
public static void calculate(int bonus) { // 'bonus' has Method Scope
    int total = 50 + bonus; 
    System.out.println(total); // 🟢 Allowed
}

public static void anotherMethod() {
    // System.out.println(total); // ❌ ERROR! Cannot see 'total' from here
}
```

Use code with caution.

🏢 3. Class Scope (Instance Variables)

Variables declared inside a class but _outside_ of any method are called **instance variables** (or fields). They can be accessed by **any method** inside that entire class.

java

```
public class Player {
    int health = 100; // Class Scope (Instance variable)

    public void takeDamage() {
        health -= 10; // 🟢 Allowed: Methods can see class variables
    }

    public void heal() {
        health += 10; // 🟢 Allowed
    }
}
```

Use code with caution.

⚡ 4. Static Scope (Class Variables)

When a variable is declared with the keyword `static`, it belongs to the class itself rather than any individual object instance. It can be accessed anywhere inside the class, including inside `static` methods like `main`.

---

