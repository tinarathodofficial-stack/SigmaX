# Max Subarray Sum - I(Brute Force)

![[Pasted image 20260905124448.png]]

Time complexity - This will have worst case time complexity 

```
// This is the brute force method of

public class SubArraySum{

    public static void get_Subarrays(int num[]){
        int currSum = 0 ;
        int maxSum = Integer.MIN_VALUE;
        for(int i=0 ; i<num.length ; i++){
            int start = i;
            for(int j = i ; j<num.length ; j++){
                int end = j;
                currSum = 0;
               for (int k  = start ; k<=end ; k++){
                   currSum += num[k];
                }
                System.out.println(currSum);
               if(maxSum < currSum){
                    maxSum = currSum;
                 }
            }
        }

         System.out.println("Maximum Sum is = " + maxSum);
    }

public static void main(String args[]){
    int num[] = {2,4,6,8,10};
    get_Subarrays(num);

	}
}
```

# Max Subarray Sum - II(Prefix Sum)

```
// This is the brute force method of

public class PrefixSum{
    public static void get_Subarrays(int num[]){
        int currSum = 0 ;
        int maxSum = Integer.MIN_VALUE;
        int prefix[] = new int[num.length];
        prefix[0] = num[0];

        for(int  i = 1 ; i<prefix.length ; i++){

            prefix[i] = prefix[i-1]+num[i];

        }

        for(int i=0 ; i<num.length ; i++){
            int start = i;
            for(int j = i ; j<num.length ; j++){
                int end = j;
               currSum = start==0 ? prefix[end]: prefix[end]-prefix[start-1];
               if(maxSum < currSum){
                    maxSum = currSum;
                 }
            }
        }

         System.out.println("Maximum Sum is = " + maxSum);
    }

public static void main(String args[])
	{
		int num[] = {2,4,6,8,10};
		get_Subarrays(num);
	}
}
```

# Max Subarray Sum - III (Kadane's Algorithm)

==**Kadane’s Algorithm** is a highly efficient method used to find the **maximum sum of a contiguous subarray** within a one-dimensional array of numbers==.

What Kadane Identified

Before Kadane's algorithm, the standard way to solve this was to look at every possible subarray and add up their elements, which takes a lot of time.

Kadane identified a clever shortcut based on **dynamic programming**:  
At any given position in the array, the maximum subarray sum ending at that position is either **the current element alone**, or **the current element combined with the maximum sum found so far**.

In simple terms, as you walk through the array, you only have to make one decision at each step: _"Should I add the current number to my existing streak, or should I throw away the past and start a brand new streak with this number?"_

---

How the Algorithm Works (Step-by-Step)

You keep track of two numbers as you walk through the array from left to right:

1. **`current_sum`**: The sum of the streak you are currently building.
2. **`max_sum`**: The highest overall sum you have seen so far.

At every new number, you update your streak:

- `current_sum = max(current_element, current_sum + current_element)`
- If `current_sum` becomes larger than `max_sum`, you update `max_sum`.

---

A Simple Example

Let's look at this array: `[ -2, 1, -3, 4, -1, 2, 1 ]`

We start by setting both `current_sum` and `max_sum` to the first element, which is **-2**. Now we move to the next elements:

|Element|Decision (Keep streak or Start fresh?)|`current_sum`<br><br>(Current Streak)|`max_sum` (Best So Far)|
|---|---|---|---|
|**-2** _(Start)_|First element.|-2|-2|
|**1**|Start fresh? `1`. Keep streak? `-2 + 1 = -1`. -> **Start fresh**|1|**1** (Updated)|
|**-3**|Start fresh? `-3`. Keep streak? `1 + (-3) = -2`. -> **Keep streak**|-2|1|
|**4**|Start fresh? `4`. Keep streak? `-2 + 4 = 2`. -> **Start fresh**|4|**4** (Updated)|
|**-1**|Start fresh? `-1`. Keep streak? `4 + (-1) = 3`. -> **Keep streak**|3|4|
|**2**|Start fresh? `2`. Keep streak? `3 + 2 = 5`. -> **Keep streak**|5|**5** (Updated)|
|**1**|Start fresh? `1`. Keep streak? `5 + 1 = 6`. -> **Keep streak**|6|**6** (Updated)|

The **maximum subarray sum is 6**, which comes from the subarray `[4, -1, 2, 1]`.

---

Why is it so efficient?

Instead of checking every possible combination, Kadane's algorithm looks at each number exactly once. This brings the time complexity down to **\(O(n)\)**, making it incredibly fast even for arrays with millions of elements.

```
public class kadans {
    public static void kadansAlgo(int num[]){
        int size = num.length;
        int cs = 0;
        int ms = Integer.MIN_VALUE;
        for(int i =0 ; i<size ; i++){
            cs =  cs+num[i];
            if(cs<0){
                cs = 0;
            }
            ms = Math.max(cs, ms);
        }

        System.out.println("Maximum sum is = " + ms);

    }

    public static void main(String args[]){
        int arr[] = {-2,-3,4,-1,-2,1,5,-3};
        kadansAlgo(arr);
    }
}
```