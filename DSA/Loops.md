# Loops Basics 
### My definition of loop
Loops in java help us to define repetitive task and task that we want to run multiple times in our code , which is achieved with the help of loops in java.
### Formal Definition of loop
**Loops** are ==code blocks that repeat a set of instructions over and over again as long as a specific condition remains **true**==.

Instead of copying and pasting the same line of code 100 times, you use a loop to tell the computer to repeat the work efficiently.

```
For example: I want to print "Hello World" three in a row

public class loops{
	public static void main(String args[]){
		System.out.println("Hello World");
		System.out.println("Hello World");
		System.out.println("Hello World");
	}
}
```

But what if we are willing to print above same lines of code 1000 times will be practically feasible to do so. No , right for this purpose we use loops that helps us to run same sets of condition or statement or work that we want to do multiple times.

---
The Three Elements Every Loop Needs

To prevent a loop from running forever (an infinite loop), every loop must have:

1. **Initialization:** A starting point (e.g., set a counter to 0).
2. **Condition:** A test rule to decide if it should keep looping.
3. **Update:** A step that changes the counter so it eventually stops.

---
### Types of Loops

In java we are going to mainly learn three types of loops

1. While loop
2. Do While loop 
3. For loop 

# While Loop 

![[Pasted image 20260824192423.png|290]]

So this is the structure of while loop which is one of a type of loop that executes 
the statement util the condition within the parentheses of while loop is  true.

### Definition

A **while loop** is a control flow statement that repeats a block of code as long as a specific condition evaluates to **`true`**.

Think of it like a security guard standing at a gate: the guard checks a rule _before_ letting anyone through. If the rule is broken, the gate stays shut, and the loop stops immediately.

---
### The 3 Essential Components

To avoid creating an **infinite loop** (a loop that never stops and crashes your program), your while loop must have these three parts:

1. **Initialization:** Creating a variable with a starting value _before_ the loop starts.
2. **Condition:** The test rule that Java checks before every single lap of the loop.
3. **Update Step:** Changing the variable inside the loop so that the condition eventually becomes `false`.

##### Example 
Let try to print the same "Hello World" text 100 times

```
public class Loops{
	public static void main(String args[]){
		int counter = 0 ;
		while(counter<100){
			System.out.println("Hello World");
			counter++;
		}
		System.out.println("Printed Hello World 100x times");
	}
}
```

An infinite loop happens when the condition of your `while` loop **never becomes false**.

Here are the **4 most common mistakes** that cause infinite loops, along with clear examples for each.

---

1. Forgetting the Update Step

This is the most common mistake. If you never change the variable being checked, the condition will stay true forever.

```
int count = 1;

while (count <= 5) {
    System.out.println("Printing...");
    // ❌ Missing: count++;
    // 'count' stays 1 forever, so '1 <= 5' is always true!
}
```

2. Updating in the Wrong Direction

If your counter moves _away_ from the exit condition instead of toward it, the loop will never find its way out.

```
int count = 1;

while (count <= 5) {
    System.out.println("Counting...");
    count--; // ❌ Decrementing instead of incrementing!
    // 'count' becomes 0, -1, -2, -3... numbers that are always less than 5.
}
```

3. Using a Hardcoded `true` Condition

If you pass the literal value `true` directly into the loop without an internal exit strategy, it will run non-stop.

```
while (true) { // ❌ Hardcoded true
    System.out.println("This runs forever...");
    // ❌ Missing an 'if' statement with a 'break;' keyword to escape.
}
```

4. Accidentally Resetting the Variable Inside

If you re-assign or reset your counter variable back to its original value _inside_ the loop body, it will never reach the finish line.

```
int count = 1;

while (count <= 5) {
    System.out.println("Processing...");
    count++; // Bumps up to 2...
    
    count = 1; // ❌ Overwritten! Resets back to 1 at the end of every single lap.
}
```

# Print number from 1 to 10 

```
public class LoopNumber{
	public static void main(String args[]){
		int counter = 1 ;
		while(counter<=10){
			System.out.println(counter);
			counter++;
		}
		System.out.println("printed numbers from 1 to 10 ");
	}
}
```

# Print number from 1 to n 

```
import java.util.*;
public class LoopN{
	public static void main(String args[]){
		Scanner sc = new Scanner(System.in);
		System.out.println("Enter the value for n");
		int n = sc.nextInt();
		int counter = 1;
		while(counter<=n){
			System.out.print(counter + " ");
			counter++;
		}
		System.out.println("Printed number for n times");
	}
}
```

# Sum of first N natural numbers 

```
import java.util.*;

public class NSum{
	public static void main(String args[]){
		Scanner sc = new Scanner(System.in)
		System.out.println("Enter the value for n ");
		int n = sc.nextInt();
		int i = 0 , sum= 0 ;
		while(i<=n){
			sum += i;
			i++;
		} 
		System.out.println("Sum is = " + sum);
	}
}
```

# For loop 

![[Pasted image 20260824195009.png]]

All the code or problems that can be solved with while can also be solved with the help of for loop.

### Definition

A **for loop** is a control structure used to repeat a block of code a **specific number of times**.

It is the most popular loop because it packs all three control elements—starting point, stopping rule, and counter update—neatly onto a single, compact line.

---

```
for (initialization; condition; update) {
    // Code to repeat
}
```

1. **Initialization:** Sets up a counter variable with a starting value (runs exactly **once** at the very beginning).
2. **Condition:** Evaluated before every single lap. If `true`, the loop runs. If `false`, the loop exits.
3. **Update:** Changes the counter variable directly _after_ the code block finishes executing each lap.
---
### A Simple Code Example

```
public class Main {
    public static void main(String[] args) {
        
        //   1. Start      2. Test Rule   3. Lap Update
        for (int i = 1;      i <= 3;        i++) {
            
            System.out.println("Lap number: " + i);
            
        } // After this bracket, Java runs the Update (i++) and checks Condition again
        
        System.out.println("Loop finished!");
    }
}
```

### Step-by-Step Execution Trace

|Step Sequence|Current value of `i`|Is `i <= 3`?|What prints to the screen?|Action at end of lap (`i++`)|
|---|---|---|---|---|
|**Setup**|`1`|**`true`**|`Lap number: 1`|`i` becomes `2`|
|**Lap 2**|`2`|**`true`**|`Lap number: 2`|`i` becomes `3`|
|**Lap 3**|`3`|**`true`**|`Lap number: 3`|`i` becomes `4`|
|**Exit**|`4`|**`false`**|_None (Loop finishes)_|Loop ends|
##### Output 

```
Lap number: 1
Lap number: 2
Lap number: 3
Loop finished!
```

# Print Square Pattern

![[Pasted image 20260824202005.png|260]]

My Approach - time complexity O(n)
```
import java.util.*;
public class Pattern{
	public static void main(String args[]){
		Scanner sc = new Scanner(System.in);
		System.out.println("Enter the value for n");
		int n = sc.nextInt();
		for(int i = 0 ; i<n ; i++){
			for(int j= 0 ; j<n ; j++){
				System.out.print("*");
			}	
			System.out.println(" ");
		}
	}
}
```

Approach discussed in the series - time complexity O(n^2)
```
import java.util.*;
public class Pattern{
	public static void main(String args[]){
		Scanner sc = new Scanner(System.in);
		System.out.println("Enter the value for n");
		int n = sc.nextInt();
		for(int i = 0 ; i<n ; i++){
			System.out.println("****");
		}
	}
}
```

# Print reverse of a number

![[Pasted image 20260824202612.png|428]]

whenever you need the last digit of any number we perform 

1. Last digit = num%10;
2. remove digit last digit = num/10;

```
public class Reverse{
	public static void main(String args[]){
		int n = 10899;
		while(n>0){
			int lastdigit = n%10;
			System.out.print(lastdigit);
			n = n/10;
		}
		System.out.println();
	}
}
```

# Reverse the given number 

```
public static void main(String args[]){
		int n = 10899;
		int rev = 0;
		while(n>0){
			int lastdigit = n%10;
		    rev = (rev * 10)+lastdigit
			n = n/10;
		}
		System.out.println("Reversed number " + rev);
	}
```

##### output 

```
Reversed number 99801
```

# do while loop 

![[Pasted image 20260824203859.png|327]]

How it Works (Step-by-Step)

1. **Do:** Java enters the `{}` block immediately and runs the code inside it without checking any rules first.
2. **While:** After running the code, Java evaluates the `condition` inside the parentheses.
3. **Repeat or Exit:**
    - If the condition is **`true`**, Java jumps back up to the `do` bracket to run the block again.
    - If the condition is **`false`**, the loop ends, and the program moves forward.
4. **⚠️ Syntax Requirement:** Notice the **semicolon `;`** directly after `while(condition);` in the image. This is strictly required in Java, unlike standard `while` or `for` loops.

---
### A Clear Code Example (Menu Selection)

The most popular real-world use case for a `do-while` loop is displaying a user menu. You want the menu to show up at least once, and then repeat only if the user types an valid option.

```
import java.util.Scanner;

public class Main {
    public static void main(String[] args) {
        Scanner input = new Scanner(System.in);
        int choice;

        do {
            // 1. This block runs automatically on the first try!
            System.out.println("=== ATM MENU ===");
            System.out.println("1. Check Balance");
            System.out.println("2. Withdraw Cash");
            System.out.println("3. Exit");
            System.out.print("Enter your choice (1-3): ");
            
            choice = input.nextInt();

        // 2. The rule is checked only AFTER the menu prints
        } while (choice < 1 || choice > 3); 

        System.out.println("Valid option selected: " + choice);
        input.close();
    }
}
```

Side-by-Side Comparison

|Feature|`while` Loop|`do-while` Loop|
|---|---|---|
|**Control Type**|**Entry-controlled**|**Exit-controlled**|
|**Condition Check**|At the top (before execution)|At the bottom (after execution)|
|**Minimum Runs**|**0 runs** (can be skipped entirely)|**1 run** (guaranteed to execute once)|
|**Semicolon `;`**|Not used after the condition|**Strictly required** after the condition|

---
Benefits of a `while` Loop

The `while` loop is ideal for tasks requiring absolute safety and data validation.

- **Prevents accidental execution:** It stops invalid data immediately.
- **Handles zero-run scenarios:** It safely skips empty files.
- **Saves system resources:** It skips unnecessary processing loops.
- **Simplifies boundary checking:** It verifies conditions before entering.

 Benefits of a `do-while` Loop

The `do-while` loop excels at interactive processes and initial setups.

- **Guarantees initial execution:** It always runs once.
- **Simplifies user menus:** It prints options before checking input.
- **Reduces duplicate code:** It eliminates extra setup steps.
- **Perfect for retry logic:** It attempts actions before validating.

# Break Statement 

There special keywords associated with the break statement and continue statement

The **`break` keyword** is a control statement used to **instantly terminate** a loop or a `switch` block.

When Java encounters a `break`, it immediately stops executing the remaining code inside that block and jumps down to the very next line of code outside of it.

---
Real-World Analogy

Think of the `break` keyword as an **Emergency Exit** door. No matter how many laps a loop has left to run, hitting a `break` pulls you out of the building instantly.

# Question - break keyword 

```
import java.util.*;
public class JavaBasics{
	public static void main(String args[]){
		Scanner sc = new Scanner(System.in);
		
		do{
			int n = sc.nextInt();
			if(n%10 == 0){
				break;
			}
			System.out.println(n);
		}while(true)
	}
}
```

# Continue Statement 

![[Pasted image 20260824205040.png|412]]

The **`continue` keyword** is a control statement used to **instantly skip the rest of the current lap** of a loop.

Unlike `break` (which kills the entire loop), `continue` simply jumps straight to the next iteration. It forces the loop to move immediately to its update step and condition check for the next round.

---

Real-World Analogy

Think of the `continue` keyword as **skipping a track on a playlist**. You aren't turning off the music player (that would be `break`); you are just skipping the current song to start playing the next one immediately.

# Question - continue keyword

```
import java.util.*;
public class JavaBasics{
	public static void main(String args[]){
		Scanner sc = new Scanner(System.in);
		
		do{
			System.out.println("Enter your number ");
			int n = sc.nextInt();
			if(n%10 == 0){
				continue;
			}
			System.out.println(n);
		}while(true)
	}
}
```

**Note : This type of code is not found in real life scenarios this are only for the seek of examples**
