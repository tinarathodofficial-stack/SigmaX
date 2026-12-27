
# Tiling Problem 

The Tiling Problem is a classic algorithmic challenge typically stated as follows: ==Given a board of size 2 × n and an infinite supply of tiles of size 2 × 1, find the total number of ways to completely cover (tile) the board==. Each 2 × 1 tile can be placed either vertically (as a 2 × 1 shape) or horizontally (as a 1 × 2 shape). [1, 2]

This problem reduces beautifully to a Fibonacci-like recurrence relation because any decision made at the boundary of the board shrinks the remaining area into a smaller version of the exact same problem. [2, 3]

---

## 🧱 Conceptual Diagram & Choices

When filling a 2 × n grid from right to left (or left to right), you only have two mutually exclusive choices to fill the edge: [3, 4]

## Choice 1: Place 1 tile vertically

A single vertical tile covers 1 column completely. This leaves a remaining board of size 2 × (n-1) to be tiled. [2, 3, 5]

```text
       ←—— n columns ——→
      ┌───┬───────────────┐
Row 1 │ V │               │
      ├───┤  2 × (n - 1)  │
Row 2 │ V │               │
      └───┴───────────────┘
        ↑
     1 Column
```

## Choice 2: Place 2 tiles horizontally

If you place a horizontal tile in the top row, you are forced to place another horizontal tile right below it to avoid leaving an unfillable gap. Together, they cover 2 columns completely. This leaves a remaining board of size 2 × (n-2) to be tiled. [2, 3, 4, 5]

```text
       ←——————— n columns ———————→
      ┌───────┬───────────────────┐
Row 1 │ H   H │                   │
      ├───────┤    2 × (n - 2)    │
Row 2 │ H   H │                   │
      └───────┴───────────────────┘
        ↑   ↑
       2 Columns
```

---

## ⚙️ How Recursion Works

Recursion breaks the global problem `Tiling(n)` down into the sum of choices available for the current step. [4, 6]

## 1. The Recurrence Relation

Since the choices are mutually exclusive, the total number of ways to tile a board of width n is the sum of the ways to tile the remaining boards after making Choice 1 and Choice 2: [4, 7]  
$$\text{Tiling}(n) = \text{Tiling}(n-1) + \text{Tiling}(n-2)$$

## 2. The Base Cases

To prevent the recursion from running infinitely, we define stopping rules for the smallest possible boards: [6, 8]

- If n = 1: A 2 × 1 board can only be filled in 1 way (one vertical tile).
- If n = 2: A 2 × 2 board can be filled in 2 ways (either two vertical tiles OR two horizontal tiles stacked). [2]

---

## 🌲 Execution Tree Example (n = 4)

When you call `Tiling(4)`, the computer creates a call stack that branches downward like an upside-down tree until it hits the base cases, then bubbles the values back up. [8]

```text
                     Tiling(4)  [5 ways]
                     /       \
         [3 ways] Tiling(3)   Tiling(2) [2 ways] <--- Base Case reached!
                  /       \
      [2 ways] Tiling(2)   Tiling(1) [1 way]  <--- Base Case reached!
                 |
         Base Case reached!
```

Step-by-step math evaluation:

1. `Tiling(1)` returns `1`.
2. `Tiling(2)` returns `2`.
3. `Tiling(3)` evaluates `Tiling(2) + Tiling(1)` → 2 + 1 = 3.
4. `Tiling(4)` evaluates `Tiling(3) + Tiling(2)` $\rightarrow 3 + 2 = \mathbf{5}$. [2]

---
# Tiling Problem Code
## 💻 Code Implementation

Here is how the logic translates directly into standard Python code:

```python
def total_ways_to_tile(n):
    # Base Cases
    if n == 1:
        return 1
    if n == 2:
        return 2
        
    # Recursive Relationship
    return total_ways_to_tile(n - 1) + total_ways_to_tile(n - 2)
```

⚠️ Note on Efficiency: This naive recursive approach calculates the same subproblems repeatedly (for example, `Tiling(2)` is computed multiple times in the tree above). In production, this is optimized using Memoization (Dynamic Programming) to store results in an array so each subproblem is only solved once. [4, 9]

Would you like to see how to convert this basic recursion into an optimized Dynamic Programming solution to handle large values of n? [7, 9]

##  Approach Two 

```
public static int tilingProblem(int n){
	// Base Case 
	if(n==0 || n==1){
		return 1;
	}
	// Vertical Choice 
	int fnnm1 = tilingProblem(n-1);
	
	// Horizontal Choice
	int fnm2 = tilingProblem(n-2);
	
	int totways = fnm1 + fnm2;
	return totways;
}
```

![[Pasted image 20260930205256.png]]

# Removing duplicates in a string 


# Printing Binary String without consecutive 1's

```
public static void printBinString(int n , int lastPlace , String str){
	if(n==0){
		System.ou.println(str);
	}
	
	printBinString(n-1 , 0 , str+"0");
	if(lastPlace == 0){
		printBinString(n-1 , 1 , str+"1");
	}
}
```

![[Pasted image 20261003210630.png]]