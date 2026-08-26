# What are Flowcharts?
Diagram to represent solutions of problems 

This is more of a kind a mind mapping of the real world problem before you actually start solving and coding them.

Now before hand you start by breaking the problem into smaller problem and handle them at individually level . 

For example a tea , to prepare a tea your initial smaller task or individual problems will be 

**Bigger Problem statement = to prepare the tea** 

*Smaller tasks to achieve or solve the Problem statement*

1. take a container to prepare the tea.
2.  pour some water.
3.  start the induction or stove.
4. Place the container on stove and let the water boil.
5. Add tea leaves and milk .
6. let it get boiled.
7. After a while add some sugar.

**Note :** everyone can have there own ways of solving this problem either they will add sugar and milk first and tea leaves after or milk first etc . So there is multiple ways or possible to solve the same problem its just you need to think and write them down in a order.

# Flowchart Components 

Now , in order to prepare this flowchart we have some component to represent it diagrammatically. 

This are as shown below:

![[Pasted image 20260820190531.png]]

1. To represent the start process or end is with the help of ovel shape shown in the image .
2. Input and output is represented with parallelogram . 
3. The rectangular shape shows some process that you will be doing.
4. Diamond shape is used for showing conditions or decisions of yes or no . 
5. Arrows are the connecting flow between the shapes above .
#### Example 

⭕ 1. Oval Shape (Start / End)

This shape marks the exact boundaries of your process. Think of it as hitting the power button.

- **Start Example:** You wake up and decide to make breakfast.
- **End Example:** Your breakfast is eaten, and you wash the plate.

▱ 2. Parallelogram (Input / Output)

This shape represents bringing something into the process, or getting a final result out of it.
- **Input Example:** You open the fridge and get **eggs, butter, and salt**.
- **Output Example:** A **hot, cooked omelette** is served on your table.

▭ 3. Rectangle (Process / Action)

This shape shows an action or a step that you actively perform. It involves doing work.
- **Action Example 1:** Crack the eggs into a bowl.
- **Action Example 2:** Whisk the eggs with a fork for one minute.
- **Action Example 3:** Pour the eggs into the hot pan.

◊ 4. Diamond Shape (Decision / Condition)

This shape asks a **Yes or No question**. Depending on the answer, you will follow a completely different path in your flowchart.

**Example A: Checking the food**

- **Question inside the diamond:** Is the omelette golden brown?
    - 👉 **YES:** Take it out of the pan and put it on a plate (Goes to the **Output/End**).
    - 👉 **NO:** Leave it on the stove to cook for another 30 seconds (Goes back to a **Process** rectangle).

**Example B: Checking the weather**

- **Question inside the diamond:** Is it raining outside?
    - 👉 **YES:** Pick up an umbrella before leaving the house.
    - 👉 **NO:** Walk outside without an umbrella


# Sum of 2 Numbers 

Problem statement is to first sum of two numbers.

![[Pasted image 20260820191245.png]]

So above flowchart is the flow for finding the sum of two number with the help of the shapes that we learned earlier.

Simple process start with the ovel shape showing the start and end . An input fields that will be need by our program is shown with the help of parallelogram and process is shown with the help of rectangular shape. 

# Calculate Simple Interest 

Problem statement : For this your must be aware of the components interest , rate and time. 

![[Pasted image 20260820191703.png]]

Based on the math formula of the Interest rate as per the formula .

##### Pseudocode 

1. Start 
2. input principle (P) , Rate(R) & Time (T)
3. Calculate  SI = (P* R * T)/100 
4. Print SI

So this is how the pseudocode and the flowchart looks like .
what exact the pseudocode is .

###### Pseudocode 

**Pseudocode** is ==a plain, informal way of writing down the steps of a computer program using normal human language==.

It acts as a rough draft or a bridge between your thoughts and actual computer code.

Key Characteristics

- **Not Real Code:** A computer cannot understand or run it.
- **No Strict Rules:** You do not need to worry about correct coding punctuation (syntax).
- **Human Readable:** It is written so that any person can easily read and understand the logic. 


# Find max 3 numbers 

Now might look complex but is easiest once you understand its simple and easy to understand .

![[Pasted image 20260820192618.png]]

##### Pseudocode 

1. Start 
2. Take three inputs value for a , b and c 
3. Condition check 
	1. IF a>b THEN
		 IF a>c THEN 
			  print a
		 ELSE 
		     print c
	2. ELSE  
		 IF b>a THEN 
			 IF b>c THEN
				 print b 
			 ELSE 
				 print c 
4. Exit 

Therefore this will be our decision making depicted in the form of flowcharts and pseudocode.

# Find if number is prime or not 

![[Pasted image 20260820193643.png]]

This one is the prime number flowchart and there is property that is used here in this example to find the number is prime number or not.

The Prime number is nothing but the number that has exactly two factors that is 

1. The number itself.
2. The second number is 1 

For example the prime number are 3 , 5 ,7 

Non - prime number will be divisible by some sort of number for e.g 6 which is divisible by 2 , 3 , 6, 1 etc but in case of the 3 it is exactly divisible by itself and 1 .

##### Pseudocode 

1. Start 
2. Input n 
3. let div= 2
4. WHILE div<n. THEN
5. IF N%div == 0 DO.
	1. print "not prime"
	2. Exit
6. ELSE 
	1. div = div+1
7. Print prime number 

**Have a doubt in prime number solve do check it again**

# Sum of First N natural numbers 

![[Pasted image 20260820195817.png]]
##### Pseudocode 

1. Start 
2. Input the number  "n" to find the sum till n .
3. let sum = 1 , value = 1 
4. WHILE value <= n DO
	sum += value
	value ++
5. ELSE 
6. print sum 
7. Exit 
	 