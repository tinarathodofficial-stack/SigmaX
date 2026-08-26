# Type of Operator 

![[Pasted image 20260822161751.png]]

To write any expression in java we use operators 

![[Pasted image 20260822162237.png]]

So in this example a and b are operands on which the operations is getting performed 
whereas + symbol is denoting the addition of two numbers.

![[Pasted image 20260822162327.png|353]]
So  ,this are the all possible types of operators that we have in java and we'll be exploring all of this one by one.

# Arithmetic Operators 

![[Pasted image 20260822162510.png|429]]

👥1. Binary Operators

"Bi" means two. These operators **require exactly two operands** (numbers or variables) to perform a calculation. They sit directly between the two values.

- **`+` (Addition):** Adds two values together (e.g., `5 + 3`).
- **`-` (Subtraction):** Subtracts the second value from the first (e.g., `5 - 3`).
- **`*` (Multiplication):** Multiplies two values (e.g., `5 * 3`).
- **`/` (Division):** Divides the first value by the second (e.g., `6 / 2`).
- **`%` (Modulo / Remainder):** Divides the first value by the second and returns **only the leftover remainder** (e.g., `5 % 2` leaves a remainder of `1`).
---
👤 2. Unary Operators

"Uni" means one. These operators **require only one operand** to do their job. They are used to quickly change a single variable's value by 1.

- **`++` (Increment):** Increases the value of the variable by exactly 1.
- **`--` (Decrement):** Decreases the value of the variable by exactly 1.

---
Summary Table of Arithmetic Operators

| Category   | Operator | Name           | Example Code      | Result / Explanation                                                                                                                                      |
| ---------- | -------- | -------------- | ----------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Binary** | `+`      | Addition       | `10 + 5`          | `15`                                                                                                                                                      |
| **Binary** | `-`      | Subtraction    | `10 - 5`          | `5`                                                                                                                                                       |
| **Binary** | `*`      | Multiplication | `10 * 5`          | `50`                                                                                                                                                      |
| **Binary** | `/`      | Division       | `10 / 4`          | `2` _(only using integers)In Java, if you divide an integer (whole number) by another integer, Java strictly forces the result to be an integer as well._ |
| **Binary** | `%`      | Modulo         | `10 % 3`          | `1` _(because 3 goes into 10 three times, remainder 1)_                                                                                                   |
| **Unary**  | `++`     | Increment      | `int x = 5; x++;` | `x` becomes `6`                                                                                                                                           |
| **Unary**  | `--`     | Decrement      | `int x = 5; x--;` | `x` becomes `4`                                                                                                                                           |
# Unary Operators 

**Unary operators** are symbols that perform an operation on exactly **one** variable or value.

They can increase, decrease, negate, or invert a value.

🛠️ Common Types of Unary Operators

- **`++` (Increment):** Adds 1 to the value.
- **`--` (Decrement):** Subtracts 1 from the value.
- **`-` (Unary Minus):** Converts a positive number to negative.
- **`!` (Logical NOT):** Inverts a boolean value (true becomes false).

#### ⏳ Pre vs. Post (The Timing Difference)

The placement of `++` or `--` determines **when** the math happens.

1. Pre-Increment (`++x`) and Pre-Decrement (`--x`)

- **The Rule:** Change first, use later.
- Java updates the value **before** using it in the sentence.

2. Post-Increment (`x++`) and Post-Decrement (`x--`)

- **The Rule:** Use first, change later.
- Java uses the current value **first**, then updates it after.

---

![[Pasted image 20260822163443.png]]

The only difference in pre and post  increment and decrement is that :

1. Pre 
	In case of pre the value is first changed and then used. 
2. Post 
	In case of post the value is first used and then the value is changed. 


# Relational Operators 

![[Pasted image 20260822163930.png|232]]

**Relational operators** are symbols used to compare two values or variables.

Every relational comparison answers a true-or-false question. The final output of any relational expression is always a **`boolean` value (`true` or `false`)**.

---
#### Detailed Explanation of Each Operator

- **`==` (Equal to):** Checks if the left value is exactly equal to the right value.
- **`!=` (Not equal to):** Checks if the left value is different from the right value.
- **`>` (Greater than):** Checks if the left value is strictly larger than the right value.
- **`<` (Less than):** Checks if the left value is strictly smaller than the right value.
- **`>=` (Greater than or equal to):** Checks if the left value is larger than or exactly equal to the right value.
- **`<=` (Less than or equal to):** Checks if the left value is smaller than or exactly equal to the right value.

---
Summary Table of Relational Operators

Assume we have two variables for these examples: **`int a = 10;`** and **`int b = 20;`**.

|Symbol|Name|What it asks|Example|Output|
|---|---|---|---|---|
|**`==`**|Equal to|Is `a` equal to `b`?|`a == b`|`false`|
|**`!=`**|Not equal to|Is `a` different from `b`?|`a != b`|`true`|
|**`>`**|Greater than|Is `a` strictly bigger than `b`?|`a > b`|`false`|
|**`<`**|Less than|Is `a` strictly smaller than `b`?|`a < b`|`true`|
|**`>=`**|Greater than or equal to|Is `a` bigger than or equal to `b`?|`a >= 10`|`true`|
|**`<=`**|Less than or equal to|Is `a` smaller than or equal to `b`?|`a <= b`|`true`|

---
#### Common Mistake to Avoid

Do not confuse **`=`** with **`==`**.

- A single equals sign (`=`) is the **assignment operator**. It copies a value into a variable (e.g., `x = 5;`).
- A double equals sign (`==`) is the **comparison operator**. It tests if two values match (e.g., `x == 5`).

Would you like to see how these relational operators are used inside **`if-else` condition blocks**, or do you want to move on to **logical operators** (like AND, OR)?


# Logical Operators 

**Logical operators** are used to combine multiple true-or-false conditions together, or to flip a condition's meaning. Like relational operators, the final output of a logical expression is always a **`boolean` value (`true` or `false`)**.
![[Screenshot 2026-08-22 164409.png|209]]
---
#### Detailed Explanation of Each Operator

- **`&&` (Logical AND):** Strict operator. It returns `true` **only if both conditions are true** at the same time. If even one part is false, the whole thing fails.
- **`||` (Logical OR):** Lenient operator. It returns `true` if **at least one of the conditions is true**. It only returns `false` if everything is false.
- **`!` (Logical NOT):** The flipper. It reverses the boolean value. It turns `true` into `false`, and `false` into `true`.

---
#### Summary Table of Logical Operators

|Symbol|Name|Real-World Rule|Example Code|Output / Explanation|
|---|---|---|---|---|
|**`&&`**|Logical AND|Both must be true|`(5 > 3) && (2 < 4)`|**`true`** (because both statements are true)|
|**`&&`**|Logical AND|Both must be true|`(5 > 3) && (2 > 4)`|**`false`** (the second statement is false)|
|**`||`**|Logical OR|At least one must be true|
|**`||`**|Logical OR|At least one must be true|
|**`!`**|Logical NOT|Reverse the outcome|`!(5 > 3)`|**`false`** (since `5 > 3` is true, the `!` flips it)|

---

#### ⚡ Technical Trick: "Short-Circuit Evaluation"

Java optimizes your code by stopping early if it already knows the final answer:

- For **`&&`**, if the first condition is `false`, Java won't even check the second condition (because the whole thing is already guaranteed to be false).
- For **`||`**, if the first condition is `true`, Java skips checking the second condition (because the result is already guaranteed to be true).


# Assignment Operator

**Assignment operators** are used to store or update values in a variable.

The most basic one is `=`, but Java also provides compound assignment operators (`+=`, `-=`, etc.) which combine a math operation and an assignment into a **single, shorter step**.

---
#### Detailed Explanation of Each Operator

- **`=` (Simple Assignment):** Copies the value from the right side and stores it inside the variable on the left side.
- **`+=` (Add and Assign):** Takes the current value of the variable, adds the right-side value to it, and stores the new total back in the variable.
- **`-=` (Subtract and Assign):** Takes the current value, subtracts the right-side value from it, and updates the variable.
- **`*=` (Multiply and Assign):** Multiplies the current value by the right-side value and updates the variable.
- **`/=` (Divide and Assign):** Divides the current value by the right-side value and updates the variable.

---
#### Summary Table of Assignment Operators

Assume we start fresh with **`int x = 10;`** before executing each row below.

|Symbol|Name|Shorthand Code|What it actually means|Final Value of `x`|
|---|---|---|---|---|
|**`=`**|Simple Assignment|`x = 5;`|Put 5 directly into `x`|`5`|
|**`+=`**|Add and Assign|`x += 5;`|`x = x + 5;` (10 + 5)|`15`|
|**`-=`**|Subtract and Assign|`x -= 3;`|`x = x - 3;` (10 - 3)|`7`|
|**`*=`**|Multiply and Assign|`x *= 2;`|`x = x * 2;` (10 * 2)|`20`|
|**`/=`**|Divide and Assign|`x /= 2;`|`x = x / 2;` (10 / 2)|`5`|

---
#### Why use compound operators?

- **Cleaner Code:** It saves you from typing the variable name twice (`x += 5` instead of `x = x + 5`).
- **Automatic Casting:** Compound operators have a hidden superpower—they automatically perform type casting for you if the data types don't match.

# Check if the number is prime or not

Number that is divisible only by itself and 1 are called prime numbers .

The important property of prime number is 


