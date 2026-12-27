# What is Sorting 

At its core, **sorting** in Data Structures and Algorithms (DSA) simply means ==**arranging a collection of items in a specific order**==.

Most of the time, this means arranging numbers from **smallest to largest** (ascending order) or words from **A to Z** (alphabetical order).

---

#### Why do we need Sorting?

Think of a phonebook. If the names were listed in a completely random order, finding a single friend's phone number would take forever because you would have to read every single page. But because a phonebook is **sorted alphabetically**, you can flip straight to the correct letter and find the number in seconds.

In computer science, sorting is important because:

- **It makes searching incredibly fast:** Algorithms like **Binary Search** can find an item in milliseconds, but they _only_ work if the data is already sorted.
- **It makes data readable:** It is much easier for humans and systems to analyze organized trends, top scores, or transaction histories.

---

#### How do Sorting Algorithms differ?

Imagine you are handed a messy deck of cards and asked to sort them from Ace to King. Different people will use different strategies:

- One person might look for the absolute smallest card, pull it out, then look for the next smallest, and so on (**Selection Sort**).
- Another person might compare cards side-by-side and flip them if they are out of order (**Bubble Sort**).
- A third person might split the deck into two halves, sort each half, and then merge them back together (**Merge Sort**).

In DSA, we study these different strategies (called **algorithms**) because they all have different trade-offs.

---
#### The Two Ways We Measure a Sorting Algorithm

To decide which sorting method is the best for a specific job, computer scientists measure them using two rules:

1. **Time Complexity (Speed):** How many comparisons and moves does the algorithm have to make? Simple algorithms (like Bubble or Selection Sort) are fine for a few items but become incredibly slow for millions of items. Advanced algorithms (like Merge Sort or Quick Sort) use clever shortcuts to handle massive amounts of data instantly.
2. **Space Complexity (Memory):** Does the algorithm sort the items directly inside the original list (**In-place**), or does it need to create temporary copies of the list in the computer's memory to do its work?

# Bubble Sort

![[Pasted image 20260906182501.png]]

![[Pasted image 20260906182514.png]]

**Bubble Sort** is a sorting method where you ==compare two neighboring numbers and **swap them if they are in the wrong order**==. You repeat this until the highest number "bubbles" up to the very end of the list.

Here is a quick, simple example using a small list of 4 numbers: `[ 5, 2, 8, 1 ]`

Step 1: The First Pass

We look at pairs from left to right:

- [ **5**, **2**, 8, 1 ] → 5 is bigger than 2, so **swap**. → `[ 2, 5, 8, 1 ]`
- [ 2, **5**, **8**, 1 ] → 5 is smaller than 8, so **keep them**. → `[ 2, 5, 8, 1 ]`
- [ 2, 5, **8**, **1** ] → 8 is bigger than 1, so **swap**. → `[ 2, 5, 1, **8** ]`

_Result:_ The largest number (**8**) has successfully bubbled to the very end.

---

Step 2: The Second Pass

We focus on the remaining unsorted numbers `[ 2, 5, 1 ]`:

- [ **2**, **5**, 1, 8 ] → 2 is smaller than 5, so **keep them**. → `[ 2, 5, 1, 8 ]`
- [ 2, **5**, **1**, 8 ] → 5 is bigger than 1, so **swap**. → `[ 2, 1, **5**, 8 ]`

_Result:_ The next largest number (**5**) is now locked into its correct spot.

---

Step 3: The Third Pass

We check the last unsorted pair `[ 2, 1 ]`:

- [ **2**, **1**, 5, 8 ] → 2 is bigger than 1, so **swap**. → `[ **1**, **2**, 5, 8 ]`

_Final Result:_ The list is completely sorted: **`[ 1, 2, 5, 8 ]`**

---

So as per the example we'll need the outer loop for counting the number of turns. 
Outer loop will iterate till **0 to n-2** and inner loop will go from **0 to n-1-i**

# Bubble Sort Code 

```
public class BasicSorting {
	
	public static void bubbleSort(int arr[]){
		for(int turn = 0 ; turn<arr.length-1 ; turn++){
			for(int j = 0 ; j<arr.length-1-turn ; j++){
				if(arr[j]>arr[j+1]){
					int temp = arr[j];
					arr[j] = arr[j+1];
					arr[j+1] = temp;
				}
			}
		}
	}
	
	public static void printArr(int arr[])
	{
		for( int i=0 ; i<arr.length ; i++)
		{
			System.out.println(arr[i]+" ");
		}
	}

	public static void main(String args[])
	{
		int arr[] ={5,4,1,3,2};
		bubbleSort(arr);
		printArr(arr);
	}
}
```

# Selection Sort

![[Pasted image 20260906184655.png]]


**Selection Sort** is ==a sorting method where you scan a list to find the **absolute smallest number**, then swap it into the first position. You then find the next smallest number and swap it into the second position, repeating this until the list is sorted==.

Think of it like looking for the shortest person in a messy line, pulling them to the very front, and then looking for the next shortest person among the rest.

Here is a simple example using a small list of 4 numbers: `[ 7, 3, 5, 2 ]`

Step 1: Find the 1st smallest number

We scan the entire list to find the absolute smallest number:

- The numbers are `[ 7, 3, 5, 2 ]`. The smallest number is **`2`**.
- We swap **`2`** with the first number (`7`).
- **Array becomes:** `[ 2 | 3, 5, 7 ]` _(The `2` is now safely locked in the sorted section)._

---

Step 2: Find the 2nd smallest number

We scan the remaining unsorted numbers `[ 3, 5, 7 ]`:

- The smallest number in this group is **`3`**.
- It is already in the correct spot, so no swap is needed (or it swaps with itself).
- **Array becomes:** `[ 2, 3 | 5, 7 ]`

---

Step 3: Find the 3rd smallest number

We scan the last two unsorted numbers `[ 5, 7 ]`:

- The smallest number here is **`5`**.
- It is also already in the correct spot.
- **Array becomes:** `[ 2, 3, 5 | 7 ]`

---

Final Result

Since only one number (`7`) is left at the end, it must be the largest, so we stop. The list is completely sorted: **`[ 2, 3, 5, 7 ]`**

---

# Selection Sort Code

```
public class BasicSorting {
	
	public static void selectionSort(int arr[]){
		for(int turn = 0 ; turn<arr.length-1 ; turn++){
			int minPos = i;
			for(int j = i+1 ; j<arr.length ; j++){
				if(arr[min]>arr[j]){
					minPos = j;
				}
			}
			int temp = arr[minPos];
			arr[minPos] = arr[i];
			arr[i] = temp;
		}
	}
	
	public static void printArr(int arr[])
	{
		for( int i=0 ; i<arr.length ; i++)
		{
			System.out.println(arr[i]+" ");
		}
	}

	public static void main(String args[])
	{
		int arr[] ={5,4,1,3,2};
		selectionSort(arr);
		printArr(arr);
	}
}
```

# Insertion Sort

![[Pasted image 20260906185547.png]]

**Insertion Sort** works exactly like **sorting a hand of playing cards**.

You take one card at a time from an unsorted pile, scan your sorted hand from right to left, and **insert it into the correct empty slot**.

---

The Simple Logic

1. Start with the second number in the list.
    
2. Compare it to the numbers on its left (the "sorted" side).
3. Shift the larger numbers over to make room, and **insert** your number into its perfect spot.
4. Move to the next number and repeat.

---

Step-by-Step Example

Let’s sort this list: `[ 5, 2, 4, 1 ]`

We assume the first number (`5`) is already a "sorted hand" of one card. We start with the second number, **`2`**.

**Step 1: Inserting 2**

- **Current number to insert:** **`2`**
- Compare **`2`** with the sorted number on its left (`5`).
- Since `5` is bigger, shift `5` to the right, and insert **`2`** at the front.
- **Array becomes:** `[ 2, 5 | 4, 1 ]`

**Step 2: Inserting 4**

- **Current number to insert:** **`4`**
- Compare **`4`** with the sorted numbers on its left (`2, 5`).
- `5` is bigger, so shift `5` to the right. `2` is smaller, so stop shifting.
- Insert **`4`** right between `2` and `5`.
- **Array becomes:** `[ 2, 4, 5 | 1 ]`

**Step 3: Inserting 1**

- **Current number to insert:** **`1`**
- Compare **`1`** with the sorted numbers on its left (`2, 4, 5`).
- `5`, `4`, and `2` are all bigger than `1`. Shift all of them to the right.
- Insert **`1`** at the very beginning of the list.
- **Array becomes:** `[ 1, 2, 4, 5 ]`

**Final Result:** The list is perfectly sorted: **`[ 1, 2, 4, 5 ]`**

---

Why Insertion Sort is unique

Unlike Bubble and Selection sort, Insertion Sort is **incredibly fast if the list is already mostly sorted**. If a number is already in the right spot, it doesn't shift anything and moves instantly to the next number!

# Insertion Sort Code

```
public class BasicSorting {
	
	public static void insertionSort(int arr[]){
		for(int i = 1 ; i<arr.length ; i++){
			int curr = arr[i] ;
			int pre = i-1;
			// finding out the correct position to insert 
			while(pre>=0 && arr[pre]>curr){
				arr[pre+1] = arr[pre];
				pre--;
			}
			arr[pre+1] = curr;
		}
	}
	
	public static void printArr(int arr[])
	{
		for( int i=0 ; i<arr.length ; i++)
		{
			System.out.println(arr[i]+" ");
		}
	}

	public static void main(String args[])
	{
		int arr[] ={5,4,1,3,2};
		insertionSort(arr);
		printArr(arr);
	}
}
```

# Inbuilt Sort

![[Pasted image 20260906192811.png|286]]

This image explains **Java's built-in sorting method**, `Arrays.sort()`, which is part of the `java.util.Arrays` package. Instead of writing algorithms like Bubble Sort or Selection Sort by hand, you can use this highly optimized method to sort arrays instantly.

Here is a breakdown of everything shown in the image:

1. The Two Ways to Use It

- **`Arrays.sort(arr)`**: This sorts the **entire array** in ascending order (smallest to largest).
- **`Arrays.sort(arr, si, ei)`**: This sorts only a **specific portion (subarray)** of the array.
    - `si` stands for **starting index** (inclusive).
    - `ei` stands for **ending index** (exclusive, meaning it sorts up to `ei - 1`).

---

2. Time Complexity: `O(n logn)`

The image notes that the time complexity is **`O(n logn)`**.

- Under the hood, Java uses highly optimized algorithms (like **Dual-Pivot Quicksort** for primitives and **Timsort** for objects).
- This makes it **vastly faster** than Bubble, Selection, or Insertion sort (which take \(O(n^2)\) time) when dealing with large datasets.

---

Simple Code Examples

Example A: Sorting the Whole Array

java

```
int[] arr = {5, 2, 8, 1};
Arrays.sort(arr);
// Result: arr becomes {1, 2, 5, 8}
```

Use code with caution.

Example B: Sorting a Partial Range (`si` to `ei`)

Let's say we only want to sort the middle numbers (from index `1` to `3`) in the array `[9, 4, 2, 1, 7]`:

java

```
int[] arr = {9, 4, 2, 1, 7};
Arrays.sort(arr, 1, 4); // si = 1, ei = 4 (sorts indexes 1, 2, and 3)
// Result: arr becomes {9,  1, 2, 4,  7}
```

`Collections.reverseOrder()` is a built-in Java tool used to **sort collections or arrays in reverse (descending) order**.

By default, Java's `Arrays.sort()` and `Collections.sort()` organize data from smallest to largest. Passing `Collections.reverseOrder()` into these methods tells Java to flip that logic and sort from **largest to smallest**.

---

How to Use It (With Examples)

To use it, you must first import the collections package at the top of your code:

java

```
import java.util.Collections;
import java.util.Arrays;
```

Use code with caution.

Example 1: Sorting an Object Array in Descending Order

The most important rule is that `Collections.reverseOrder()` **does not work with primitive types** like `int`, `double`, or `char`. You must use their Object wrapper classes like **`Integer`**, **`Double`**, or **`Character`**.

java

```
// Notice we use Integer[] instead of int[]
Integer[] arr = {5, 2, 8, 1};

// Pass Collections.reverseOrder() as the second argument
Arrays.sort(arr, Collections.reverseOrder());

// Result: arr becomes {8, 5, 2, 1}
```

Use code with caution.

Example 2: Sorting an ArrayList in Descending Order

It is heavily used with dynamic lists (`ArrayList`), where data is already stored as objects.

java

```
ArrayList<String> fruits = new ArrayList<>();
fruits.add("Apple");
fruits.add("Orange");
fruits.add("Banana");

// Sort alphabetically in reverse (Z to A)
Collections.sort(fruits, Collections.reverseOrder());

// Result: ["Orange", "Banana", "Apple"]
```

Use code with caution.

---

Why doesn't it work with primitive `int[]`?

`Collections.reverseOrder()` returns a **Comparator** object. Java's underlying architecture only allows generic Comparators to compare Objects, not raw primitive memory blocks.

If you absolutely must reverse a primitive `int[]` array, you have to either:

1. Sort it normally, then manually reverse it using a loop.
2. Convert it to an `Integer[]` array first.
3. Use Java 8 Streams: `Arrays.stream(arr).boxed().sorted(Collections.reverseOrder()).mapToInt(Integer::intValue).toArray();`

---

# Counting Sort

![[Pasted image 20260906194005.png]]
**Counting Sort** is a non-comparison-based sorting algorithm. Instead of comparing elements side-by-side (like Bubble Sort or Merge Sort), it works by ==**counting the frequencies of each distinct element** in the array and using those counts to compute each element's exact final position==.

---

When is Counting Sort Used?

Counting Sort is highly specialized and is used when **two specific conditions** are met:

1. **Integer Elements:** The data consists entirely of integers (or objects that can be easily mapped to fixed integer keys, like characters).
2. **Small Range (\(K\)):** The range of potential values (the difference between the maximum and minimum element) is **not significantly larger than the number of elements (\(n\))**.

- **Good Use Case:** Sorting test scores of 10,000 students (scores range only from 0 to 100).
- **Bad Use Case:** Sorting 5 employee IDs if the IDs are `[3, 12, 999999, 4, 15]`. Creating a counting array for numbers up to 1,000,000 to sort just 5 elements wastes massive amounts of memory.

---

A Simple Example

Let's sort this array: `[ 4, 2, 2, 8, 3, 3, 1 ]`

**Step 1: Find the Maximum Value**

The highest number in our array is **8**. This means we need a "Count Array" with a size capable of holding indexes from 0 to 8 (size 9).

**Step 2: Count the Frequencies**

Create a new array initialized with zeros, and walk through our input array to count how many times each number appears:

|Index|0|1|2|3|4|5|6|7|8|
|---|---|---|---|---|---|---|---|---|---|
|**Count**|0|**1**|**2**|**2**|**1**|0|0|0|**1**|

_(Interpretation: There is one `1`, two `2`s, two `3`s, one `4`, and one `8`.)_

**Step 3: Rebuild the Sorted Array**

Now, we simply loop through our Count Array from index 0 to 8. If a count is greater than 0, we write that index into our output array that many times:

- Index 1 has a count of 1 → Add `1`
- Index 2 has a count of 2 → Add `2, 2`
- Index 3 has a count of 2 → Add `3, 3`
- Index 4 has a count of 1 → Add `4`
- Index 8 has a count of 1 → Add `8`

**Final Sorted Array:** `[ 1, 2, 2, 3, 3, 4, 8 ]`

---

Why is it so fast?

Because it bypasses comparisons entirely, its time complexity is **\(O(n + K)\)**, where \(n\) is the number of elements and \(K\) is the range of the input data. When \(K\) is small, this algorithm runs in **linear time**, making it vastly faster than Merge Sort or Quick Sort.

![[Pasted image 20260906194509.png]]

