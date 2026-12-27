# What is Recursion ?

Its the core and powerful concept of the programming . Prerequisites of recursion are

1. Iteration 
2. Functions

Major use of Recursion is in topics like 

1. Trees
2. Graphs 
3. DP 

**1. Recursion is a method of solving a computational problem where the solution depends on solution to smaller instance of the same problem**

**2. Base Case in recursion is the last case where the executes ends and solutions are then moved to top by combining the solution of this smaller problems**

**Recursion in Data Structures (DS)** is a programming technique where a **function calls itself** directly or indirectly to solve a smaller instance of the same problem. It breaks a complex task down into layers of simpler subproblems, working backward until it reaches a defined stopping point. 
Behind the scenes, recursion relies heavily on the **System Call Stack** (a LIFO/Last-In-First-Out data structure). Every time a function calls itself, its current state, variables, and return address are pushed onto the stack. When the termination condition is met, the stack unwinds, popping the states back out to compute the final result.

---

🧱 Core Components of a Recursive Function

Every functional recursive algorithm must contain two essential parts: 

1. **Base Case (The Stopping Condition):** The simplest version of the problem that can be solved directly without further recursion. Without this, the function will run infinitely, causing a **Stack Overflow** error (running out of stack memory).
2. **Recursive Case:** The part of the function where the logic is broken down and the function calls itself with modified parameters that move closer to the base case.

## Conclusion 

Work that needs to be done 

1. Base Case 
2. Work to be done 
3. f(n-1)(inner call)


# Problem 1 

## Print number from n to 1 (Decreasing Order)

To print numbers from down to using recursion, the core strategy is to print the current number first, and then pass the next smaller number ((n - 1)) to the next recursive call. Here is the complete implementation, a step-by-step trace of how the computer's memory processes it, and a visual model of the program's execution. 

---
## Memory & Execution Steps (For `n = 4`)

When you run a recursive function, Java creates a new **Stack Frame** in the JVM (Java Virtual Machine) Stack for every active function call. Each frame keeps track of that specific call's local variable (`n`).

Here is the exact sequential timeline of how Java executes `printDecreasing(4)`:

**Phase 1: Pushing onto the Stack (Active Work)**

1. **`printDecreasing(4)`** is invoked by `main`.
    - It checks: Is 4 < 1? No.
    - **Prints: `4`**
    - Calls `printDecreasing(3)`. _The frame for n=4 stays frozen in memory, waiting for this new call to finish._
2. **`printDecreasing(3)`** opens a new stack frame.
    - It checks: Is 3 < 1? No.
    - **Prints: `3`**
    - Calls `printDecreasing(2)`.
3. **`printDecreasing(2)`** opens a new stack frame.
    - It checks: Is 2 < 1? No.
    - **Prints: `2`**
    - Calls `printDecreasing(1)`.
4. **`printDecreasing(1)`** opens a new stack frame.
    - It checks: Is 1 < 1? No.
    - **Prints: `1`**
    - Calls `printDecreasing(0)`.

**Phase 2: Hitting the Base Case**

5. **`printDecreasing(0)`** opens the final stack frame.
    - It checks: Is 0 < 1? **Yes**.
    - It hits the `return;` statement. This frame is destroyed instantly.

**Phase 3: Popping off the Stack (Unwinding)**

Because there is no code left to run after the recursive call (this is called **Tail Recursion**), the remaining frames collapse one after another:  
6. `printDecreasing(1)` finishes and is removed from memory.  
7. `printDecreasing(2)` finishes and is removed from memory.  
8. `printDecreasing(3)` finishes and is removed from memory.  
9. `printDecreasing(4)` finishes, and control returns to the `main` method.

---

📊 How the JVM Call Stack Looks at Peak

At the deepest point of recursion (Step 5), the memory stack looks exactly like a stack of plates:

text

```
[ Top of Stack ]  ->  | printDecreasing(0) |  <-- (Triggers Base Case, Returns)

                      | printDecreasing(1) |  (Printed: 1)
                      | printDecreasing(2) |  (Printed: 2)
                      | printDecreasing(3) |  (Printed: 3)
[Bottom of Stack] ->  | printDecreasing(4) |  (Printed: 4)
```

---

```
public class RecursionExample {

    public static void printDecreasing(int n) {
        // 1. Base Case: Stop when n drops below 1
        if (n < 1) {
            return;
        }
        
        // 2. Work: Print the current number
        System.out.print(n + " ");
        
        // 3. Recursive Case: Call the function with (n - 1)
        printDecreasing(n - 1);
    }

    public static void main(String[] args) {
        int n = 4;
        System.out.print("Printing from " + n + " to 1: ");
        printDecreasing(n); // Output: 4 3 2 1
    }
}

```

![[Pasted image 20260923194314.png]]

# Stack Overflow 

A **Stack Overflow Error** happens ==when the program **runs out of allocated stack memory** because it has piled up too many active function calls at the same time==.

Think of the JVM Call Stack like a physical spring-loaded plate dispenser in a cafeteria. If you keep stacking plates (function frames) on top without ever removing one, the stack will eventually spill over the top and crash.

---

🔍 Why It Happens: The Mechanics

Every time a Java method is called, a new block of memory called a **Stack Frame** is pushed onto the thread's call stack. This frame stores:

- The method's **local variables** and parameters.
- The **return address** (where the program should go back to once the method finishes).

The stack has a **strict, fixed size limit** set by the environment (e.g., `-Xss` in Java). If the number of nested method calls grows so large that it breaches this fixed size limit, the system crashes and throws a `java.lang.Lang.StackOverflowError`.

---

⚠️ Primary Causes of Stack Overflow

While stack overflows can technically happen in massive loops with excessive object allocations inside deep calls, they are almost exclusively caused by **broken or poorly designed recursion**.

1. Missing Base Case

If you completely forget to write a condition that stops the recursion, the function will call itself infinitely until the memory fills up.

java

```
// ❌ CAUSE: No stopping condition
public static void infinitePrint(int n) {
    System.out.println(n);
    infinitePrint(n - 1); // Keeps calling itself forever
}
```

Use code with caution.

2. Incorrect Base Case Condition (Never Triggered)

The base case exists, but due to a logical bug, the parameters pass right by it without ever triggering it.

java

```
// ❌ CAUSE: n starts at 5, goes down to 4, 3... but condition checks for n == 10!
public static void brokenBaseCase(int n) {
    if (n == 10) { 
        return; 
    }
    System.out.println(n);
    brokenBaseCase(n - 1); // Passes right past 10 into negative numbers
}
```

Use code with caution.

3. Failing to Move Toward the Base Case

The function has a valid base case, but the recursive argument does not change or moves in the wrong direction, ensuring the base case is never reached.

java

```
// ❌ CAUSE: n never changes, so printDecreasing(4) keeps calling printDecreasing(4)
public static void printDecreasing(int n) {
    if (n < 1) { return; }
    System.out.println(n);
    printDecreasing(n); // Bug: Should be (n - 1)
}
```

Use code with caution.

4. Excessive Input Size (Even with Correct Code)

Even if your recursive code is 100% correct, if your input `n` is massive, it might require more stack frames than your computer's memory configuration allows. For example, calling `printDecreasing(500000)` might hit the stack limit before reaching 0.

---

🛡️ How to Prevent It

- **Verify the Base Case First:** Always write and double-check your base case before writing the recursive step.
- **Convert to Iteration:** If your input data sizes are unpredictable or massive, rewrite the code using a simple loop (`for` or `while`). Iteration uses fixed `O(1)` memory space because it updates variables in place instead of creating new stack frames.
- **Increase Stack Size (Temporary Fix):** In production environments, you can manually increase the thread stack size using JVM arguments (like `-Xss2m` for 2 megabytes), though this just delays the crash if you have an infinite loop bug.

# Problem  2

 Print numbers from n to 1 (Increasing Order)

```
public class RecursionExample {

    public static void printIncreasing(int n) {
        // 1. Base Case: Stop when n drops below 1
        if (n < 1) {
            return;
        }
        printIncreasing(n - 1);
        System.out.print(n + " ");
    }

    public static void main(String[] args) {
        int n = 4;
        printIncreasing(n); 
    }
}
```

# 

![[Pasted image 20260923201002.png]]

# Find Factorial of N 

Print factorial of a number n 
n! = n * (n-1)! 

To find the **factorial of a number** (written as \(n!\)), you ==multiply that number by every whole number smaller than it down to== \(1\). For example, \(4! = 4 \times 3 \times 2 \times 1 = 24\).

In programming, this is a classic problem solved using **recursion** because the factorial of a number depends on the factorial of the number right before it:  
\(\text{Factorial}(n)=n\times \text{Factorial}(n-1)\)

Here is the step-by-step breakdown using **Java**.

---

☕ The Java Code

java

```
public class FactorialExample {

    public static int factorial(int n) {
        // 1. Base Case: The factorial of 1 or 0 is 1
        if (n <= 1) {
            return 1;
        }
        
        // 2. Recursive Case: n * factorial(n - 1)
        return n * factorial(n - 1);
    }

    public static void main(String[] args) {
        int number = 4;
        int result = factorial(number);
        System.out.println("Factorial of " + number + " is: " + result); // Output: 24
    }
}
```
---

🧱 Memory & Execution Steps (For `n = 4`)

Unlike the previous decreasing print program, this code uses **Head/Non-Tail Recursion**. Java cannot finish calculating the multiplication step until it receives a return value from the next inner function call.

This creates a distinct two-phase process: **Building up** the stack, and **unwinding** the stack to compute the math.

**Phase 1: Building Up the Stack (Postponing the Math)**

1. **`factorial(4)`** is called from `main`.
    - Checks base case: Is \(4 \le 1\)? No.
    - It prepares to evaluate: `4 * factorial(3)`.
    - _It must freeze here because it doesn't know what `factorial(3)` equals yet._ It opens a new stack frame.
2. **`factorial(3)`** opens a new stack frame.
    - Checks base case: Is \(3 \le 1\)? No.
    - It prepares to evaluate: `3 * factorial(2)`. _Freezes and waits._
3. **`factorial(2)`** opens a new stack frame.
    - Checks base case: Is \(2 \le 1\)? No.
    - It prepares to evaluate: `2 * factorial(1)`. _Freezes and waits._
4. **`factorial(1)`** opens a new stack frame.
    - Checks base case: Is \(1 \le 1\)? **Yes!**
    - It immediately **returns `1`** to the method below it. This frame pops off the stack.

---

**Phase 2: Unwinding the Stack (Solving the Math)**

Now that the computer has a concrete number (`1`), it can hand it backward down the line to complete the frozen multiplication steps.

text

```
[Step 5]  factorial(2) finishes:  Computes  2 * (result of factorial(1))  ->  2 * 1 = 2. Returns 2.
[Step 6]  factorial(3) finishes:  Computes  3 * (result of factorial(2))  ->  3 * 2 = 6. Returns 6.
[Step 7]  factorial(4) finishes:  Computes  4 * (result of factorial(3))  ->  4 * 6 = 24. Returns 24.
```

The final answer, **24**, is delivered back to your `main` method.

---

📊 Call Stack Lifecycle Diagram

Here is how the memory frames stack up and collapse during this calculation:

text

```
     💥 PHASE 1: STACKING UP 💥                   🟢 PHASE 2: UNWINDING 🟢

|  factorial(1)  | -> Returns 1           |                | 
|  factorial(2)  | -> Waits for fact(1)   |  2 * 1 = 2     | -> Returns 2
|  factorial(3)  | -> Waits for fact(2)   |  3 * 2 = 6     | -> Returns 6
|  factorial(4)  | -> Waits for fact(3)   |  4 * 6 = 24    | -> Returns 24 to main()
+----------------+                        +----------------+
```

![[Pasted image 20260927154709.png]]

# Printing sum of N natural numbers 

Print sum of first n natural numbers.

 To find the **sum of the first \(n\) natural numbers** using recursion, you add the current number \(n\) to the sum of all natural numbers smaller than it down to \(1\). For example, the sum of numbers up to \(4\) is:  
\(4+3+2+1=10\)

In programming, this problem follows the exact same mechanical pattern as the factorial problem we just looked at. The formula splits mathematically into:  
\(\text{Sum}(n)=n+\text{Sum}(n-1)\)

Here is the step-by-step breakdown using **Java**.

---

☕ The Java Code

java

```
import java.util.*;

public class Main {
    public static int sum(int n){
    // Base case for 1 as Adding zero won't make any changes
      if(n==1)
        return 1;
        
      // Recursive call for : n + sum(n-1)
      return n + sum(n-1);
    }

    public static void main(String[] args) {
      System.out.println(sum(5));
    }
}
```
---

🧱 Memory & Execution Steps (For `n = 4`)

Because this code uses **Non-Tail Recursion**, Java cannot complete the addition operation (`n + getSum(n - 1)`) until the next inner function call finishes and returns a number.

**Phase 1: Building Up the Stack (The Chain Reaction)**

1. **`getSum(4)`** is called from the main method.
    - Checks base case: Is \(4 \le 1\)? No.
    - Prepares to evaluate: `4 + getSum(3)`.
    - _It freezes here because it doesn't know what `getSum(3)` evaluates to yet._ A new stack frame is pushed.
2. **`getSum(3)`** opens a new stack frame.
    - Checks base case: Is \(3 \le 1\)? No.
    - Prepares to evaluate: `3 + getSum(2)`. _Freezes and waits._
3. **`getSum(2)`** opens a new stack frame.
    - Checks base case: Is \(2 \le 1\)? No.
    - Prepares to evaluate: `2 + getSum(1)`. _Freezes and waits._
4. **`getSum(1)`** opens a new stack frame.
    - Checks base case: Is \(1 \le 1\)? **Yes!**
    - It immediately **returns `1`** to the frame below it. This frame pops off the stack.

---

**Phase 2: Unwinding the Stack (Resolving the Math)**

Now that the computer has a concrete starting value (`1`), the frozen addition steps unwind from top to bottom:

- **`getSum(2)` resolves:** It takes the returned `1` from `getSum(1)` and completes its addition:  
    \(2+1=3\)  
    It returns `3` and its frame is destroyed.
- **`getSum(3)` resolves:** It takes the returned `3` from `getSum(2)` and completes its addition:  
    \(3+3=6\)  
    It returns `6` and its frame is destroyed.
- **`getSum(4)` resolves:** It takes the returned `6` from `getSum(3)` and completes its addition:  
    \(4+6=10\)  
    It returns the final answer **`10`** back to the `main` method.

---

📊 Call Stack Lifecycle Representation

text

```
     💥 PHASE 1: STACKING UP 💥                   🟢 PHASE 2: UNWINDING 🟢

|    getSum(1)   | -> Returns 1           |                | 
|    getSum(2)   | -> Waits for getSum(1) |  2 + 1 = 3     | -> Returns 3
|    getSum(3)   | -> Waits for getSum(2) |  3 + 3 = 6     | -> Returns 6
|    getSum(4)   | -> Waits for getSum(3) |  4 + 6 = 10    | -> Returns 10 to main()
+----------------+                        +----------------+
```

![[Pasted image 20260927160958.png]]

# Print Nth Fibonacci number

Print Nth fibonacci number.

To find a number in the **Fibonacci Sequence** using recursion, you calculate it by adding the two Fibonacci numbers that came right before it. 

The sequence starts with **0** and **1**, and looks like this:   

0,1,1,2,3,5,8,13,21,…0 comma 1 comma 1 comma 2 comma 3 comma 5 comma 8 comma 13 comma 21 comma …

𝟎,𝟏,𝟏,𝟐,𝟑,𝟓,𝟖,𝟏𝟑,𝟐𝟏,…

Mathematically, this translates to a **Tree (Non-Linear) Recursion** structure because a single function call branches out to make **two separate recursive calls**:   

Fibonacci(n)=Fibonacci(n−1)+Fibonacci(n−2)Fibonacci open paren n close paren equals Fibonacci open paren n minus 1 close paren plus Fibonacci open paren n minus 2 close paren

Fibonacci(𝑛)=Fibonacci(𝑛−1)+Fibonacci(𝑛−2)

Here is the step-by-step breakdown using **Java**. 

---

☕ The Java Code

java

```
public class FibonacciExample {

    public static int getFibonacci(int n) {
        // 1. Base Cases: Fibonacci(0) = 0, Fibonacci(1) = 1
        if (n == 0){
            return 0;
        }
        if (n == 1) {
            return 1;
        }
        
        // 2. Recursive Case: Tree recursion branching into two calls
        return getFibonacci(n - 1) + getFibonacci(n - 2);
    }

    public static void main(String[] args) {
        int n = 4;
        int result = getFibonacci(n);
        System.out.println("Fibonacci number at position " + n + " is: " + result); 
        // Output: 3
    }
}
```

---

🧱 Memory & Execution Steps (For `n = 4`)

Unlike linear recursion where frames pile straight up like a tower, **Tree Recursion executes in a Depth-First Search (DFS) manner**. 

Java executes the operations from **left to right**. It will completely finish exploring, stacking, and unwinding the left side (`n - 1`) before it even begins to look at the right side (`n - 2`). 

Let’s trace exactly how `getFibonacci(4)` branches out: 

**Phase 1: Exploring the Left Branch (`n - 1`) Deeply** 

1. **`getFibonacci(4)`** is called from `main`.
    - It needs to calculate `getFibonacci(3) + getFibonacci(2)`.
    - It must evaluate the **left call first**. It freezes and pushes `getFibonacci(3)` onto the stack. 
2. **`getFibonacci(3)`** opens a frame.
    - Needs `getFibonacci(2) + getFibonacci(1)`.
    - Evaluates left call first: Freezes and pushes `getFibonacci(2)`. 
3. **`getFibonacci(2)`** opens a frame.
    - Needs `getFibonacci(1) + getFibonacci(0)`.
    - Evaluates left call first: Freezes and pushes `getFibonacci(1)`. 
4. **`getFibonacci(1)`** opens a frame.
    - Hits base case! **Returns `1`** back down to `getFibonacci(2)` and pops off the stack. 

**Phase 2: Solving the Remaining Right Branches** 

5. Control returns to **`getFibonacci(2)`**. It now has its left answer (`1`).
    - It moves to its **right call**: `getFibonacci(0)`.
    - `getFibonacci(0)` hits a base case and **returns `0`**.
    - `getFibonacci(2)` can finally do its addition: `1 + 0 = 1`. **Returns `1`** back up to `getFibonacci(3)` and pops off. 
6. Control returns to **`getFibonacci(3)`**. It now has its left answer (`1`).
    - It moves to its **right call**: `getFibonacci(1)`.
    - `getFibonacci(1)` hits a base case and **returns `1`**.
    - `getFibonacci(3)` does its addition: `1 + 1 = 2`. **Returns `2`** back up to `getFibonacci(4)` and pops off. 
7. Control returns to the original **`getFibonacci(4)`**. It finally has its left answer (`2`).
    - It moves to its **right call**: `getFibonacci(2)`.
    - This right branch goes through its own mini-tree process (evaluating `getFibonacci(1) + getFibonacci(0)`) and eventually **returns `1`**. 
8. **Final Calculation:** `getFibonacci(4)` combines both major branches:  
    
    ![](data:image/gif;base64,R0lGODlhAQABAIAAAP///wAAACH5BAEAAAAALAAAAAABAAEAAAICRAEAOw==)
    
    Left Branch (2)+Right Branch (1)=3Left Branch (2) plus Right Branch (1) equals 3
    
    Left Branch (2)+Right Branch (1)=3
    
    It returns **`3`** to the `main` method. 

---

📊 The Execution Tree Diagram

Instead of a linear stack list, tree recursion is best visualized as a branching family tree. The numbers in circles show the **order** in which the functions are actually processed: 

text

```
                      ① getFibonacci(4)  [Returns 2 + 1 = 3]
                            /       \
                           /         \
        ② getFibonacci(3) [Ret 1+1=2] ⑦ getFibonacci(2) [Ret 1+0=1]
               /       \                     /       \
              /         \                   /         \
③ getFibonacci(2) [Ret 1] ⑥ getFib(1) [Ret 1] ⑧ getFib(1) [Ret 1] ⑨ getFib(0) [Ret 0]
     /        \
    /          \
④ getFib(1)  ⑤ getFib(0)
 [Returns 1]   [Returns 0]
```

⚠️ Performance Note: The Inefficiency of Tree Recursion

Notice how `getFibonacci(2)` had to be completely calculated twice from scratch (Step ③ and Step ⑦)? As `n` grows larger, this duplication explodes exponentially, causing the program to repeat millions of identical calculations and crash with a `StackOverflowError` very easily.

![[Pasted image 20260927161632.png]]

# Check if array is sorted or not 

Check if a given array is sorted or not 

To determine if an array is sorted in ascending order using recursion, we ==break the problem down into a series of **adjacent pairwise comparisons**==.

Instead of checking the whole array at once with a loop, recursion checks if the **first two elements** are sorted, and then asks the remaining subarray to check itself.

---

💡 The Core Logical Concept

An array is sorted if and only if:

1. The element at the current index is **less than or equal to** the next element: `arr[index] <= arr[index + 1]`.

2. The **rest of the array** starting from `index + 1` is also sorted.

As we move from left to right, if we ever find a pair where `arr[index] > arr[index + 1]`, we instantly break and return `false`. If we manage to reach the end of the array without triggering that violation, we return `true`.

---

☕ The Java Code

To track our position across recursive calls without physically slicing or copying the array (which wastes memory), we pass a tracking variable: **`index`**.

java

```
public class SortedArrayCheck {

    public static boolean isSorted(int[] arr, int index) {
        // 1. Base Case: If we reach the last element, the array is sorted
        if (index == arr.length - 1) {
            return true;
        }
        
        // 2. Work: Check if the current pair violates the sorted rule
        if (arr[index] > arr[index + 1]) {
            return false; // Found an unsorted pair, exit early!
        }
        
        // 3. Recursive Case: Move to the next index
        return isSorted(arr, index + 1);
    }

    public static void main(String[] args) {
        int[] myArray = {2, 5, 8, 12};
        
        // Start checking from index 0
        boolean result = isSorted(myArray, 0); 
        
        System.out.println("Is the array sorted? " + result); // Output: true
    }
}
```

Use code with caution.

---

🧱 Tracing the Logic Step-by-Step (For `[2, 5, 8, 12]`)

Let’s trace exactly how the computer evaluates `isSorted(myArray, 0)`:

- **Step 1: `isSorted(arr, 0)`**
    - Is `index` (0) \(\ge \) `length - 1` (3)? No.
    - Check work: Is `arr[0] > arr[1]` (\(2 > 5\))? No. Everything looks good so far.
    - **Recursive Call:** Delegates to `isSorted(arr, 1)`.
- **Step 2: `isSorted(arr, 1)`**
    - Is `index` (1) \(\ge \) 3? No.
    - Check work: Is `arr[1] > arr[2]` (\(5 > 8\))? No. Still looking good.
    - **Recursive Call:** Delegates to `isSorted(arr, 2)`.
- **Step 3: `isSorted(arr, 2)`**
    - Is `index` (2) \(\ge \) 3? No.
    - Check work: Is `arr[2] > arr[3]` (\(8 > 12\))? No.
    - **Recursive Call:** Delegates to `isSorted(arr, 3)`.
- **Step 4: `isSorted(arr, 3)` (Hitting the Base Case)**
    - Is `index` (3) \(\ge \) 3? **Yes!**
    - We have successfully reached the end of the array without discovering a single out-of-order pair.
    - It returns **`true`**.

Because this is **Tail Recursion** (the recursive call is the final value being returned), the `true` flag bubbles straight back down the call stack instantly to the `main` method.

---

🛑 What happens if it's NOT sorted? (e.g., `[2, 9, 5, 12]`)

1. `isSorted(arr, 0)` checks \(2 > 9\) (False) \(\rightarrow \) Calls `isSorted(arr, 1)`.
2. `isSorted(arr, 1)` checks **\(9 > 5\) (True!)** \(\rightarrow \) Instantly **returns `false`**.
3. The remaining element (`12`) is entirely ignored, saving processor cycles.
![[Pasted image 20260927165204.png]]
# First Occurrence 

Write a Function to find the first occurrence of an element in an array .
To find the **first occurrence** of a key (target value) in an array using recursion, we use a tracking variable called **`index`** to inspect the array from left to right, one element at a time.

Instead of using a loop, the function checks if the element at the current index matches the key. If it doesn't, the function increments the index and delegates the search to the next recursive call.

---

💡 The Core Logical Concept

At any given step, there are only three possible scenarios:

1. **Out of Bounds (Base Case - Failure):** If our `index` reaches the end of the array, it means we searched everywhere and the key does not exist. We return `-1`.
2. **Match Found (Base Case - Success):** If `arr[index] == key`, we found the first occurrence! We immediately return the current `index`.
3. **Keep Searching (Recursive Case):** If the current element doesn't match, we move to the next spot by calling the function again with `index + 1`.

```
public static int firstOcccurence(int arr[] , int key , int i){
	// Base case
	if(i == arr.length){
		return -1;
	}

	if(arr[i] == key){
		return i;
	}
	return firstOccurence(arr , key , i+1);
}
```

Tracing the Logic Step-by-Step (For `key = 8`)

Let’s watch how the function processes `myArray = {5, 8, 12, 8, 3}`: 

- **Step 1: `findFirst(arr, 8, 0)`**
    - Is index (0)≥is greater than or equal to≥length (5)? No.
    - Does `arr[0]` equal `8`? No, `arr[0]` is `5`.
    - **Action:** Calls `findFirst(arr, 8, 1)`. 

- **Step 2: `findFirst(arr, 8, 1)`**
    - Is index (1)≥is greater than or equal to≥5? No.
    - Does `arr[1]` equal `8`? **Yes!** `arr[1]` is `8`.
    - **Action:** Hits the success base case and instantly returns **`1`**. 
    
Because this is **Tail Recursion**, the index number `1` skips back through the stack frames and lands directly in your `main` method. The rest of the array (`12`, the second `8`, and `3`) is left completely untouched, maximizing efficiency. 

---
# Last Occurrence 

Write a function to find the last occurrence of an element  in an array 

1. In earlier question we were looking with self first and then look forward to find the occurrence.
2. In our last occurrence case we'll be looking forward and then compare with self.

```
public static int lastOccurrence( int arr[] , int key , int i){
	if( i == arr.length){
		return -1;
	}
	int isFound = lastOccurrence(arr, key , i+1);
	if(isFound! = -1 && arr[i]== key){
		return i;
	}
	return isFound;
}
```


# Print x to the power n 

print x^n;

intuitive formula  =  x^n  = x * x^n-1
Base Case = x^1   = x;

```
public static int power(int x , int n){
	// Base Case
	if(n == 0){
		return 1;
	}
	//Recurive call to the power function
	return x * power(x , n-1);
}
```
# Print x to the power n (optimized)

Print x^n in O(logn)

x^n
n = even 
which can be written as = x^ n/2 * x^ n/2

x^n
n = odd 
In that case  = x  * x^n/2 * x^n/2

```
public static int optimizedPower(int a , int n){
	if(n ==0){
		return 1;
	}
	int halfPowerSq = optimizedPower(a , n/2) * optimizedPower(a , n/2);
	// n is odd
	
	if(n% 2 != 0){
		halfPowerSq = a * halfPowerSq;
	}
	
	return halfPowerSq;
}
```

**Note: This thing here still has its time complexity as O(n) as in 5 line we are calling the function twice to calculate there half's , instead of which we can store this function call in one variable and take the square of that variable as the function is getting call for same half part in case even power**

```
public static int optimizedPower(int a , int n){  O(log n)
	if(n ==0){
		return 1;
	}
	int halfPower = optimizedPower(a , n/2)
	int halfPowerSq = halfPower * halfPower;
	
	// n is odd
	if(n% 2 != 0){
		halfPowerSq = a * halfPowerSq;
	}
	
	
	return halfPowerSq;
}
```