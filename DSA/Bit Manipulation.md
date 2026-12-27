# Introduction to Bit Manipulation

In this class we will learning techniques and algorithms to handle the bit in computers 

Computer uses the binary system unlike we use decimal number system in our normal math's there we have basic 10 digits our number system.

# Binary Number System 

![[Pasted image 20260912185929.png]]

Part 1: Decimal to Binary (Converting 4 to Binary)

To convert a decimal number into binary, you **repeatedly divide the number by 2** and record the remainders.

The Process:

1. **Divide 4 by 2:** \(4 \div 2 = 2\) with a **remainder of 0**.
2. **Divide 2 by 2:** \(2 \div 2 = 1\) with a **remainder of 0**.
3. **Divide 1 by 2:** Since 1 cannot be divided cleanly by 2, it goes \(0\) times with a **remainder of 1**.

Finding the Answer:

Read the remainders from the **bottom to the top** (indicated by the upward arrow in the drawing).

- Bottom remainder: `1`
- Middle remainder: `0`
- Top remainder: `0`

This gives you **`100`**. Therefore, the decimal number **\((4)_{10}\)** is written as **\((100)_2\)** in binary.  
_(The zeros padded at the front on the slide, like `00100`, mean the same thing, just like writing `04` instead of `4`)._

---

💻 Part 2: Binary to Decimal (Converting 100 back to 4)

To convert a binary number back to a decimal number, you use **positional values (powers of 2)** starting from the rightmost digit (index 0).

The Calculation:

Take the binary digits of **`100`** and multiply each by its corresponding power of 2:

\((1x 2^{2})+(0 x 2^{1})+(0 x 2^{0}))

Let's break down the math:

- \(1 x 2^2 = 1 x 4 = 4)
- \(0 x  2^1 = 0 x 2 = 0)
- \(0 x 2^0 = 0 x 1 = 0)

Summing them up: (4 + 0 + 0 = 4).

---

# Bitwise Operators 


![[Pasted image 20260912190750.png]]

- **Binary AND (`&`)**: Compares two numbers bit-by-bit and returns `1` only if **both corresponding bits are 1**.
- **Binary OR (`|`)**: Compares two numbers bit-by-bit and returns `1` if **at least one of the corresponding bits is 1**.
- **Binary XOR (`^`)**: Compares two numbers bit-by-bit and returns `1` only if the **bits are different from each other**.
- **Binary One's Complement (`~`)**: A unary operator that **flips every single bit** of a number (turning `0`s to `1`s and `1`s to `0`s).
- **Binary Left Shift (`<<`)**: Moves all bits of a number to the left by a specified number of positions, effectively **multiplying the number by 2** for each shift.
- **Binary Right Shift (`>>`)**: Moves all bits of a number to the right by a specified number of positions, effectively **dividing the number by 2** (integer division) for each shift.

---

# Binary AND &

![[Pasted image 20260912191050.png]]

This image explains the **Binary AND (`&`)** bitwise operator, showing its core rules and a practical example using the numbers **5** and **6**.

---

📜 1. The Core Rules (Truth Table)

The handwritten notes on the left show how the `&` operator handles individual bits. It acts like a strict gatekeeper—the output is **`1` only if both input bits are `1`**. Otherwise, the result is `0`.

- `0 & 0 = 0`
- `0 & 1 = 0`
- `1 & 0 = 0`
- **`1 & 1 = 1`** _(Highlighted in the box)_

---

🔢 2. The Example: `5 & 6`

The slide sets up a problem to evaluate **`5 & 6`** using their 4-bit binary equivalents:

- **`A = 5`** in binary is **`0101`**
- **`B = 6`** in binary is **`0110`**

Step-by-Step Bitwise Calculation:

To solve this, align the bits vertically and apply the rules column-by-column from right to left:

text

```
  A (5):  0  1  0  1
  B (6):  0  1  1  0
---------------------
  & Result:  0  1  0  0
```

Use code with caution.

- **1st column (Rightmost):** `1 & 0` evaluates to **`0`**
- **2nd column:** `0 & 1` evaluates to **`0`**
- **3rd column:** `1 & 1` evaluates to **`1`** (Both are 1!)
- **4th column (Leftmost):** `0 & 0` evaluates to **`0`**

---

🎯 Final Answer

The binary result of the operation is **`0100`**.

If you convert `0100` back to a regular decimal number, it equals **`4`** (\(1 \times 2^2\)). Therefore, in Java or any other programming language, writing `5 & 6` evaluates exactly to **`4`**.

---
# Binary OR  |

![[Pasted image 20260912191432.png]]

1. The Core Rules (Truth Table)

The handwritten notes on the left show the rules for the `|` operator. It acts like an inclusive gate—the output is **`1` if at least one of the input bits is `1`**. It only results in `0` if both inputs are completely `0`.

- `0 | 0 = 0`
- `0 | 1 = 1`
- `1 | 0 = 1`
    
- `1 | 1 = 1`

---

🔢 2. The Example Calculation: `5 | 6`

The slide solves the operation **`5 | 6`** using their 4-bit binary forms:

- **`A = 5`**, which is written in binary as **`0101`** _(written values on the board omit the leading zero as `101`)_
- **`B = 6`**, which is written in binary as **`0110`** _(written as `110`)_

Step-by-Step Bitwise Calculation:

Aligning the binary bits vertically and applying the OR rules from right to left:

text

```
  A (5):     1  0  1
  B (6):  |  1  1  0
---------------------
  | Result:  1  1  1
```

Use code with caution.

- **1st column (Rightmost):** `1 | 0` evaluates to **`1`**
- **2nd column:** `0 | 1` evaluates to **`1`**
- **3rd column (Leftmost):** `1 | 1` evaluates to **`1`**

---

🎯 Final Answer

The binary result of the operation is **`111`** (or `0111` with the leading padding zero).

Converting `111` back into a standard decimal number:  
\((1x 2^{2})+(1x2^{1})+(1x 2^{0})=4+2+1=7 )

Therefore, executing `5 | 6` in a programming language like Java will evaluate exactly to **`7`**.

---

# Binary XOR

![[Pasted image 20260912191713.png]]

**Binary XOR (`^`)** bitwise operator, detailing its fundamental rules and working through the calculation for **`5 ^ 6`**.

---

📜 1. The Core Rules (Truth Table)

The handwritten notes on the left show the rules for the `^` operator, which stands for **Exclusive OR**. It acts like a difference detector—the output is **`1` only if the input bits are different from each other**. If the inputs are identical, the result is `0`.

- `0 ^ 0 = 0` (Same)
- **`0 ^ 1 = 1`** (Different)
- **`1 ^ 0 = 1`** (Different)
- `1 ^ 1 = 0` (Same)

---

🔢 2. The Example Calculation: `5 ^ 6`

The slide solves the operation **`5 ^ 6`** using their 4-bit binary forms:

- **`A = 5`**, which is written in binary as **`0101`** _(written values on the board omit the leading zero as `101`)_
- **`B = 6`**, which is written in binary as **`0110`** _(written as `110`)_

Step-by-Step Bitwise Calculation:

Aligning the binary bits vertically and applying the XOR rules from right to left:

text

```
  A (5):     1  0  1
  B (6):  ^  1  1  0
---------------------
  ^ Result:  0  1  1
```

Use code with caution.

- **1st column (Rightmost):** `1 ^ 0` are different, so it evaluates to **`1`**
- **2nd column:** `0 ^ 1` are different, so it evaluates to **`1`**
- **3rd column (Leftmost):** `1 ^ 1` are identical, so it evaluates to **`0`**

---

🎯 Final Answer

The binary result of the operation is **`011`** (which is the same as `0011` with padding).

Converting `011` back into a standard decimal number:  
\((0x2^{2})+(1x2^{1})+(1x 2^{0})=0+2+1={3})

As shown on the board, the final decimal value is written as **\((3)_{10}\)**. Therefore, executing `5 ^ 6` in a programming language like Java will evaluate exactly to **`3`**.

---

# Binary 1's Complement 

It works with 1 bit 
![[Pasted image 20260912191928.png]]

![[Pasted image 20260912192145.png]]

**Binary One's Complement (`~`)** operator, also known as the bitwise **NOT** operator. It shows both the simple theoretical rule and the actual way computers handle it under the hood.

---

📜 1. The Core Rules (Bit Flipping)

As shown on the left side of the first image, `~` is a unary operator (it only takes one number) that acts like a toggle switch. **It flips every 0 to 1, and every 1 to 0.**

- `~0 = 1`
- `~1 = 0`

If you only look at 3 bits for the number **5** (`101`):

text

```
  5 in binary:   1  0  1
------------------------
  ~5 result:     0  1  0  -> Which equals (2) in decimal
```

Use code with caution.

**But here is the catch:** In real programming languages like Java, integers don't just use 3 bits. They use 8, 16, or 32 bits, including a special **sign bit**. This is what the second image explains.

---

🧠 2. The Real View: Sign Bits & Memory

In computer memory, the leftmost bit is called the **MSB (Most Significant Bit)** or the **Sign Bit**:

- If the MSB is **`0`**, the number is **positive**.
- If the MSB is **`1`**, the number is **negative**.

Let's follow the teacher's walkthrough on the second board:

Step A: Write 5 using more bits

`5` -> `00000101` _(The leading `0` is the MSB, confirming it's positive)._

Step B: Flip ALL bits using `~5`

Every single zero turns into a one:  
`~5` -> **`11111010`**

Step C: Interpret the result

Because the leading bit (MSB) is now **`1`**, the computer instantly knows this is a **negative number**.

To find out _which_ negative number `11111010` represents, computers use **2's Complement representation**. When you decode `11111010` using 2's complement rules, it turns out to be exactly **`-6`**.

---

⚡ The Golden Shortcut Formula

Instead of manually flipping 32 bits and calculating 2's complements every time, you can use a simple mathematical shortcut written at the bottom of the board:

\(\sim n=-(n+1)\)

- If you want to find `~5`:  
    \(~ 5=-(5+1)=-6)
- If you want to find `~10`:  
    \(~ 10=-(10+1)=-11)
- If you want to find `~(-2)`:  
    \(~ (-2)=-(-2+1)=-(-1)=1)

---

# Binary Left Shift <<

![[Pasted image 20260912193336.png]]

**Binary Left Shift (`<<`)** operator, using the example **`5 << 2`**.

---

📜 1. The Core Concept

The left shift operator takes the bits of a number and **pushes them all to the left** by a specified number of positions.

The syntax is written as **`a << b`**, which means: _"Take the bits of number `a`, and shift them to the left by `b` slots."_

- **Left side bits:** The bits at the very front are pushed out of bounds and discarded.
- **Right side bits:** The brand-new empty spaces created at the end are **always filled with zeros (`0`)**.

---

🔢 2. The Example Calculation: `5 << 2`

Here, we want to shift the number **5** to the left by **2** positions.

Step A: Write 5 in binary

As shown on the right side of the board, `A = 5` is written in binary as **`000101`**.

Step B: Shift everything left by 2 positions

text

```
  Original:      0  0  0  1  0  1
                /  /  /  /  /  /
  Shifted:     0  1  0  1  _  _   (The first two '00' fall off the edge)
  
  Fill blanks: 0  1  0  1  0  0   (The two empty spaces at the end become '00')
```

Use code with caution.

The resulting binary sequence is **`010100`**.

Step C: Convert the result to Decimal

Let's add up the positional values of the `1`s in `010100`:

- \(1 \times 2^4 = 16\)
- \(1 \times 2^2 = 4\)

\(16+4=\mathbf{20}\)

Therefore, executing `5 << 2` evaluates exactly to **`20`**.

---

⚡ The Mathematical Shortcut Formula

Instead of drawing out binary shifting arrows every time, you can use this simple mathematical rule: **Shifting a number left by 1 position multiplies it by 2.**

\(a\ll b=a\times 2^{b}\)

Applying this to our example `5 << 2`:  
\(5x2^{2}=5x 4=20)

- If you do `4 << 1`, it means \(4 x 2^1 = 8).
- If you do `3 << 3`, it means \(3 x 2^3 = 3 x 8 = 24).

---
![[Pasted image 20260912193613.png]]

small derivation to directly arrive at the value 20 
# Binary Right Shift >>

![[Pasted image 20260912194002.png]]

**Binary Right Shift (`>>`)** operator, setting up the calculation for **`6 >> 1`**.

---

📜 1. The Core Concept

The right shift operator takes the bits of a number and **pushes them all to the right** by a specified number of positions.

The syntax is written as **`a >> b`**, which means: _"Take the bits of number `a`, and slide them to the right by `b` slots."_

- **Right side bits:** The bits at the very end fall off the edge and are permanently discarded.
- **Left side bits:** The new empty slots created at the front are filled. For positive numbers, they are filled with **zeros (`0`)**.

---

🔢 2. The Example Setup: `6 >> 1`

The slide focuses on shifting the number **6** to the right by **1** position (the old text `6 << 1` is crossed out).

Step A: Write 6 in binary

As shown on the right side, `A = 6` is represented in binary as **`000110`**.

Step B: Shift everything right by 1 position

Let's slide all the digits one slot to the right:

text

```
  Original:      0  0  0  1  1  0
                  \  \  \  \  \  \
  Shifted:        _  0  0  0  1  1   (The rightmost '0' falls off the edge)
  
  Fill blank:     0  0  0  0  1  1   (The empty space at the front is filled with 0)
```

Use code with caution.

The resulting binary sequence is **`000011`**.

Step C: Convert the result to Decimal

Let's look at the remaining values of the `1`s in `000011`:

- \(1 \times 2^1 = 2\)
- \(1 \times 2^0 = 1\)

\(2+1=\mathbf{3}\)

Therefore, executing `6 >> 1` evaluates exactly to **`3`**.

---

⚡ The Mathematical Shortcut Formula

Just like left shifting multiplies, **shifting a number right by 1 position performs integer division by 2** (discarding any fractions).

\(a\gg b=\frac{a}{2^{b}}\)

Applying this to our example `6 >> 1`:  
\(\frac{6}{2^{1}}=\frac{6}{2}=\mathbf{3}\)

- If you do `20 >> 2`, it means \({20}/{2^2} = \frac{20}/{4} = 5).
- If you do `5 >> 1`, it means ({5}{/2^1} = 2.5 ->2) (removes the decimal remainder).

---

![[Pasted image 20260912194332.png]]

An formula 

# Check if Odd or Even

![[Pasted image 20260915191534.png]]

1. Looking in this you can notice an simple pattern that for even numbers the LSB is 0 and for odd numbers MSB is 1 .
2. Second thing that we need to think of about is what operator and number we should use in order to find the value of LSB bit.

## Code

![[Pasted image 20260915192702.png]]

# Get ith Bit 

1. Get \(i^{\text{th}}\) Bit

This operation lets you check whether the bit at position `i` is a `0` or a `1`.

- **The Method:** Perform a **Bitwise AND (`&`)** between the number and a bitmask shifted left by `i`.
- **The Logic:** Shifting `1 << i` creates a mask where _only_ the \(i^th) position is `1` and all other slots are `0`. When you apply `&`, every other bit in your number turns to `0`. If the resulting number is not zero, the \(i^{\text{th}}\) bit was `1`.
    
- **Formula / Expression:**
    
    java
    
    ```
    (n & (1 << i)) != 0
    ```

![[Pasted image 20260915193022.png]]


Operations that can be performed on the bits . How can we find the bit on the ith position for example .

## Code to find the bit at i^th position  

![[Pasted image 20260915193640.png]]

# Set ith bit 

2. Set \(i^{\text{th}}\) Bit

This operation forces the bit at position `i` to become a **`1`**, regardless of whether it was a `0` or a `1` originally.

- **The Method:** Perform a **Bitwise OR (`|`)** between the number and a bitmask shifted left by `i`.
- **The Logic:** The mask `1 << i` has a `1` at the desired position. Since any bit combined with `1` using the `|` operator forces a `1`, the target bit turns on while all other bits stay exactly as they were (because `anyBit | 0` remains `anyBit`).
- **Formula / Expression:**
    
    java
    
    ```
    n | (1 << i)
    ```
## Code 

![[Pasted image 20260915194244.png]]


# Clear ith bit 

3. Clear \(i^{\text{th}}\) Bit

This operation forces the bit at position `i` to become a **`0`**, regardless of its original state.

- **The Method:**
    
    Perform a **Bitwise AND (`&`)** between the number and the **inverted (NOT)** bitmask.
- **The Logic:** First, you take `1 << i`. Then, you flip it using the bitwise NOT operator (`~`). This creates an inverted mask containing a `0` at your target position and `1`s everywhere else. When you apply `&` to your number, the target position hits `0` and instantly clears out, while the other bits remain untouched.
- **Formula / Expression:**
    
    java
    
    ```
    n & ~(1 << i)
    ```

## Example 

To **clear the \(i^{th}\) bit** of a number means to ==force the bit at position i to become **0**, no matter whether it was originally 0 or 1, while leaving all other bits completely unchanged==.

In Java, this is done using two bitwise operators:

1. **Left Shift (`<<`)**: Used to create a bitmask at the correct position.
    
2. **Bitwise NOT (`~`)**: Used to invert the mask.
3. **Bitwise AND (`&`)**: Used to clear the target bit.

---

The Strategy: "Create and Invert a Mask"

Suppose we want to clear the \(2^{nd}\) bit (using 0-based indexing from right to left) of the number **13**.

1. **Start with the number 13:**  
    In binary: `1101`
2. **Create a mask by shifting 1 to the left by i positions (`1 << i`):**  
    `1 << 2` results in `0100`
3. **Invert the mask using NOT (`~`):**  
    `~0100` turns into `1011` (Notice that every bit is 1 except the target position).
4. **Perform a bitwise AND (`&`) between the original number and the inverted mask:**
    
    text
    
    ```
      1101  (Original number: 13)
    & 1011  (Inverted mask)
    -------
      1001  (Result: 9)
    ```

## Code to clear ith bit 

![[Pasted image 20260915194641.png]]

# Update ith bit 

![[Pasted image 20260915194714.png]]

## 1 method to do so 

![[Pasted image 20260915194830.png]]

## 2 method to do so (doubt)

![[Pasted image 20260915195302.png]]

# Clear last i bits 

The Core Logic: How the Bitmask is Created

Step 1: Start with all 1s (`~0`)

In computer memory, the number `0` is written as all zeros (`00000000`). If you invert it using the bitwise NOT operator (`~0`), you get a sequence of **all ones**. In decimal, this is equivalent to `-1`.

- **`~0` in binary:** `11111111`

Step 2: Shift Left by \(i\) positions (`(~0) << i`)

When you left-shift this sequence of ones by \(i\) positions, the ones move to the left, and **exactly \(i\) empty zeros fill in at the rightmost end**.  
Let's use the example from the board where **`i = 2`**:

- **`(~0) << 2` in binary:** `11111100` _(Notice the two trailing zeros!)_

This sequence (`11111100`) is our perfect **Bitmask**. The `1`s preserve the original left bits, and the `0`s wipe out the target right bits.

---

🔢 Walkthrough of the Board Example: `n = 15`, `i = 2`

Let's execute the operation step-by-step using the values provided in the image:

1. Convert `n` to Binary

The number `15` in binary is represented as four ones:

- **`n` (15):** `1111`

2. Create the Bitmask (`(~0) << 2`)

As derived above, shifting all ones left by 2 gives:

- **Bitmask:** `11111100` (or simply `1100` matching our 4-bit space)

3. Perform Bitwise AND (`&`)

Align the bits vertically and apply the AND operator (`&`). Remember, anything ANDed with `0` becomes `0`, and anything ANDed with `1` stays the same:

text

```
  n (15):      1  1  1  1
  Bitmask:   & 1  1  0  0
--------------------------
  Result:      1  1  0  0
```

Use code with caution.

- **Index 0 (Rightmost):** `1 & 0 = 0` _(Cleared!)_
- **Index 1:** `1 & 0 = 0` _(Cleared!)_
- **Index 2:** `1 & 1 = 1` _(Preserved)_
- **Index 3:** `1 & 1 = 1` _(Preserved)_

**Final Binary Result:** **`1100`** (which is `12` in decimal).

---

![[Pasted image 20260915195642.png]]

To clear the i bits from last we will be performing AND operation with either -1 or ~0 
cause -1 = 11111111 all once 
## Code 

![[Pasted image 20260915195920.png]]

# Clear Range of bits 

 ![[Pasted image 20260915200042.png]]

To **clear a range of bits** from index \(i\) to \(j\) inclusive, you must change those specific bit positions to `0` while keeping all other bits exactly the same.

Here is the step-by-step example using **\(n = 100111010011_2\)**, **\(i = 2\)**, and **\(j = 7\)**.

---

Step 1: Map the Bit Positions

Binary numbers are 0-indexed from right to left (Least Significant Bit to Most Significant Bit):

text

```
Bit:      1   0   0   1   1   1   0   1   0   0   1   1
Position: 11  10  9   8   7   6   5   4   3   2   1   0
                          ^===================^
                            Range to clear (7 to 2)
```

Use code with caution.

Step 2: Create the Bitmask

To clear the bits from position 2 to 7, you need a **mask** that contains `0`s in the target range and `1`s everywhere else: `111100000011`.

This mask is typically constructed in two halves using bit manipulation rules:

- **Left Half (A):** Shifts all `1`s past index \(j\).  
    \(\text{A}=(\sim 0)\ll (j+1)\implies (\sim 0)\ll 8=111100000000_{2}\)
- **Right Half (B):** Keeps `1`s before index \(i\).  
    \(\text{B}=(1\ll i)-1\implies (1\ll 2)-1=000000000011_{2}\)
- **Combine (A | B):**  
    \(\text{Mask}=111100000000_{2}\mid 000000000011_{2}=111100000011_{2}\)

Step 3: Apply Bitwise AND

Perform a bitwise `AND` operation between the original number \(n\) and your generated `mask`:

text

```
  n:     1  0  0  1  1  1  0  1  0  0  1  1
& mask:  1  1  1  1  0  0  0  0  0  0  1  1
-------------------------------------------
Result:  1  0  0  1  0  0  0  0  0  0  1  1
```
## Code 

![[Pasted image 20260917192409.png]]

# Check if the number is a Power of 2 or not 

![[Pasted image 20260917193022.png]]

Here we specify whether any number is 2 's power or not.

![[Pasted image 20260917193500.png]]

A number is a **power of 2** if it can be written as **\(2^{x}\)**, where \(x\) is a non-negative integer (\(0, 1, 2, 3, \dots\)).

In everyday math, these are numbers like **1** (\(2^{0}\)), **2** (\(2^{1}\)), **4** (\(2^{2}\)), **8** (\(2^{3}\)), **16** (\(2^{4}\)), and so on. In binary representation, a power of 2 always contains **exactly one `1` bit** followed entirely by `0`s (e.g., \(4 = 100_2\), \(8 = 1000_2\)).

---

The Property of `n & (n - 1)`

The expression `n & (n - 1)` uses a bitwise AND operator. Its universal rule is: **It always clears (turns into `0`) the lowest set bit (the rightmost `1`) of the number `n`.**

When you subtract `1` from any binary number `n`:

- The rightmost `1` bit turns into `0`.
- All the `0` bits to the right of that `1` turn into `1`s.
- All bits to the left remain completely unchanged.

When you perform a bitwise `AND` (`&`) between `n` and `n - 1`, the mismatched rightmost bits completely cancel each other out to `0`.

---

How it Identifies Powers of 2

Because a power of 2 has **exactly one `1` bit** in its binary form, clearing that single `1` bit will instantly turn the entire number into **`0`**.

- If `n & (n - 1) == 0` (and \(n > 0\)), the number **is a power of 2**.
- If `n & (n - 1) != 0`, the number has more than one `1` bit, meaning it **is not a power of 2**.

---

Step-by-Step Examples

Case 1: Checking a Power of 2 (\(n = 8\))

- \(8\) in binary is `1000`
- \(7\) (\(n - 1\)) in binary is `0111`

text

```
  8:  1 0 0 0
& 7:  0 1 1 1
-------------
      0 0 0 0  --> Since the result is 0, 8 is a power of 2.
```

Case 2: Checking a Non-Power of 2 (\(n = 6\))

- \(6\) in binary is `110` (Notice it has two `1` bits)
- \(5\) (\(n - 1\)) in binary is `101`

text

```
  6:  1 1 0
& 5:  1 0 1
-------------
      1 0 0  --> The result is 4 (not 0), so 6 is NOT a power of 2.
```

## Code 

![[Pasted image 20260917193830.png]]

# Count Set bits in a number 

![[Pasted image 20260917194207.png]]

This code uses a **"shift and check" approach** to count the set bits. Instead of skipping directly to the next `1` like the previous trick, this method inspects **every single bit** one by one from right to left by shifting the number over.

Here are the two core operations used in this logic:

- **`n & 1` (Check rightmost bit):** Doing a bitwise `AND` with `1` isolates the very last bit on the right (Least Significant Bit or LSB). If the last bit is `1`, `n & 1` evaluates to `1` (not zero), so `count++` triggers. If it's `0`, the result is `0`, and it's ignored.
- **`n = n >> 1` (Shift right):** This shifts all bits one position to the right, discarding the last bit you just checked and bringing the next bit into focus.

---

Step-by-Step Example using \(n = 13\)

In binary, **13** is **`1101`**. Let's trace how the code processes this value inside the `while` loop:

**Iteration 1**

- **Current `n`:** `1101` (13)
- **Check (`n & 1`):** `1101 & 0001` = `1`. Since it is not `0`, the rightmost bit is a `1`.
- **Action:** `count` becomes **1**.
- **Shift (`n >> 1`):** Shifting `1101` right by 1 drops the last bit, leaving **`110`** (6).

**Iteration 2**

- **Current `n`:** `110` (6)
- **Check (`n & 1`):** `110 & 001` = `0`. Since it is `0`, the rightmost bit is a `0`.
- **Action:** `count` stays at **1**.
- **Shift (`n >> 1`):** Shifting `110` right by 1 leaves **`11`** (3).

**Iteration 3**

- **Current `n`:** `11` (3)
- **Check (`n & 1`):** `11 & 01` = `1`. The rightmost bit is a `1`.
- **Action:** `count` becomes **2**.
- **Shift (`n >> 1`):** Shifting `11` right by 1 leaves **`1`** (1).

**Iteration 4**

- **Current `n`:** `1` (1)
- **Check (`n & 1`):** `1 & 1` = `1`. The rightmost bit is a `1`.
- **Action:** `count` becomes **3**.
- **Shift (`n >> 1`):** Shifting `1` right by 1 leaves **`0`** (0).

**Loop Ends**

- The condition `while(n > 0)` fails because `n` is now `0`.
- **Final Return Value:** `3`.

---
## Code 

![[Pasted image 20260917194914.png]]


### Alternative Approach 

To **count set bits** in a number means to find out **how many `1`s** are present in its binary representation. For example, the number 5 is `101` in binary, so it has **2 set bits**.

We can use the `n & (n - 1)` trick we just learned to do this very quickly. Since `n & (n - 1)` removes exactly one `1` bit every time you run it, we can simply repeat it in a loop and count how many times it takes to turn the number into `0`.

---

Step-by-Step Algorithm

1. **Start with a counter** set to `0`.
2. **Check if the number `n` is greater than `0`**. If it is, move to step 3. If it is `0`, you are done.
3. **Apply the trick:** Update `n` to be `n & (n - 1)`. This removes the rightmost `1`.
4. **Increase your counter** by `1` because you just removed a `1` bit.
5. **Repeat** steps 2–4 until `n` becomes `0`.

---

Example: Count Set Bits in \(n = 13\)

In binary, **13** is written as **`1101`** (it has three `1`s, so our target answer is 3). Let's watch the loop run:

**Iteration 1**

- Current `n` = 13 (`1101`)
- Compute `n & (n - 1)` \(\rightarrow \) `13 & 12` (`1101 & 1100`) = `1100` (which is 12)
- _The rightmost `1` is gone!_
- **Counter increases to: 1**

**Iteration 2**

- Current `n` = 12 (`1100`)
- Compute `n & (n - 1)` \(\rightarrow \) `12 & 11` (`1100 & 1011`) = `1000` (which is 8)
- _The next `1` is gone!_
- **Counter increases to: 2**

**Iteration 3**

- Current `n` = 8 (`1000`)
- Compute `n & (n - 1)` \(\rightarrow \) `8 & 7` (`1000 & 0111`) = `0000` (which is 0)
- _The last `1` is gone!_
- **Counter increases to: 3**

**Finish**

- Since `n` is now `0`, the loop stops.
- **Final Answer:** 3 set bits.

# Fast Exponentiation



