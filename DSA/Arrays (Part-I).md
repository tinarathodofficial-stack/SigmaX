# Introduction
An **array** in Java is ==a fixed-size collection of variables that share the **same data type** and are stored together in a single, unbroken block of memory==.

Instead of creating separate variables like `mathMarks`, `scienceMarks`, and `englishMarks`, you can group them into one collective structure.

---
#### Code Example: Subject Marks

Here is how you declare and fill an array with 3 subject marks in Java:

java

```
public class Main {
    public static void main(String[] args) {
        // Create an array that holds 3 integer values
        int[] subjectMarks = {85, 92, 78}; 

        // Accessing the marks using index values (Starts at 0)
        System.out.println("Math Marks: " + subjectMarks[0]);    // Outputs: 85
        System.out.println("Science Marks: " + subjectMarks[1]); // Outputs: 92
        System.out.println("English Marks: " + subjectMarks[2]); // Outputs: 78
    }
}
```

Use code with caution.

---

#### 🧠 Array Structure in Memory

In Java, arrays are treated as objects. The array variable name (`subjectMarks`) doesn't hold the actual values; it acts as a **reference pointer** that holds the memory location where your sequence begins. The data values themselves are packed side-by-side in **Heap Memory**.

![[Pasted image 20260902191355.png]]

Text-Based Memory Diagram for `subjectMarks`:

text

```
               ┌───► Points to Memory Address (Heap)
               │
[subjectMarks] ┼      Index [0]    Index [1]    Index [2]
                    ┌────────────┬────────────┬────────────┐
   (Variable)       │     85     │     92     │     78     │
                    └────────────┬────────────┬────────────┘
                     (Math Marks) (Sci Marks) (Eng Marks)
```

Use code with caution.

- **0-Indexed Basis:** The first position is strictly `[0]`. The final index position is always `(array length - 1)`.
- **Contiguous Layout:** Because all positions sit directly adjacent to each other in a continuous block, Java does not need to search through the entire system to find a value. It calculates the exact position mathematically, making data access incredibly fast.

# Arrays - Creation


![[Pasted image 20260902191656.png|318]]

1. Create (Allocation)

Creating an array involves telling Java what data type it will hold and allocating a fixed number of memory slots for it.

- **Syntax:** `dataType[] arrayName = new dataType[size];`
- **Example:**
    
    java
    
    ```
    // Creates an empty integer array capable of holding 5 marks
    int[] marks = new int[5]; 
    ```

---
📥 2. Input (Storing Data)

Inputting means storing data values inside specific index positions of the array. You can do this manually for single positions or use a loop with a `Scanner` for user input.

- **Syntax:** `arrayName[index] = value;`
- **Example:**
    
    java
    
    ```
    // Storing data into individual index slots manually
    marks[0] = 85; // First slot
    marks[1] = 92; // Second slot
    ```
    
    Use code with caution.
    

---

📤 3. Output (Reading Data)

Outputting means retrieving or reading a value out from a specific index slot to use it or display it on the screen.

- **Syntax:** `System.out.println(arrayName[index]);`
- **Example:**
    
    java
    
    ```
    // Reading and printing the value stored at index 1
    System.out.println("The second mark is: " + marks[1]); 
    // Outputs: The second mark is: 92
    ```
    
    Use code with caution.
    

---

🔄 4. Update (Modifying Data)

Updating means overwriting an existing value inside a specific index position with a brand-new value.

- **Syntax:** `arrayName[index] = newValue;`
- **Example:**
    
    java
    
    ```
    // Overwriting the value at index 0 from 85 to 95
    marks[0] = 95; 
    
    System.out.println(marks[0]); // Outputs: 95
    ```

other ways to create an array 

![[Pasted image 20260902192043.png|443]]

# Array - Input , Output & Update

In Java, there are **three primary ways to input values into an array**, depending on whether you know the data beforehand or need to collect it dynamically.

---

🧱 1. Direct Initialization (Hardcoding Values)

Use this method when you **already know the values** before the program runs. Java automatically sizes the array based on how many elements you list.

- **Best for:** Fixed configuration data or predefined test lists.
- **Syntax:** `dataType[] arrayName = {value1, value2, value3};`

💻 Example:

java

```
// Directly inputting 4 subject marks at the moment of creation
int[] marks = {85, 92, 78, 90};

System.out.println("First item: " + marks[0]); // Outputs: 85
```

Use code with caution.

---

📍 2. Individual Index Assignment (Manual Filling)

Use this method when you have an empty array and want to put specific values into **precise index slots** one by one.

- **Best for:** Step-by-step calculations or updating specific positions manually.
- **Syntax:** `arrayName[index] = value;`

💻 Example:

java

```
int[] items = new int[3]; // Creates an empty array of size 3

// Manually assigning inputs to indices 0, 1, and 2
items[0] = 100;
items[1] = 200;
items[2] = 300;

System.out.println("Middle item: " + items[1]); // Outputs: 200
```

Use code with caution.

---

⌨️ 3. Dynamic Input Using a Loop and Scanner (User Input)

Use this method when you want the **user to type the values** into the keyboard while the program is running. A `for` loop is used to advance through each index slot automatically.

- **Best for:** Interactive applications, games, and processing real-time user entries.

💻 Example:

java

```
import java.util.Scanner;

public class Main {
    public static void main(String[] args) {
        Scanner input = new Scanner(System.in);
        
        // 1. Create an empty array of size 3
        int[] userNumbers = new int[3];
        
        // 2. Use a loop to capture user input for each slot
        for (int i = 0; i < userNumbers.length; i++) {
            System.out.print("Enter value for index [" + i + "]: ");
            userNumbers[i] = input.nextInt(); // Storing keyboard entry into index i
        }
        
        // 3. Displaying what the user entered
        System.out.println("\nYou successfully entered:");
        for (int num : userNumbers) {
            System.out.print(num + " ");
        }
        
        input.close();
    }
}
```


#### Output of Arrays in Java 

In Java, there are **three primary ways to output (print) an array**, depending on whether you want a quick diagnostic view or a customized, formatted layout.

---

📦 1. Using `Arrays.toString()` (Quickest & Easiest)

If you just want to see what is inside your array quickly for debugging, use the built-in utility method **`Arrays.toString()`**. It converts the entire array into a single, clean, readable text string wrapped in square brackets.

- **Best for:** Quick debugging and logging.
- **Requirement:** You must add `import java.util.Arrays;` at the very top of your file.

💻 Example:

java

```
import java.util.Arrays;

public class Main {
    public static void main(String[] args) {
        String[] fruits = {"Apple", "Banana", "Orange"};
        
        // Prints the entire array in one single line
        System.out.println(Arrays.toString(fruits)); 
        // 📤 Output: [Apple, Banana, Orange]
    }
}
```

Use code with caution.

---

🏎️ 2. Using the Enhanced `for-each` Loop (Best for Simple Display)

If you want to print each element on a new line, add custom text around the items, or format them without brackets and commas, use an **enhanced `for` loop**.

- **Best for:** Standard, clean data reporting.

💻 Example:

java

```
public class Main {
    public static void main(String[] args) {
        int[] scoreList = {90, 85, 95};
        
        // Loops through every item automatically
        for (int score : scoreList) {
            System.out.println("Score: " + score);
        }
    }
}
```

Use code with caution.

📤 Output:

text

```
Score: 90
Score: 85
Score: 95
```

Use code with caution.

---

📍 3. Using a Traditional `for` Loop (Best for Index Tracking)

Use a standard indexing `for` loop when you need to display or track the **exact position (index)** of each item alongside its value.

- **Best for:** Numbered lists or complex structural formatting.

💻 Example:

java

```
public class Main {
    public static void main(String[] args) {
        double[] prices = {1.99, 5.49, 12.00};
        
        for (int i = 0; i < prices.length; i++) {
            System.out.println("Item #" + i + " costs $" + prices[i]);
        }
    }
}
```

Use code with caution.

📤 Output:

text

```
Item #0 costs $1.99
Item #1 costs $5.49
Item #2 costs $12.0
```

# Arrays as Function Arguments 

When you pass an **array as a function argument** in Java, you are passing a **reference** to that array.

This means the function does not create a copy of the array. Instead, it points to the **exact same memory location** as the original array. Any changes you make to the array elements inside the function will directly modify the original array outside.

---

💻 Complete Code Example

Here is a complete program that passes an array to a function to print it, and then passes it to another function to update its values.

java

```
import java.util.Arrays;

public class Main {

    // 1. Function that accepts an array as an argument to print it
    public static void printArray(int[] arr) {
        System.out.print("Array elements: ");
        for (int num : arr) {
            System.out.print(num + " ");
        }
        System.out.println();
    }

    // 2. Function that modifies the array elements
    public static void giveBonusPoints(int[] scores) {
        for (int i = 0; i < scores.length; i++) {
            scores[i] = scores[i] + 5; // Adds 5 to each element
        }
    }

    public static void main(String[] args) {
        int[] studentMarks = {80, 85, 90};

        // Pass the array to the printing function
        printArray(studentMarks); 
        // 📤 Output: Array elements: 80 85 90 

        // Pass the array to the modifying function
        giveBonusPoints(studentMarks);

        // Check the original array after the function call
        System.out.println("Original array after function: " + Arrays.toString(studentMarks));
        // 📤 Output: Original array after function: [85, 90, 95]
    }
}
```

Use code with caution.

---

🔍 How it Works in Memory (Call by Value of Reference)

Behind the scenes, Java copies the **memory address pointer** of `studentMarks` into the function variable `scores`.

text

```
main() variable:       studentMarks ──┐
                                      ├──► [ 80, 85, 90 ] (Heap Memory)
giveBonusPoints():     scores       ──┘
```

Use code with caution.

Because both variables point to the exact same continuous block of data in Heap Memory, modifying `scores[i]` alters the original data directly.

---

# Linear Search

![[Pasted image 20260903185928.png|494]]

**Linear Search** is a sequential search algorithm where you look for a target element in a collection by checking every single item one-by-one from the very beginning until a match is found or the end of the collection is reached.

---
#### The Time Complexity Equation

The time taken (\(T\)) by a linear search algorithm scales linearly with the number of elements (\(n\)) in the array.

\(T(n)=c\cdot n+d\)

- Where \(c\) and \(d\) are constants representing the time required to perform primitive computer operations (like incrementing a loop index and checking an equality condition).
- In asymptotic notation, we drop the constants and lower-order terms to define its operational growth as **\(O(n)\)** (Linear Time).

---
#### Time Complexity Cases

- **Best Case — \(O(1)\):** The target element sits at the very first position of the array (Index 0). The search finishes instantly in a single step.
- **Worst Case — \(O(n)\):** The target element is either at the very last position of the array or does not exist in the collection at all, requiring you to inspect all \(n\) items.
- **Average Case — \(O(n)\):** On average, the target element is found somewhere near the middle of the dataset, requiring roughly \(\frac{n}{2}\) comparisons.

---

####  Time Complexity Growth Chart

The graph below visualizes how execution time scales relative to input size for Linear Search (\(O(n)\)) compared to Constant Time (\(O(1)\)).

![Graph image](data:image/png;base64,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5GhHiP1AuY0A7Ri/5+R2bYL1oS3DORBHIDiLcTRybJ8H7w033KDvvvuu0AFcaf/VV1+tCy+8UESIVrJc9OfOO+/UV1995VkZ2/LZtg8//FA4FLyRlqZ4/vz56tevn3Bck8nMmzdP2IgDQmQLvcnkcpmHwz5o0CA9++yz+uKLL/Tll18KB2348OF67733RHSmuvtcP9IAABAASURBVOr36KOP6oorrnCLZJ999tniPLrkkku02mqrOefxgw8+KGbfww8/rPbt22vrrbdO2eRtttlGLFP1yCOPpJwnCAYEAgIBgYBA9SIQnMVE/PPztWLOHC2NQvDVRSsip0oFBYmWlUivv/76YjFjnEL/FjhlyhR98skn7iH+9ttvF+WhS4FE9+7dMz7eD6fuo48+ct2WZTk72NWgQQP93//9H6aUIJxeoqR///vf9frrrwvnsoRQxDCzjNdBVfDDGSRK17NnT5166qnCERswYIBOOeUUrbXWWmIR6iowI2kRvERceeWV2mGHHZxDjwOITVtuuaWOOOIINWzYULTxnOjaQAFfPHr66ad1yCGHyE9QIRo8ZMgQ13ZEti+66CINHTpUP//8c9HLDO1/6KGH6v7779eCBQvcWEUmRqAzUG4jYGbiCzy5XYvssr66rDEzsUC+mVWXCaHcDCJgVvF2rFXOopm5h1NZbZAfdd3Of+stTb7s8mqjRVH0r2DFirLMdMeYebjGGmu4hzFROZhvRbbzJYx9991X77zzjntIL1myREQh4eMs0l1Ed+9ll12m4447Tuedd55efvnlyD8tdFBx2i6//HI99thjOvfcc3X99deLbsPvv/9eOBS9e/cWkSeiZJR7yy23iCgTOo8++mjhRGBLItH1ussuuyQdBI9N77//vvvsG/p/+ukn/fHHH4JP9+iwYcP00EMPOZVMbsHBePPNN3XzzTdr9OjRLuL16quvum7RY489VtTt22+/dfL8wdG55ppr9OCDD+qss84SNvM5OXChfscff7xOP/10F0HzDhFR0h9//NFF2E488USnEwccvBgCgG1g+8ADD+i0007TySefrJEjR2rs2LEUWYyoA1HgXr16OUw333xzdenSxX22EIcM/VtttZWbUTpp0iTX/YtDCd14441F0VgcaCKRZ555pk466SRxbNSoUUVl4az/5z//ce0DjrQXdaAun332mWjXTz/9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otGjRzvievHixW4695FHHtGDDz4oRt58HepB1Hv44Yd17733OjumTZsGu4yYImX0E72MRP7zn//U/Pnzy8pnzJihJ554wk0JE/gi9/3335eVx16g+6WXXtJ9990n2iRIWbBggRMhYEYPNubl5blpekZc4wWL8Hr06OHwA0NPbdu2lVnFYJE+f/rpp65N8Pzb3/7mpvn9FDeja0xt/9///Z8bbX300UfdFDi2ffzxx3rooYdc3a+++krg7wyO/jHlzVKCJ5980uFHysinl/nXv/7lMP/iiy+ETvr96quvCnvwzRtvvCFkWHLw9NNP6+WXX3ZBI/i++eabLhimDpjHe39EJrh1h+C99957q3379rAcgd2LL77o9H/33XfiPYKuv//972Ujidtss4223HJLPfvss2Eq2qEW/gUE6h6BECzWPeahxYBAxiBAQMRI2G677ea+0AlEfPDiO0HQccEFF7hAzPOYln3uuedEcEFQAf/GG28UdOedd+rtt992wdvQaFSO4GDUqFEiQHn88cd13XXXieCHIJR6BDE33HCDm7IlaGHdG/KM7FFeVFQkAk30UM4IGOUjRoxwAQ8yrC8cNGiQbrrpJtcugSU8ymLpl19+cSOF2EiQRNCIHgJEAlKINYgEn6ylJGgkgIvV4a8J0ljjBxaewAq+l/EpQRb9v/XWW10wTNsEvSNHjnQjutQZOHCgbr75ZhfEEqQR8F5//fXCVoJogjV4V199tQtivZ/Gjh2ra6+9Vs8//7z+/e9/65lnnnE44APsI8gEczADOwK1K664Qo899pgLOlk3SqDHOkP8/9///tetOSSwBBvspt7w4cPddDEBoO+XTwn2GU3ceOON1xhVpP1LL73U+XzMmDFu9BB9+Bs7CFjz8/O1xx576PPPPxeBsdcZ0oBAQKDuEAjBYt1hHVoKCGQkAq1atdLhhx+ugoICF3AQJCXaEYKr/fbbTwQIgwcPdhs8GE3s3r27CDgvuugiF6AQfMydO9c1w8geASsbIwgue/fuLda/EYgSmBD4oZeAgoAQvcccc4wbJSN4dEqifwQ7BGusMbzsssu07bbbRtzf/giuCL4Irs4991xdeeWVbjMGcgRYBFebbLKJ+vfvr169eun3v/+9CKr+/Oc//6Yk5orAhiATeU8EugSGMWIiEGTkjzaYpj3vvPMcFky/EigzwsjmEOqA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)

text

```
  Execution Time (T)
      ^
      |                               / O(n) Worst/Average Case
      |                              /
      |                             / 
      |                            /  
      |                           /   
      |                          /    
      |                         /     
      |------------------------/------------------------> O(1) Best Case
      |                      /
      +--------------------------------------------------> Input Size (n)
```

```
public class LinearSearch{
    public static int linearSearch(int num[] , int key){
        for(int i = 0 ; i<num.length ; i++){
            if(num[i] == key){
              return i;
            }
        }
        return -1;
    }

    public static void main(String args[]){
        int num[] = {2,4,6,8,10,12,14,16};
        int key = 10;
        int index = linearSearch(num , key);
         if(index == -1){
           System.out.println("Key is not found");
         }
         else{
         System.out.println("Key is at index " + index);
         }
    }
}
```

# Largest in Array

![[Pasted image 20260903191013.png|480]]

java.util.* package provides you with two important values this are :

1. INTEGER.MIN_VALUE   which is - infinity 
2. INTEGER.MAX_VALUE  this is + infinity 

```
import java.util.*;
public class LargestNum{
   
   public static int getLargest(int num[]){
    int Largest = Integer.MIN_VALUE;

    for(int i = 0 ; i<num.length ; i++){
        if(Largest < num[i]){
            Largest = num[i];
        }
    } 

    return Largest;
   }
  
    public static void main(String args[]){
        int num[] = {1,2,6,3,5}; 

        System.out.println("largest value is : " + getLargest(num) );
    }
}
```

# Binary Search 

![[Pasted image 20260903192356.png]]

**Binary Search** is an efficient algorithm used to find the position of a target value within a **sorted array**.

Unlike a linear search that checks every element from left to right, binary search works by repeatedly dividing the search interval in half. Because of this, it has a time complexity of **\(O(\log n)\)**, making it incredibly fast for large datasets.

---

💡 How Binary Search Works (The Core Concept)

1. **Sort the array:** Binary search _only_ works if your data is already sorted.
2. **Find the middle:** Calculate the middle index of the current search range.
3. **Compare:**
    - If the middle element **equals** the target, you are done!
    - If the target is **smaller** than the middle element, narrow your search to the left half.
    - If the target is **larger** than the middle element, narrow your search to the right half.
4. **Repeat:** Keep doing this until you find the target or the search range becomes empty.

---

📊 Step-by-Step Example

Let's look for the **Target = 23** in this sorted array of 9 elements:  
`[2, 5, 8, 12, 16, 23, 38, 56, 72]`

**Step 1: Set Pointers & Find Middle**

- **Low pointer:** Index 0 (value `2`)
- **High pointer:** Index 8 (value `72`)
- **Mid pointer:** (0 + 8) / 2 = Index 4 (value `16`)

text

```
[ 2,  5,  8, 12,  16,  23,  38,  56,  72 ]
  ▲               ▲                    ▲
 Low             Mid                  High
```

Use code with caution.

- **Comparison:** Is `16` equal to our target `23`? No.
- Since `23 > 16`, the target must be in the **right half**. We shift our `Low` pointer to `Mid + 1`.

---

**Step 2: Narrow the Search Range**

- **Low pointer:** Index 5 (value `23`)
- **High pointer:** Index 8 (value `72`)
- **Mid pointer:** (5 + 8) / 2 = 13 / 2 = Index 6 (integer division, value `38`)

text

```
[ 2,  5,  8, 12,  16,  23,  38,  56,  72 ]
                        ▲    ▲         ▲
                       Low  Mid       High
```

Use code with caution.

- **Comparison:** Is `38` equal to `23`? No.
- Since `23 < 38`, the target must be in the **left half** of this new section. We shift our `High` pointer to `Mid - 1`.

---

**Step 3: Target Found**

- **Low pointer:** Index 5 (value `23`)
- **High pointer:** Index 5 (value `23`)
- **Mid pointer:** (5 + 5) / 2 = Index 5 (value `23`)

text

```
[ 2,  5,  8, 12,  16,  23,  38,  56,  72 ]
                        ▲
                   Low, Mid, High
```

Use code with caution.

- **Comparison:** Is `23` equal to `23`? **Yes!**
- The algorithm returns **Index 5** and terminates. It only took 3 steps instead of checking all elements!

---

![[Pasted image 20260903192529.png|419]]


# Binary Search Code

![[Pasted image 20260903193344.png]]

```
import java.util.*;

public class BinarySearch {
    public static int binSearch(int arr[], int key) {
        int start = 0;
        int end = arr.length - 1;

        while (start <= end) {
            int mid = (start + end) / 2;
  
            if (arr[mid] == key) {
                return mid;
            }

            if (arr[mid] < key) {
                start = mid + 1;
            } else {
                end = mid - 1;
            }
        }

        return -1;
    }

  

    public static void main(String args[]) {
        int arr[] = { 2, 3, 4, 56, 89, 90 };
        int key = 4;
        System.out.println("Index for key is : " + binSearch(arr, key));
    }
}
```

# Reverse an Array


![[Pasted image 20260903193512.png]]

The question need to reverse an array without an extra array and for loop .

```
import java.util.*;

public class Reverse{

    public static void rever(int arr[]){
        int start = 0;
        int end = arr.length-1;

        while(start<end){
            int temp ;
            temp = arr[start];
            arr[start] = arr[end];
            arr[end] = temp;
            start++;
            end--;
        }
    }

    public static void main(String args[]){
        int arr[] = {2,3,4,56,89,90};
        rever(arr);
        for(int i = 0; i<arr.length; i++){
            System.out.print(arr[i] + " ");
        }
    }
}
```

# Pairs in Array

![[Pasted image 20260905114309.png]]

```
class Codechef
{
	public static void main (String[] args) throws java.lang.Exception
	{
		int arr[] = {2,4,6,8,10};
		for(int i = 0 ; i<arr.length ; i++){
		    for(int j = i+1 ; j<arr.length ; j++){
		        System.out.print("(" + arr[i] + "," + arr[j] + ")");
		    }
		    System.out.println("");
		}

	}
}
```

output:
![[Pasted image 20260905115310.png]]

here we have found and printed the number of pairs but in case if you want to print total number of pairs for given (From interviews perspective)  so you can use the formula of athematic  progression sum of n natural numbers formula which 

AP = n(n-1)/2
# Print Subarrays

![[Pasted image 20260905115731.png]]

Printing the continuous sub part of an array which is called as the subarrays. 

Formula = n(n+1)/2
As this question will need three for loops to print the subarrays it have time complexity of O(n^3)

```
class Main {
    public static void main(String[] args) {
       int arr[] = {2,4,6,8,10};
		for(int i = 0 ; i<arr.length ; i++){
		    int start = i;
		    for(int j = i ; j<arr.length ; j++){
		        int end = j;
		        for(int k = start ; k<=end ; k++){
		            System.out.print(arr[k]+",");
		        }
		          System.out.println("");
		    }
		    System.out.println("");
		}
    }
}
```

