# Introduction to 2D Arrays

![[Pasted image 20260907191050.png]]

A **2D array** (Two-Dimensional array) is simply ==a **grid of values organized into rows and columns**, exactly like a table, a spreadsheet, or a checkerboard==.

While a regular (1D) array is just a single list of items in a straight line, a 2D array is a **list of lists**.

---

A Real-World Example

Imagine a classroom with **3 rows** of desks, and each row has **4 desks**. If you want to keep track of the students sitting at each desk, you can map them out using a 2D array:

---

How do you find an item? (Indexing)

To pinpoint any item in a 2D array, you need **two addresses**: a **Row number** and a **Column number**. Just like in normal programming, counting always starts at **0**.

- Syntax: `array[row][column]`
- To find **Vikas** from the table above, you look at Row 1, Column 2 → `classroom[1][2]`
- To find **Amit**, you look at Row 0, Column 0 → `classroom[0][0]`

---

Why do we use them?

2D arrays are perfect for representing anything that naturally looks like a grid:

- 🎮 **Game boards:** Chess, Tic-Tac-Toe, or Sudoku.
- 🖼️ **Digital Images:** An image is just a grid of pixels where each cell contains a color value.
- 🗺️ **Maps:** Coordinates on a map (Latitude and Longitude, or X and Y grids).

---
# Real Life Example

1. Simple Student Example (2D Array)

Imagine you want to store the test scores of **3 students** across **3 subjects** (Maths, Science, English). A 2D array creates a perfect scorecard grid:

||Maths (Col 0)|Science (Col 1)|English (Col 2)|
|--- |--- |---|---|
|**Student 0**|85|90|88|
|**Student 1**|72|80|75|
|**Student 2**|95|92|98|

In code, this grid looks like a list of lists:

text

```
scores = [,  // Student 0's scores,  // Student 1's scores
    [95, 92, 98]   // Student 2's scores
]
```

Use code with caution.

If you want to find **Student 1's Science score**, you look at Row 1, Column 1: `scores[1][1]`, which gives you **80**.

---

2. 3D Pictures Example (3D Array)

A **3D Array** adds a third dimension: **depth**. Think of it like a stack of multiple 2D grids layered on top of each other, resembling a cube.

Digital color images (pictures) are the absolute best way to visualize a 3D array. Every digital image is made up of a grid of tiny dots called pixels. To display full color, each single pixel needs **3 separate color layers**: **R**ed, **G**reen, and **B**lue (RGB).

To store a color picture, a computer uses a 3D array structured like this: `[Row][Column][Color Layer]`

text

```
               --- Layer 2: BLUE  [ ][ ][ ]
              --- Layer 1: GREEN [ ][ ][ ]
             --- Layer 0: RED   [ ][ ][ ]
             
             [ Pixel (0,0) ] [ Pixel (0,1) ]
             [ Pixel (1,0) ] [ Pixel (1,1) ]
```

Use code with caution.

- **Dimension 1 (Row):** The height of the picture.
- **Dimension 2 (Column):** The width of the picture.
- **Dimension 3 (Depth / Layer):** The exact color channel (0 for Red, 1 for Green, 2 for Blue).

If the computer wants to know how much **Green** is inside the pixel at the very top-left corner of the picture, it looks at `picture[0][0][1]`.

---
# Representation of 2D Arrays

![[Pasted image 20260907191623.png]]

Every cell has the unique combination of rows and columns .

n x m  = n means numbers of rows 
        m  means numbers of columns 

# Creation of 2D Arrays

In **Java**, ==a **2D array** is treated as an **array of arrays**==. Instead of a single continuous block of grid memory, Java allocates a single master array where each element points to another independent array (representing the rows).

To create and use a 2D array in Java, you need **two sets of square brackets `[][]`**: the first set represents the **row**, and the second set represents the **column**.

---

🛠️ 1. Declaration and Initialization

There are two primary ways to create a 2D array in Java depending on whether you already know the data beforehand.

Method A: Allocating Memory First (Fixed Size)

Use this when you know the size of the grid but want to insert the data later. By default, integer arrays are filled with `0`.

java

```
// Syntax: DataType[][] arrayName = new DataType[rows][columns];
int[][] matrix = new int[3][4]; // Creates a 3-row, 4-column grid

// Assigning values manually using indices (0-indexed)
matrix[0][0] = 5;   // First row, first column
matrix[1][2] = 12;  // Second row, third column
```

Use code with caution.

Method B: Literal Initialisation (Direct Data)

Use this when you want to define the structure and the values all at once.

java

```
// Creates a 2x3 matrix (2 rows, 3 columns)
int[][] matrix = {
    {10, 20, 30}, // Row 0
    {40, 50, 60}  // Row 1
};
```

Use code with caution.

---

🔍 Visual Memory Layout in Java

When you write `int[][] matrix = {{10, 20, 30}, {40, 50, 60}};`, Java arranges it in memory like this:

text

```
matrix (Ref) ----> [ Row 0 Ref ]  ----> [ 10, 20, 30 ] (Length: 3)
                   [ Row 1 Ref ]  ----> [ 40, 50, 60 ] (Length: 3)
```

Use code with caution.

- Note: Because rows are separate arrays, `matrix.length` gives you the **number of rows** (2), while `matrix[0].length` gives you the **number of columns in that row** (3).

---

💻 Complete Working Code Example

Here is a complete Java program showing how to declare, initialize, and print a 2D array using **nested `for` loops**.

java

```
public class Main {
    public static void main(String[] args) {
        // 1. Creation and literal initialization
        int[][] grid = {
            {1, 2, 3},
            {4, 5, 6},
            {7, 8, 9}
        };

        // 2. Accessing a single element
        // Row index 1, Column index 2 points to the value 6
        System.out.println("Element at row 1, col 2: " + grid[1][2]); 
        System.out.println("---------------------------");

        // 3. Traversal (Printing the whole grid)
        System.out.println("Printing the entire 2D Array:");
        
        // Outer loop goes through each row
        for (int row = 0; row < grid.length; row++) {
            
            // Inner loop goes through each column of the current row
            for (int col = 0; col < grid[row].length; col++) {
                System.out.print(grid[row][col] + " ");
            }
            
            System.out.println(); // Moves to the next line after completing a row
        }
    }
}
```

Use code with caution.

Output:

text

```
Element at row 1, col 2: 6
---------------------------
Printing the entire 2D Array:
1 2 3 
4 5 6 
7 8 9 
```

# 2D Arrays in Memory

In physical computer memory (RAM), storage is strictly **one-dimensional**—it is a single, continuous line of memory addresses. Because memory cannot inherently store a grid, a 2D array must be flattened into a 1D sequence.

---

🧠 How Java Stores 2D Arrays in Memory (Array of Arrays)

Java handles 2D arrays differently than languages like C or C++. In Java, a 2D array is an **object that contains references to other objects (1D arrays)**. This is often called a **ragged array structure**.

If you declare this array in Java:

java

```
int[][] matrix = {
    {10, 20, 30},
    {40, 50, 60}
};
```

Use code with caution.

It is arranged **visually in Java's memory** like this:

text

```
       [Stack]                     [Heap Memory]

  matrix variable               Row Pointer Array
   +----------+                 +----------------+

   |  0x1000  | --------------> | Index 0: 0x2000| ------+
   +----------+                 | Index 1: 0x3000| ----+ |
                                +----------------+     | |

                                                       | |
         +---------------------------------------------+ |

         |                                             |
         v                                             v
  Actual Row 0 Array                            Actual Row 1 Array
  +----+----+----+                              +----+----+----+

  | 10 | 20 | 30 | (at Address 0x2000)          | 40 | 50 | 60 | (at Address 0x3000)
  +----+----+----+                              +----+----+----+
```

Because of this reference architecture, Java rows don't even have to be next to each other in RAM, and they can theoretically be different lengths.

---

🗺️ Row-Major vs. Column-Major Ordering

In languages that store matrices in a **single, contiguous block of memory** (like C, C++, Fortran, or when optimizing raw hardware layout), the compiler must choose a definitive mapping strategy to turn the grid into a single line.

Let's look at this **2x3 Grid**:

text

```
        Col 0   Col 1   Col 2
Row 0  [  10  ,  20  ,  30  ]
Row 1  [  40  ,  50  ,  60  ]
```

Use code with caution.

1. Row-Major Order (Used by C, C++, and Python's NumPy by default)

In Row-Major order, the array is flattened **row by row**. Memory fills up the entire first row before moving to the next row.

- **Linear Memory Layout:** `[ 10, 20, 30, 40, 50, 60 ]`
- **How it looks sequentially:**  
    \(\text{Row\ 0}\rightarrow [10,20,30]\quad \text{then}\quad \text{Row\ 1}\rightarrow [40,50,60]\)

2. Column-Major Order (Used by Fortran, MATLAB, and R)

In Column-Major order, the array is flattened **column by column**. Memory fills up the entire first column before moving to the next one.

- **Linear Memory Layout:** `[ 10, 40, 20, 50, 30, 60 ]`
- **How it looks sequentially:**  
    \(\text{Col\ 0}\rightarrow [10,40]\quad \text{then}\quad \text{Col\ 1}\rightarrow [20,50]\quad \text{then}\quad \text{Col\ 2}\rightarrow [30,60]\)

---

⚡ Why Does This Matter? (Performance & Cache)

When a CPU fetches a value from RAM, it doesn't just grab one single integer. It fetches a whole chunk of nearby data into a super-fast storage space called the **CPU Cache Line**.

- If you write a loop that accesses data in **Row-Major order** in a language like C, you read data sequentially from left to right. This results in **cache hits** (very fast performance).
- If you loop through columns instead of rows in a row-major setup, the CPU has to keep jumping far ahead in memory, causing **cache misses** (slowing down your code drastically).
# Spiral Matrix 

The **Spiral Matrix problem** is a popular algorithmic challenge. It tests your ability to navigate a 2D array using precise boundary tracking.

---

📋 The Problem Statement

Given a 2D matrix of dimensions **N ×M (where M is the number of rows and N is the number of columns), you need to return all elements of the matrix in **spiral order**.

Imagine you are standing at the top-left corner of the grid. You must walk along the outermost perimeter clockwise. Once you finish a loop, you step inward and continue the clockwise spiral until you have visited every single number exactly once.

The movement loop follows a fixed order:

1. **Move Right** across the top row.
2. **Move Down** along the rightmost column.
3. **Move Left** across the bottom row.
4. **Move Up** along the leftmost column.
5. **Repeat** the steps inward.

---

🧩 Visual Example

Let's look at a **3x3 matrix**:

text

```
  [ 1, 2, 3 ],
  [ 4, 5, 6 ],
  [ 7, 8, 9 ]
```

Use code with caution.

The Spiral Walkthrough

1. **Top Row (Right):** You start at `(0,0)` and move right until the end of the row.
    - Elements visited: **`1, 2, 3`**
2. **Right Column (Down):** You turn 90 degrees down and move to the bottom. (Note: `3` is already visited).
    - Elements visited: **`6, 9`**
3. **Bottom Row (Left):** You turn left and move all the way to the left side. (Note: `9` is already visited).
    - Elements visited: **`8, 7`**
4. **Left Column (Up):** You turn up and move until you hit a visited wall. (Note: `7` and `1` are already visited).
    - Elements visited: **`4`**
5. **Inner Matrix:** You turn right into the center space that hasn't been touched.
    - Elements visited: **`5`**

**Final Spiral Order Output:** `[1, 2, 3, 6, 9, 8, 7, 4, 5]`

---

⚙️ How to Solve it (The 4-Pointer Strategy)

To write a clean solution for this problem, you need to maintain **four boundary pointers** that shrink inward as elements are read:

- `top` (starts at row index `0`)
- `bottom` (starts at the last row index `M-1`)
- `left` (starts at column index `0`)
- `right` (starts at the last column index `N-1`)

text

```
        left               right
         v                   v
top --> [ 1 ]  [ 2 ]  [ 3 ]  [ 4 ]
        [ 5 ]  [ 6 ]  [ 7 ]  [ 8 ]
bot --> [ 9 ]  [ 10]  [ 11]  [ 12]
```

Use code with caution.

The Algorithm Loop:

- **Step 1:** Traverse from `left` to `right` along the `top` row. Then, increment `top++` (the top row is now out of play).
- **Step 2:** Traverse from `top` to `bottom` along the `right` column. Then, decrement `right--`.
- **Step 3:** Traverse from `right` to `left` along the `bottom` row. Then, decrement `bottom--`.
- **Step 4:** Traverse from `bottom` to `top` along the `left` column. Then, increment `left++`.
- Keep doing this inside a `while (left <= right && top <= bottom)` loop.

---

# Diagonal Sum 

A **diagonal matrix** is ==a square grid of numbers where **only the diagonal line running from the top-left to the bottom-right has actual numbers**, while **all other spaces are zero**==.

Think of it like a strict cross-section layout: everything off the main line is empty space.

---

🔍 What Makes a Matrix "Diagonal"?

For a matrix to qualify as a diagonal matrix, it must follow two simple rules:

1. It must be **square** (the number of rows must equal the number of columns, like 3x3 or 4x4).
2. Any element that is **not** on the main diagonal **must be 0**.

_Note: The numbers on the diagonal can be anything, and they can even be zero too!_

---

🧩 Visual Examples

Here is a **3x3 diagonal matrix**:

text

```
[ 5   0   0 ]
[ 0   9   0 ]
[ 0   0  -2 ]
```

Use code with caution.

_The main diagonal values here are **5, 9, and -2**. Notice how every other slot is a strict `0`._

Non-Examples (What it is NOT)

- This is **NOT** a diagonal matrix because it is not square (2 rows, 3 columns):
    
    text
    
    ```
    [ 4  0  0 ]
    [ 0  1  0 ]
    ```
    
    Use code with caution.
    
- This is **NOT** a diagonal matrix because a number leaked outside the diagonal line:
    
    text
    
    ```
    [ 3  0  0 ]
    [ 0  7  2 ]  <-- That '2' breaks the rule!
    [ 0  0  1 ]
    ```
    
    Use code with caution.
    

---

💻 The Java Perspective

In Java coding, the main diagonal consists of elements where the **row index matches the column index exactly** (`row == col`).

For example, in a 3x3 array:

- `matrix[0][0]` (Row 0, Col 0) \(\rightarrow \) **Diagonal**
- `matrix[1][1]` (Row 1, Col 1) \(\rightarrow \) **Diagonal**
- `matrix[2][2]` (Row 2, Col 2) \(\rightarrow \) **Diagonal**

Here is how you can write a simple Java method to check if a 2D array is a valid diagonal matrix:

java

```
public static boolean isDiagonalMatrix(int[][] matrix) {
    int n = matrix.length;
    
    for (int row = 0; row < n; row++) {
        for (int col = 0; col < matrix[row].length; col++) {
            
            // Rule: If it's NOT on the diagonal, it MUST be 0
            if (row != col && matrix[row][col] != 0) {
                return false; // Found a non-zero number outside the diagonal!
            }
        }
    }
    return true;
}
```

Use code with caution.

---
**CODE**  

```

```

# Search in Sorted Matrix

![[Pasted image 20260909191051.png]]

the specialty of this matrices is that it is sorted column wise and row wise also. 

Let's try out different approaches very first is 
## Brute Force O(n^2)
Brute force says that  traverse all the elements of the matrix to find the element . So we'll travers each and every element and reach to the element we are trying to find.
## Row Wise O(n log n)
This approach asked us to take the benefits of row wise sorted elements 

![[Pasted image 20260909191653.png]]
## Staircase Search 
This type of searching is sometime called as stair-case searching also.

![[Pasted image 20260909192118.png]]

# Search in Sorted Matrix Code

```
public static boolean staircaseSearch
```