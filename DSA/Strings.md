# What is String?

In Java, a **`String` is an object that represents a sequence of characters** (like text). Unlike primitive data types like `int` or `char`, `String` is a full class defined in the `java.lang` package.

The most important concept to remember about Java strings is that they are **immutable**. Once you create a string object, its content **cannot be changed** in memory. If you alter it, Java secretly creates a brand-new string object.

---

🧱 How Strings are Created (The String Pool)

There are two primary ways to create a string in Java, and they behave differently behind the scenes due to a special memory area called the **String Constant Pool**:

1. Using String Literals (Recommended)

java

```
String s1 = "Java";
String s2 = "Java";
```

- **What happens:** Java checks the String Pool first. If `"Java"` already exists, `s2` will point to the exact same memory location as `s1` to save RAM.

2. Using the `new` Keyword

java

```
String s3 = new String("Java");
```

- **What happens:** This forces Java to bypass the pool optimization and allocate a **completely brand-new object** in normal heap memory.

---

💻 Complete Working Example

Here is a practical Java program demonstrating string creation, immutability, comparisons, and common built-in methods.

java

```
public class StringExample {
    public static void main(String[] args) {
        // 1. Creation
        String greeting = "Hello";
        
        // 2. Demonstrating Immutability
        // This does NOT change 'greeting'. It creates a new string "Hello World"
        // and assigns it to a new reference variable 'fullGreeting'.
        String fullGreeting = greeting.concat(" World"); 
        
        System.out.println("Original String: " + greeting);     // Output: Hello
        System.out.println("New Concatenated: " + fullGreeting); // Output: Hello World
        System.out.println("--------------------------------");

        // 3. String Comparison (Literal vs Object)
        String a = "Apple";
        String b = "Apple";
        String c = new String("Apple");

        // '==' checks memory addresses. 'equals()' checks actual text contents.
        System.out.println("a == b : " + (a == b));      // true (They share the same Pool reference)
        System.out.println("a == c : " + (a == c));      // false (c is an entirely new object in Heap)
        System.out.println("a.equals(c) : " + a.equals(c)); // true (The text contents are identical)
        System.out.println("--------------------------------");

        // 4. Useful String Methods
        String text = " Java Programming ";
        
        System.out.println("Length: " + text.length());          // 18 (Includes spaces)
        System.out.println("Trimmed: '" + text.trim() + "'");     // Removes leading/trailing spaces
        System.out.println("Character at index 2: " + text.charAt(2)); // 'a' (0-indexed, index 0 is space)
        System.out.println("Substring(6, 13): " + text.substring(6, 13)); // Extracts "Program"
    }
}
```

---

⚡ Quick Tip: `StringBuilder`

Because strings are immutable, changing a string repeatedly inside a loop (like adding text over and over) creates hundreds of temporary objects, slowing down your program. If you need to modify text frequently, use **`StringBuilder`** instead, as it allows direct modification without wasting memory.

# Input / Output 

To handle **String inputs and outputs** in Java, you ==use the standard **`Scanner` class** (for reading data) and **`System.out` methods** (for printing data)==.

Reading strings requires care because Java handles spaces differently depending on the method you choose.

---

📥 1. String Input (The `Scanner` Class)

To take inputs from a user, you must import `java.util.Scanner` and create a Scanner object connected to the keyboard sequence (`System.in`). There are two main ways to capture text:

- **`next()`**: Reads text **only until it hits a space** (captures a single word).
- **`nextLine()`**: Reads the **entire line of text**, including all spaces, until you hit Enter.

---

📤 2. String Output

There are two primary ways to print string data to the console terminal:

- **`System.out.print()`**: Prints the text and leaves the cursor on the **same line**.
- **`System.out.println()`**: Prints the text and automatically moves the cursor to a **new line**.

---

💻 Complete Working Code Example

Here is a ready-to-run Java program demonstrating how to correctly read words, full sentences, and print them out.

java

```
import java.util.Scanner; // Required import for taking user input

public class StringInputOutput {
    public static void main(String[] args) {
        // Create a Scanner object to read from keyboard input
        Scanner scanner = new Scanner(System.in);

        // --- EXAMPLE 1: Reading a single word ---
        System.out.print("Enter your first name (single word): ");
        // .next() stops reading as soon as it sees a space
        String firstName = scanner.next(); 

        // --- IMPORTANT: Clear the buffer ---
        // .next() leaves the hidden "Enter" key behind in memory. 
        // We call nextLine() once to clear it before reading full text.
        scanner.nextLine(); 

        // --- EXAMPLE 2: Reading a full sentence ---
        System.out.print("Enter your favorite quote (full sentence): ");
        // .nextLine() reads everything until you press Enter
        String quote = scanner.nextLine(); 

        // --- OUTPUT SECTION ---
        System.out.println("\n--- Final Summary ---");
        System.out.println("Hello, " + firstName + "!"); 
        System.out.println("Your favorite quote is: \"" + quote + "\"");

        // Close the scanner object to free up system resources
        scanner.close();
    }
}
```

⚠️ Common Beginner Trap: The Buffer Skip

If you try to read a **number** (like `scanner.nextInt()`) or a **single word** (like `scanner.next()`) right before calling `scanner.nextLine()`, the second input might get skipped completely. This happens because the previous methods leave the `\n` (newline character) behind. Always insert a dummy `scanner.nextLine();` to clear the buffer between transitions!

---
# String length

In Java, you find the length of a string ==using the built-in **`length()` method**==. This method returns the total number of characters in the string, **including spaces, punctuation, and special symbols**.

---

💻 Simple Example

java

```
public class Main {
    public static void main(String[] args) {
        String text = "Hello World!";
        
        // Using the length() method
        int totalCharacters = text.length();
        
        System.out.println("The length of the string is: " + totalCharacters);
        // Output: The length of the string is: 12
    }
}
```

_Note: The count is **12** because it includes the 5 letters of "Hello", 1 space, 5 letters of "World", and 1 exclamation mark._

---

⚠️ Common Pitfalls to Watch Out For

1. Arrays vs. Strings (The Bracket Trap)

A very common interview trick or beginner mistake is mixing up how you get the size of an Array versus a String:

- **Arrays** use a `.length` **property** (no parentheses): `int size = myArray.length;`
- **Strings** use a `.length()` **method** (with parentheses): `int size = myString.length();`

2. The `NullPointerException`

If a string variable is `null` (meaning it hasn't been initialized to point to any text), calling `.length()` will crash your program.

java

```
String text = null;
int size = text.length(); // ❌ This will throw a NullPointerException!
```


_Safe Practice:_ Always check if a string is null before checking its length:

java

```
if (text != null) {
    int size = text.length();
}
```

#  String Concatenate 

String concatenation means joining the strings together.

In Java, **String concatenation** is ==the process of joining two or more strings together to form a single new string==. Because strings are immutable, concatenation always creates a brand-new string object in memory.

You can concatenate strings in Java using **four different methods**, depending on your specific use case.

---

🛠️ 1. The `+` Operator (Most Common)

The simplest and most popular way to join strings is using the **`+` operator**. You can also use the `+=` shortcut operator.

java

```
String firstName = "John";
String lastName = "Doe";

String fullName = firstName + " " + lastName; 
System.out.println(fullName); // Output: John Doe
```

Use code with caution.

⚠️ The Number Trap (Left-to-Right Evaluation)

If you mix numbers and strings using the `+` operator, Java evaluates from **left to right**. If a string comes first, everything after it becomes a string.

java

```
System.out.println("Result: " + 10 + 20); // Output: Result: 1020 (Concatenation)
System.out.println(10 + 20 + " Result"); // Output: 30 Result (Addition then Concatenation)
```


---

🔗 2. The `concat()` Method

The `String` class provides a built-in `concat()` method. It only accepts other strings as arguments.

java

```
String s1 = "Hello";
String s2 = " World";

String result = s1.concat(s2);
System.out.println(result); // Output: Hello World
```


_Note: If `s1` or `s2` is `null`, this method will throw a `NullPointerException`._

---

⚡ 3. `StringBuilder` or `StringBuffer` (Best for Performance)

If you are joining strings inside a loop (e.g., adding words to a sentence 1,000 times), using `+` creates hundreds of temporary objects, wasting memory and slowing down your code.

**`StringBuilder`** modifies the same block of memory directly, making it incredibly fast.

java

```
StringBuilder sb = new StringBuilder();
sb.append("Java ");
sb.append("Programming ");
sb.append("2026");

String finalStr = sb.toString();
System.out.println(finalStr); // Output: Java Programming 2026
```


---

🍱 4. `String.join()` (Best for Lists or Delimiters)

Introduced in Java 8, this method allows you to join a list of strings using a specific separator (like a comma or space) without manually appending it between items.

java

```
// Syntax: String.join(delimiter, elements...)
String message = String.join("-", "Java", "is", "cool");

System.out.println(message); // Output: Java-is-cool
```


---

📊 Quick Direct Comparison

|Method|Best Used For|Handles Nulls?|Performance|
|---|---|---|---|
|**`+` Operator**|Quick, simple log prints or combining 2-3 variables.|Converts `null` to the literal string `"null"`.|Slow inside loops.|
|**`concat()`**|Combining exactly two string objects.|Throws `NullPointerException`.|Moderate.|
|**`StringBuilder`**|Modifying or building strings **inside a loop**.|Throws error if passing null elements directly.|**Fastest / Most Efficient**.|
|**`String.join()`**|Creating CSV-like lines or joining arrays/lists.|Skips or throws based on input format.|Efficient.|

---
# String charAt Method

The **`charAt(int index)`** method is a built-in function of the Java `String` class. It allows you to **retrieve a single character at a specific position (index)** inside a string.

In Java, strings are **0-indexed**. This means the very first character of the string lives at index `0`, the second character lives at index `1`, and the last character lives at index `length() - 1`.

---

🎨 Visual Layout of String Indices

If you have a string `"Java"`, this is how Java maps the indices under the hood:

text

```
String text = "Java";

Character:   |  J  |  a  |  v  |  a  |
             +-----+-----+-----+-----+
Index:       |  0  |  1  |  2  |  3  |
```

- `text.charAt(0)` returns `'J'`
- `text.charAt(2)` returns `'v'`

---

💻 Complete Working Code Example

Here is a simple program showing how to read specific characters and how to use `charAt()` inside a loop to inspect every character in a word.

java

```
public class CharAtExample {
    public static void main(String[] args) {
        String message = "Hello!";

        // 1. Fetching a single character
        char firstLetter = message.charAt(0);
        char lastLetter = message.charAt(message.length() - 1); // 6 - 1 = index 5

        System.out.println("First Character: " + firstLetter); // Output: J
        System.out.println("Last Character: " + lastLetter);   // Output: !
        System.out.println("---------------------------------");

        // 2. Looping through a String using charAt()
        System.out.println("Printing character by character:");
        for (int i = 0; i < message.length(); i++) {
            System.out.println("Index " + i + " is: " + message.charAt(i));
        }
    }
}
```

Output:

text

```
First Character: H
Last Character: !
---------------------------------
Printing character by character:
Index 0 is: H
Index 1 is: e
Index 2 is: l
Index 3 is: l
Index 4 is: o
Index 5 is: !
```

---

⚠️ The Danger Zone: `StringIndexOutOfBoundsException`

If you pass an index number that is **negative** or **greater than or equal to the length** of the string, your program will crash.

java

```
String word = "Cat"; // Length is 3 (Indices: 0, 1, 2)

char error1 = word.charAt(-1); // ❌ Crashes! No negative indices in Java.
char error2 = word.charAt(3);  // ❌ Crashes! Index 3 does not exist.
```

# Check if a String is Palindrome

![[Pasted image 20260909195720.png]]

Palindrome strings are nothing but strings that are same when reversed.

![[Pasted image 20260909200818.png]]
## Two pointers approach 

==A **palindrome string** is a word, phrase, or sequence of characters that **reads the exact same backward as forward**==. Examples include words like **"radar"**, **"madam"**, or **"racecar"**.

Checking for a palindrome tests your ability to manipulate strings and optimize performance by using pointers.

---

💡 The Logic: The Two-Pointer Approach

The most efficient way to check for a palindrome is the **Two-Pointer Approach**. Instead of reversing the whole string (which wastes memory), you compare characters from both ends moving inward.

1. Place a **`left` pointer** at the start of the string (index `0`).
2. Place a **`right` pointer** at the end of the string (index `length() - 1`).
3. Compare the characters at `left` and `right` using **`charAt()`**:
    - If they match, move the pointers closer together (`left++` and `right--`) and check the next pair.
    - If they **do not match**, you can stop immediately—the string is **not a palindrome**.
4. Repeat this loop until the pointers meet or cross in the middle (`left >= right`). If all pairs matched, it is a valid palindrome.

Visualizing "radar":

text

```
Step 1:  [r] a d a [r]   --> 'r' == 'r' (Match! Move pointers inward)
          ^         ^
         left     right

Step 2:   r [a] d [a] r   --> 'a' == 'a' (Match! Move pointers inward)
             ^     ^
            left  right

Step 3:   r  a [d] a  r   --> left and right meet at 'd'. Loop ends.
                ^
            left/right
```

Use code with caution.

---

💻 Java Code Implementation

Here is a clean, optimized Java program using a method that returns `true` or `false`.

java

```
public class PalindromeCheck {
    public static void main(String[] args) {
        String word1 = "racecar";
        String word2 = "java";

        System.out.println("Is '" + word1 + "' a palindrome? " + isPalindrome(word1)); // true
        System.out.println("Is '" + word2 + "' a palindrome? " + isPalindrome(word2)); // false
    }

    public static boolean isPalindrome(String str) {
        // Handle edge case: an empty string or 1-character string is a palindrome
        if (str == null || str.length() <= 1) {
            return true;
        }

        int left = 0;
        int right = str.length() - 1;

        // Loop until pointers meet in the middle
        while (left < right) {
            // Compare characters at both positions
            if (str.charAt(left) != str.charAt(right)) {
                return false; // Found a mismatch, not a palindrome!
            }
            
            // Move pointers inward
            left++;
            right--;
        }

        return true; // All characters matched perfectly
    }
}
```

Use code with caution.

---

⚡ Complexity Analysis

- **Time Complexity:** **\(O(N)\)**, where \(N\) is the length of the string. In the worst-case scenario, we look at each character exactly once.
- **Space Complexity:** **\(O(1)\)** (Constant Space). We only use two integer variables (`left` and `right`), making this approach highly memory efficient compared to creating a reversed copy of the string.

---

# Question 2

![[Pasted image 20260910190308.png]]

![[Pasted image 20260910190549.png]]

Based on the images provided, here is the **step-by-step logic, conditions, and method** used to solve the **"Shortest Path to Destination"** question.

---

## Core Concept & Conditions

The problem asks for the **shortest straight-line path (displacement)** from the starting position to the final destination after following a series of directional steps.

To solve this mathematically, we model the directions on a **2D Cartesian coordinate plane** where:

- The starting point is always the origin: **\((x = 0, y = 0)\)**
- **North (N)** increases the vertical position: \(y = y + 1\)
- **South (S)** decreases the vertical position: \(y = y - 1\)
- **East (E)** increases the horizontal position: \(x = x + 1\)
- **West (W)** decreases the horizontal position: \(x = x - 1\)

---

## Step-by-Step Traversal Walkthrough

The input string provided in the example is: **`"WNEENESENNN"`**

Let's track the values of \(x\) and \(y\) character by character starting from \((0,0)\):

1. **`W`** \(\rightarrow \) Move West: \(x = -1, y = 0\)
2. **`N`** \(\rightarrow \) Move North: \(x = -1, y = 1\)
3. **`E`** \(\rightarrow \) Move East: \(x = 0, y = 1\)
4. **`E`** \(\rightarrow \) Move East: \(x = 1, y = 1\)
5. **`N`** \(\rightarrow \) Move North: \(x = 1, y = 2\)
6. **`E`** \(\rightarrow \) Move East: \(x = 2, y = 2\)
7. **`S`** \(\rightarrow \) Move South: \(x = 2, y = 1\)
8. **`E`** \(\rightarrow \) Move East: \(x = 3, y = 1\)
9. **`N`** \(\rightarrow \) Move North: \(x = 3, y = 2\)
10. **`N`** \(\rightarrow \) Move North: \(x = 3, y = 3\)
11. **`N`** \(\rightarrow \) Move North: \(x = 3, y = 4\)

- **Final Destination Coordinates:** **\((3, 4)\)**

---
## Calculating the Shortest Distance

The shortest route between any two points on a plane is a straight line. We use the **Euclidean Distance Formula**:

\(\text{Distance}=\sqrt{(x_{2}-x_{1})^{2}+(y_{2}-y_{1})^{2}}\)

Plugging in our starting coordinates \((0,0)\) and destination \((3,4)\):

\(\text{Distance}=\sqrt{(3-0)^{2}+(4-0)^{2}}\)  
\(\text{Distance}=\sqrt{3^{2}+4^{2}}\)  
\(\text{Distance}=\sqrt{9+16}\)  
\(\text{Distance}=\sqrt{25}=\mathbf{5}\)

---

```
public static float getShortestPath(String path){
	int x = 0 ; y = 0;
	for(int i = 0 ; i<path.length() ; i++){
		char dir = path.charAt(i);
		//South
		if(dir== 'S'){
			y--;
		}
		//North
		else if (dir == 'N'){
			y++;
		}
		//West
		else if (dir == 'W'){
			x--;
		}
		else{
			x++;
		}
		int x2=  x*x;
		int y2 = y*y;
		return (float)Math.sqrt(x2+y2)
	}
}

public staticc void main(String args[]){
	String path = "WNEENESENN";
	System.out.println(getShortestPath(path));
}
```
# String Function - compare 

when we normal want to compare two values we usually go with symbol == 
 , but in case strings it won't work correctly.

**String Interning** is a memory optimization technique in Java that ==ensures **all identical string values share a single copy in memory**==. Instead of duplicating the same text over and over in RAM, Java stores unique instances in a specialized internal structure called the [String Constant Pool](https://dev.to/tpointtech123/a-beginners-guide-to-java-string-interning-ikh).

---

💡 How String Interning Works

Whenever a String is interned, the Java Virtual Machine (JVM) checks the String Pool first:

- If the text **already exists** in the pool, Java discards the duplicate attempt and returns a reference to the existing instance.
- If the text **does not exist**, Java adds it to the pool and returns its new reference.

Java automatically interns all **string literals** at compile-time. However, strings created dynamically at runtime (like from user inputs, databases, or using the `new` keyword) are stored in standard heap memory as duplicates unless you explicitly intern them.

---

💻 The `intern()` Method with Example

You can manually force any string to be tracked by the String Pool using the **`intern()` method**.

java

```
public class InternExample {
    public static void main(String[] args) {
        // Automatically interned by JVM (Stored in String Pool)
        String s1 = "Java"; 
        
        // Explicitly forced into a fresh heap space (Duplicate object)
        String s2 = new String("Java"); 
        
        // Manually interning s2: JVM looks up "Java" in the pool,
        // sees s1 is already there, and assigns s1's address to s3.
        String s3 = s2.intern(); 

        // --- TESTING EQUALITY (== checks memory address) ---
        
        // false: s1 is in the String Pool, s2 is a distinct object in Heap
        System.out.println("s1 == s2 : " + (s1 == s2)); 
        
        // true: s3 now points to the exact same pooled reference as s1
        System.out.println("s1 == s3 : " + (s1 == s3)); 
    }
}
```

---

🎨 Visual Layout of Memory Transitions

When the above program runs, Java divides the object placements like this:

text

```
       [Normal Heap Memory]               [String Pool (Inside Heap)]
      +--------------------+                 +--------------------+

      |                    |                 |                    |
s2 -> | Object ("Java")    |                 |   Object ("Java")  | <- s1

      |                    |                 |          ^         |
      +--------------------+                 +----------|---------+
                                                        |
s3 -----------------------------------------------------+ (Points here after .intern())
```

---

⚖️ When Should You Use `intern()`?

While saving memory sounds perfect, you should **not** intern every string blindly.

- **Good Use Case:** You are processing millions of records (like importing log files, CSV records, or location states) where a small set of words (like `"SUCCESS"`, `"NY"`, `"CA"`) repeats millions of times. Interning these reduces your application's RAM footprint drastically.
    
- **Bad Use Case:** You have highly unique strings (like individual user IDs or timestamps). The String Pool operates internally like a hash table; filling it with millions of unique entries introduces computational lookup delays and harms overall garbage collection speeds.

---
The fundamental difference between **`==`** and **`.equals()`** when working with Strings in Java comes down to what they are actually evaluating: **`==` compares memory location (address)**, while **`.equals()` compares the actual text content**.

---

📊 Direct Comparison

|Feature|`==` Operator|`.equals()` Method|
|---|---|---|
|**What it checks**|**Reference (Identity)**: Checks if both variables point to the exact same spot in memory.|**Value (Content)**: Checks if the sequence of characters inside the strings matches exactly.|
|**Type**|Comparison Operator|Method inherited from the `Object` class|
|**Handles Nulls?**|**Safe**: Returns `false` without crashing if one side is `null`.|**Risky**: Throws a `NullPointerException` if called on a `null` object.|
|**Usage Rule**|Use for **primitive types** (`int`, `char`, etc.) or checking object identity.|Use for **all Object text content comparisons**.|

---

💻 Complete Code Example

This program demonstrates how the String Constant Pool can mask the danger of `==`, and why `.equals()` is the only safe way to compare text content.

java

```
public class Main {
    public static void main(String[] args) {
        String str1 = "Hello";
        String str2 = "Hello";
        String str3 = new String("Hello");

        // --- 1. Testing with the '==' operator ---
        System.out.println("--- Using '==' ---");
        
        // true: Both literals point to the exact same reference in the String Pool
        System.out.println("str1 == str2: " + (str1 == str2)); 
        
        // false: 'new String()' explicitly created a brand-new memory address in the Heap
        System.out.println("str1 == str3: " + (str1 == str3)); 

        // --- 2. Testing with the '.equals()' method ---
        System.out.println("\n--- Using '.equals()' ---");
        
        // true: The character content "Hello" is identical
        System.out.println("str1.equals(str2): " + str1.equals(str2)); 
        
        // true: The character content "Hello" is identical, memory address does not matter
        System.out.println("str1.equals(str3): " + str1.equals(str3)); 
    }
}
```

---

🎨 Memory Visualization

Here is why `str1 == str3` evaluates to `false`, but `str1.equals(str3)` evaluates to `true`:

text

```
       [Normal Heap Memory]               [String Pool (Inside Heap)]
      +--------------------+                 +--------------------+

                                             |                    |
str3 ----> [ Address: 0x888 ]                |   [ Address: 0x111 ] <--- str1
           Value: "Hello"                    |   Value: "Hello"     <--- str2

                                             |                    |
      +--------------------+                 +--------------------+

  * str1 == str3       =>  0x111 == 0x888        => FALSE
  * str1.equals(str3)  => "Hello" equals "Hello" => TRUE
```

---

🛡️ Pro Tip: The "Null Safe" Equals Strategy

If you are comparing a user-input variable against a fixed hardcoded string, always put the hardcoded literal **first** to avoid accidental crashes:

java

```
String userInput = null; // Imagine this came empty from a form submission

// ❌ Bad Practice: This will crash your application with a NullPointerException!
if (userInput.equals("ADMIN")) { } 

//  Good Practice: This safely returns false without crashing
if ("ADMIN".equals(userInput)) { } 
```

# String Function- substring 

The **`substring()`** method in Java is a built-in function of the `String` class used to extract a smaller part (a portion) of an existing string.

Because strings in Java are **immutable**, this method does not modify your original string. Instead, it creates and returns a **brand-new string object** containing the extracted characters.

---

🛠️ The Two Ways to Use `substring()`

Java provides two different versions (overloads) of this method:

1. `substring(int beginIndex)`

Extracts everything starting from the `beginIndex` all the way to the **very end** of the string.

java

```
String text = "JavaProgramming";
String result = text.substring(4); 

System.out.println(result); // Output: Programming
```


2. `substring(int beginIndex, int endIndex)`

Extracts a specific segment between two indices.

- ⚠️ **Crucial Rule:** The `beginIndex` is **inclusive** (includes that character), but the `endIndex` is **exclusive** (stops just _before_ that character).
- **Formula:** The length of the generated substring is always `endIndex - beginIndex`.

java

```
String text = "JavaProgramming";
// Extracts indices 0, 1, 2, and 3 (stops right before index 4)
String result = text.substring(0, 4); 

System.out.println(result); // Output: Java
```
---

🎨 Visual Index Mapping

Let's see how Java handles indices for the string `"Hello"` under the hood:

text

```
Index:       0     1     2     3     4
Character: |  H  |  e  |  l  |  l  |  o  |
```

- `text.substring(1, 4)` starts at index `1` (`'e'`) and goes up to index `4` (`'o'`), but excludes it.
- Result: **`"ell"`**

---

💻 Complete Working Code Example

java

```
public class SubstringExample {
    public static void main(String[] args) {
        String email = "john.doe@example.com";

        // Find the position of the '@' symbol dynamically
        int atSymbolIndex = email.indexOf('@');

        // Extract the username (everything before '@')
        String username = email.substring(0, atSymbolIndex);

        // Extract the domain (everything after '@')
        String domain = email.substring(atSymbolIndex + 1);

        System.out.println("Full Email: " + email);
        System.out.println("Username:   " + username); // Output: john.doe
        System.out.println("Domain:     " + domain);   // Output: example.com
    }
}
```

---

⚠️ Common Mistake: `StringIndexOutOfBoundsException`

If you pass an index that doesn't make logical sense, your program will crash. This happens if:

- Any index is **negative** (e.g., `text.substring(-1)`).
- `beginIndex` is **larger** than the total length of the string.
- `beginIndex` is **greater than** the `endIndex` (e.g., `text.substring(5, 2)`).


# Question No 3 . Print the largest string

![[Pasted image 20260910192942.png]]

lexicographic : Alphabetic order 

Based on the image provided, the problem asks to find the **"largest string"** from a set of words: `"apple"`, `"mango"`, and `"banana"`.

In Java string programming, "largest" almost always refers to the **lexicographical largest string** (meaning the word that comes latest alphabetically, like a dictionary entry), rather than the word with the most characters.

---

💡 The Core Logic: Lexicographical Comparison

To find the largest string lexicographically, we use the built-in **`compareTo()`** method.

1. **Set up a Tracker:** Pick the very first string in your list and assume it is currently the largest. Save it in a variable called `largest`.
2. **Loop & Compare:** Go through the remaining strings one by one.
3. **Use `compareTo()`:** Compare the current string in the loop against your `largest` tracker:
    - `str1.compareTo(str2)` returns a **positive number** if `str1` comes _after_ `str2` alphabetically.
    - It returns a **negative number** if `str1` comes _before_ `str2`.
    - It returns `0` if they are identical.
4. **Update Tracker:** If the current string comes after your tracker word (`current.compareTo(largest) > 0`), update your tracker: `largest = current`.
5. **Result:** Once the loop finishes, the `largest` variable holds the final answer.

---

🎯 Walkthrough of the Example

Let's test the items from your image: `["apple", "mango", "banana"]`

- **Step 1:** Initialize `largest = "apple"`.
- **Step 2:** Compare `"mango"` with `"apple"`.
    - `"mango".compareTo("apple")` gives a **positive value** because 'm' comes after 'a'.
    - Update: `largest = "mango"`.
- **Step 3:** Compare `"banana"` with `"mango"`.
    - `"banana".compareTo("mango")` gives a **negative value** because 'b' comes before 'm'.
    - No update.

**Final Output:** **`"mango"`**

---

🔍 Alternative Logic: What if it meant maximum length?

If your goal was purely based on the **number of characters** (string length):

1. Track the word with the highest count using `.length()`.
2. `"apple"` has 5 characters, `"mango"` has 5 characters, `"banana"` has 6 characters.
3. In that context, **`"banana"`** would be the winner.

_(Note: In the curriculum this slide comes from, they are teaching alphabetical string sorting using `.compareTo()`, so **"mango"** is the intended correct answer)._

**comparetoIgnoreCase**

---

```
public static void main(String args[]){
	String largest = fruits[0];  
	for(int i = 1; i,fruits.length ; i++){
		if(largest.compareTo(fruits[i])<0){
			largest = fruits[i];
		}
	}
	System.out.println(largest);
}

```

Time Complexity = letter length O(x+n);

# Why String are Immutable?

What are strings?

In Java, **Strings are immutable**, meaning that once a `String` object is created in memory, its contents **cannot be changed**. If you modify a string variable (e.g., converting it to uppercase), Java secretly creates an entirely new string object elsewhere in memory and updates your variable to point there.

Java makes strings immutable for **four critical reasons**: **Security, Memory Optimization, Thread Safety, and Hashing Efficiency**.

---

🧱 1. The String Constant Pool (Memory Optimization)

Strings are the most heavily used data type in programming. To save RAM, Java uses a unique memory area called the **String Constant Pool**.

If 100 variables hold the value `"Admin"`, Java creates **only one** `"Admin"` object in the pool, and all 100 variables point to it.

- **The Problem if Strings were mutable:** If strings could be changed, changing the value of _one_ variable from `"Admin"` to `"User"` would instantly change all 99 other users to a `"User"` clearance level. Immutability guarantees that variables sharing text cannot corrupt each other.

---

🔒 2. Security

Strings are used to store sensitive information across applications, such as **database URLs, usernames, passwords, file paths, and network connections**.

Consider this scenario if Strings were mutable:

java

```
// A security check verifies you are opening a safe file
String filePath = "/safe/documents/report.pdf"; 

checkPermissions(filePath); // Step 1: System confirms this file is safe

// ⚠️ MALICIOUS ACTIONS: If strings were mutable, a hacker thread could change 
// the contents of 'filePath' right here, right before the OS opens it:
filePath.changeTo("/system/critical/passwords.txt"); 

openFile(filePath); // Step 2: System accidentally opens a dangerous file
```

Because strings are immutable, once the system checks a string parameter, it is guaranteed to remain exactly the same throughout the operation.

---

🧵 3. Thread Safety

In multi-threaded applications, multiple paths of execution run simultaneously. Sharing objects between threads usually requires complex syncing code to prevent one thread from breaking data while another is reading it.

Because strings cannot be modified, **they are inherently thread-safe**. Multiple threads can read from the exact same string pointer at the same time without any fear of data corruption.

---

🔑 4. Hashing Efficiency & Performance

Strings are widely used as keys in data collections like `HashMap` and `HashSet`.

When you place an item into a `HashMap`, Java calculates a unique math code for the key called a **HashCode**.

- Because strings are immutable, their contents never alter. This means their hashcode **never changes**.
- Java takes advantage of this by calculating the hashcode _only once_ when the string is born, caching it internally. This makes dictionary lookups incredibly fast, as Java doesn't have to recalculate the math every time you search for a key.

---

🎨 Quick Code Visualisation

java

```
String s = "Java";
s = s + " 11"; 
```

Behind the scenes, Java does not modify `"Java"`. It constructs this configuration:

text

```
Step 1:  s ----> [ "Java" ]

Step 2:          [ "Java" ]        (Abandoned in memory, eventually cleaned up)
         s ----> [ "Java 11" ]     (Brand new string object)
```

![[Pasted image 20260910210215.png]]


# StringBuilder

![[Pasted image 20260910211955.png]]

In Java, **`StringBuilder` is a companion class to `String` that represents a mutable sequence of characters.**

Unlike a standard `String` (which is immutable and cannot be changed), a `StringBuilder` acts like a **flexible, resizable array of characters**. When you add, insert, or delete text inside a `StringBuilder`, it modifies the exact same block of memory directly without creating millions of temporary string garbage objects.

---

🏎️ Why do we need `StringBuilder`? (The Performance Problem)

Consider this common code loop where someone tries to join numbers together:

java

```
String result = "";
for (int i = 0; i < 5; i++) {
    result += i; // ⚠️ BAD PRACTICE!
}
```

Use code with caution.

Behind the scenes, because strings are immutable, Java cannot expand the `result` string. Instead, every single loop cycle forces Java to allocate memory for a **brand-new string object** (`"0"`, then `"01"`, then `"02"`, etc.) and throw away the old one. If this loop runs 10,000 times, it creates 10,000 waste objects, completely hogging the CPU and system memory.

---

🛠️ The `StringBuilder` Solution

`StringBuilder` eliminates this waste by modifying text **in-place**. Here is how you write the exact same loop efficiently:

java

```
StringBuilder sb = new StringBuilder();
for (int i = 0; i < 5; i++) {
    sb.append(i); // Modifies the same object directly! Fast!
}
String finalResult = sb.toString(); // Convert back to normal String at the end
```

---

💻 Complete Working Code Example

Here is a ready-to-run Java program showcasing the most popular built-in methods of the `StringBuilder` class.

java

```
public class StringBuilderDemo {
    public static void main(String[] args) {
        // 1. Creation
        StringBuilder sb = new StringBuilder("Hello");

        // 2. append() - Add text to the very end
        sb.append(" World");
        System.out.println("After append: " + sb); // Output: Hello World

        // 3. insert() - Insert text at a specific index location
        sb.insert(5, " Beautiful");
        System.out.println("After insert: " + sb); // Output: Hello Beautiful World

        // 4. replace() - Swap out text between specific indices
        // Syntax: replace(startIndex, endIndex, newText)
        sb.replace(6, 15, "Awesome"); 
        System.out.println("After replace: " + sb); // Output: Hello Awesome World

        // 5. delete() - Delete a portion of text
        sb.delete(5, 13); // Removes " Awesome"
        System.out.println("After delete:  " + sb); // Output: Hello World

        // 6. reverse() - Inverts the entire string instantly!
        sb.reverse();
        System.out.println("After reverse: " + sb); // Output: dlroW olleH

        // 7. Convert back to a normal String
        String result = sb.toString();
    }
}
```

---

📊 `String` vs `StringBuilder` vs `StringBuffer`

Java also has another legacy class called `StringBuffer`. Here is how they stack up side by side:

|Feature|`String`|`StringBuilder`|`StringBuffer`|
|---|---|---|---|
|**Mutability**|**Immutable** (Unchangeable)|**Mutable** (Changeable) [1]|**Mutable** (Changeable)|
|**Performance**|Slow when modifying text|**Extremely Fast** [1]|Slower than `StringBuilder`|
|**Thread Safety**|Safe (cannot be changed)|**Not Thread-Safe** (Fastest)|**Thread-Safe** (Synchronized)|
|**Best Used For**|Fixed text variables, security IDs, configuration strings.|Single-threaded apps where you are **modifying text inside loops**.|Multi-threaded systems where multiple paths modify the same text block simultaneously.|
![[Pasted image 20260910212207.png]]

small program to append an characters in the str end with the help of the append function.

# Question No 4.

![[Pasted image 20260912182546.png]]

Every Words in the string needs to be turn into uppercase letter in the string that's what we are trying to do in this function.

In order to do this we are going to use inbuild function of strings named as toUpperCase() method.

![[Pasted image 20260912184036.png]]

# String Compression

![[Pasted image 20260912184558.png]]

The Problem Statement

The goal is to compress a string by replacing consecutive repeating characters with the character followed by its count.

**The Golden Rule shown in the notes:**

- If a character repeats, append its count (e.g., `aaa` becomes `a3`).
- If a character appears **only once**
    
    , do not append the number `1` (e.g., `abc` compressed is still **`abc`**, NOT `a1b1c1`).

Examples from the slide:

- `"aaabbcccdd"` \(\rightarrow \) **`"a3b2c3d2"`**
- `"aaaabbbdd"` \(\rightarrow \) **`"a4b3d2"`**
- `"abc"` \(\rightarrow \) **`"abc"`** _(Adding 1s is marked with an X as incorrect compression)_

---

💡 The Logical Steps to Solve It

To solve this efficiently, we use a single pointer loop combined with a nested look-ahead loop:

1. **Start a Loop:** Loop through the string character by character using an index variable `i`.
2. **Pick a Character:** Grab the character at the current position `ch(i)`.
3. **Initialize Count:** Set a counter variable `count = 1`, assuming you have seen the character at least once.
4. **Count Duplicates (The While Loop):** Peek ahead at the next characters. While the next character is identical to the current one, increment the `count` and move the index `i` forward (`i++`).
5. **Build the Output String:**
    - Append the character to your result.
    - Check the condition: **If `count > 1`**, append the number value of `count` right after it. If `count == 1`, do nothing.
6. **Repeat:** The outer loop continues from where the duplicates ended until the entire string is processed.

---

![[Pasted image 20260912185131.png]]