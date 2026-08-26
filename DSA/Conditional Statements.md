Now , this lesson start with the introductions of conditional statements which allows us to check the conditions in our code.
# if else 

**Conditional statements** are code blocks that let a computer program make decisions.

They act like a fork in the road, directing your program to run different code depending on whether a condition is **true** or **false**.

---
#### What They Do

Instead of running every single line of code from top to bottom, conditional statements check a rule first.

- **Check a condition:** Is the user logged in?
- **Path A (True):** Show them their private dashboard.
- **Path B (False):** Show them a login screen.

---
#### Why We Use Them

Without conditional statements, programs would be completely static and completely useless. We use them to make software dynamic and smart.

- **Handle user choices:** Click a button to change themes.
- **Prevent system errors:** Stop a bank withdrawal if balance is zero.
- **Validate input data:** Reject a password that is too short.
- **Respond to environments:** Turn on dark mode automatically at night.

---
So in order to represent conditions in java we have **if-else statements**  that allows us to define the conditions and the syntax of this statement goes like this 

```
if(condition){
	// Work to be done if the condition is true
}
else{
	// Work to be done if the condition is false 
}
```

this means we are trying to perform some or other action in case of condition getting true and in case of condition getting false. 

###### for example 

Suppose you age is greater the 18 then you are allowed to vote or if you are less then  18 then you are not allowed to vote 

```
if (age >= 18) {
    System.out.println("You are eligible to vote.");
} else {
    System.out.println("You are not eligible to vote.");
}
```

in else we need not to write any condition explicitly cause the conditions that are not satisfied by "if" block automatically implies that else block is true    

# Print the largest of 2 numbers

Here you have have to find the largest of 2 numbers 

```

public class largest{
	public static void main(String args[]){
		int a = 1;
		int b = 5;
		if(a>=b){
			System.out.println("Number a is largest of two");
		}
		else{
			System.out.println("Number b is largest of two")
		}
	}
}
```

# Print if number is odd and even 

Here you have to find the number is even or odd number  . So to find even or odd you need to first understand what are the even number and odd number and by convention how to find number is even or odd , to understand this refer the [[even & odd numbers ]] section

```
import java.util.*;
public class EvenOdd{
	public static void main(String args[]){
		Scanner sc = new Scanner(System.in);
		int num = sc.nextInt();
		if(num%2==0){
			System.out.println("Number is even number");
		}
		else {
			System.out.println("Number is odd number");
		}
	}
}
```

# else if 

Now similar how we have if else statement we have else if statement that allows to combine multiple conditions.

![[Pasted image 20260823120547.png|321]]

The image shows an **`else if` statement chain** (often called an `else if` ladder). It is used when you have **multiple mutually exclusive choices** to test in a specific sequence.

Java evaluates these conditions from top to bottom, and **only one** code block will execute. This statements help to compiler to save its time to check every single if statement by executing any one condition that gets true and satisfy the condition.

---
#### How it Works (Step-by-Step)

1. **Check `condition 1`**: If it is `true`, Java runs the code inside the first `{}` block and **skips everything else** below it completely.
2. **Move to `condition 2`**: If `condition 1` was `false`, Java then checks `condition 2`. If it is `true`, it runs this block and skips the rest.
3. **The Safety Net (`else`)**: If **all** previous conditions turn out to be `false`, Java defaults to running the code inside the final `else` block.

# Income Tax Calculator

![[Pasted image 20260823120932.png|344]]

```
import java.util.*;

public class IncomeTax{
	public static void main(String args[]){
		Scanner sc = new Scanner(System.in);
		int income = sc.nextInt();
		int tax;
		if(income < 500000){
			tax = 0;
		}	
		else if (income >= 500000 && income<1000000){
			tax = (int)(income * 0.2);
		}
		else {
			tax = (int)(income * 0.3);
		}
		System.out.println("your tax is : "+ tax);
	}
}
```

# Print the largest of 3 numbers 

A = 1 , B =3 , C= 6

```
public class Largest{
	public static void main(String args[]){
		int a = 1 , b = 3 , c = 6 ;
		if(a>=b && a>=c){
			System.out.println("A is greatest of three number");
		}
		else if(b>=c){
			System.out.println("B is greatest of three number);
		}	
		else {
			System.out.println("C is greatest of three number");
		}
	}
}
```


# Ternary Operator

![[Pasted image 20260823122006.png]]

The image shows the **Ternary Operator** (represented by the symbols **`?`** and **`:`**).

It is called "ternary" because it is the only operator in Java that requires **three operands** to work. It acts as a compact, one-line shortcut for a basic `if-else` statement.

```
variable = condition ? statement1 : statement2;
```

1. **`condition`**: A true-or-false question.
2. **`?` (Then)**: If the condition is **true**, Java picks `statement1`.
3. **`:` (Else)**: If the condition is **false**, Java picks `statement2`.
4. The chosen value is then saved directly into the `variable`.
---

# Check if a student will pass or fail

![[Pasted image 20260823122316.png]]

```
public class Marks{
	public static void main(String args[]){
		int marks = 67;
		String RC = marks>= 33 ? "PASS" : "FAIL";
		System.out.println("RC");
	}
}
```

# Switch Statement

![[Pasted image 20260823123121.png|264]]

A **switch statement** is a multi-way branch statement. ==It provides a clean way to direct your code to different paths based on the value of a single variable==.

Think of it like an automated phone menu: _"Press 1 for Sales, Press 2 for Support, Press 3 for Billing."_

---
#### What It Does

Instead of evaluating complex true-or-false conditions, a switch statement checks one variable and jumps directly to the matching option.

- Replaces long, messy `if-else if` ladders.
- Improves code readability.
- Speeds up execution for multiple fixed choices.
***
#### The Four Key Keywords

- **`switch`**: The variable you want to test.
- **`case`**: A specific value you are checking for.
- **`break`**: The exit switch that stops execution.
- **`default`**: The safety net if no cases match.
 
---
#### The "Fall-Through" Danger

If you forget to put the `break` keyword at the end of a case, Java will keep executing the code in the next cases below it automatically, even though those cases don't match!
# Calculator 

Here we are trying to build an simple calculator as follows:

```
import java.util.*;
public class Calculator{
	public static void main(String args[]){
		Scanner sc = new Scanner(System.in)
		System.out.println("Enter the value for a");
		int a = sc.nextInt();
		System.out.println("Enter the value for b");
		int b = sc.nextInt();
		System.out.println("Enter your operator");
		char operator = sc.next().charAt(0);
		switch(operator){
			case '+': System.out.println(a+b);
					  break;
			case '-': System.out.println(a-b);
					  break;
			case '*': System.out.println(a*b);
					  break;
			case '/': System.out.println(a/b);
					  break;
			case '%': System.out.println(a%b);
					  break;
			default:  System.out.println("Wrong operator");
		}
	}
}
```
