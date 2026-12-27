This are not implemented in coding but they are asked in interviews . Pen , paper kind of interviews.

Concepts in this Lessons are writing standards for writing better code. 

# Object Oriented Programming(OOPs)

The Big Picture: What is OOP?

**Object-Oriented Programming (OOP)** is a method of writing software that organizes code around **real-world things** rather than just actions and logic.

Instead of writing a long list of instructions for the computer to follow from top to bottom, you look at your program as a collection of **objects** that talk to each other. It makes code easier to organize, reuse, and maintain as it grows.

---

💡 The Core Concepts: Classes vs. Objects

The easiest way to understand OOP is to look at the relationship between a **Class** and an **Object**.

1. What is a Class?

A **Class** is a **blueprint, recipe, or template** for creating something. It defines what properties/attributes  (data) and behaviors (actions) the final product will have, but it isn't the product itself.

- _Real-world analogy:_ A **blueprint for a house**. You cannot live inside a blueprint; it is just the design on paper.

2. What is an Object?

An **Object** is the **actual thing** built from the blueprint. It is a concrete instance of a class that you can actually use in your program.

- _Real-world analogy:_ The **actual physical house** built using that blueprint. You can walk inside it, paint it, and live in it. From one single blueprint, you can build hundreds of identical or slightly customized houses.

---

📊 A Visual Example

Let's look at how this applies to a **Car**:

|🗒 The Class (Car Blueprint)|🚗 Object 1 (Tesla)|🚙 Object 2 (Ford)|
|---|---|---|
|**Properties (What it has):**  <br>• Brand  <br>• Color  <br>• Speed|**Data:**  <br>• Tesla  <br>• Red  <br>• 0 mph|**Data:**  <br>• Ford  <br>• Blue  <br>• 60 mph|
|**Behaviors (What it does):**  <br>• Accelerate()  <br>• Brake()|**Actions:**  <br>• Can drive and stop|**Actions:**  <br>• Can drive and stop|

---

🌟 The 4 Pillars of OOP

Every standard OOP language relies on four fundamental concepts. Think of these as the rules that make OOP so powerful:

- **Encapsulation (Data Hiding):** Wrapping data and actions together inside an object, and hiding the inner workings from the outside. _Analogy:_ You press the gas pedal to make a car move. You don't need to know how the engine burns fuel under the hood to drive it.
- **Inheritance (Reusability):** Creating a new class based on an existing class to save time and reuse code. _Analogy:_ A `SportsCar` class can inherit everything from a standard `Car` class, but add special features like a `TurboBoost()` button.
- **Polymorphism (Many Forms):** Allowing different objects to respond to the same command in their own unique way. _Analogy:_ If you tell a `Dog` object and a `Cat` object to `MakeSound()`, the dog says "Bark" and the cat says "Meow". The command is the same, but the result fits the specific object.
- **Abstraction (Simplification):** Hiding complex details and showing only the essential features. _Analogy:_ A smartphone screen displays a simple button to take a photo, hiding the millions of complex calculations the camera sensor is doing.

lets try creating and object for pens and with standard blueprint with he help of class 

```
public class OOPs{
    public static void main(String args[]){
      Pen p = new Pen();
      p.setColor("red");
      p.setTip(5);  
      p.getColor();
      p.getTip();
      System.out.println();
    }
}

class Pen{
    //  Properties 
	String color;  // default is set to public 
	int tip;
	
	void setColor(String newColor){
	    color = newColor;
	}
	
	void setTip(int newTip){
		tip = newTip;
	}

    void getColor(){
        System.out.println(color);
    }
    void getTip(){
        System.out.println(tip);
    }
}
```

# Access Modifiers 

🔑 What are Access Modifiers?

**Access modifiers** are ==keywords that act like **security guards** for your code==. They control who is allowed to see or change the properties (data) and behaviors (actions) inside your class.

Without them, anyone could mess with the internal parts of your object, which can cause bugs and security issues.

---

🚪 The Three Main Security Levels

Imagine your object is a **House**. Here is how the three most common access modifiers protect it:

- **Public (The Front Yard):** Anyone can see it and walk into it. Any part of your program can access public data.
- **Private (The Safe/Vault):** Only people _inside_ the house (the class itself) can look into it or open it. The outside world doesn't even know the combination.
- **Protected (The Family Living Room):** Only the family members (the class itself and its **children/subclasses**) can access it. Strangers are kept out.

---

💻 A Simple Example (Python Concept)

Let's look at a **Bank Account** class. We want to protect the balance so people can't just change it to a million dollars without depositing real money.

_Note: Different programming languages use different words (like `public` or `private`), but the concept is exactly the same._

python

```
public class BankAccount {
    // PUBLIC: Anyone can see and change the owner's name.
    public String owner;       
    
    // PRIVATE: Hidden from the outside world.
    private double balance;    

    // Constructor: This initializes the object when it is created
    public BankAccount(String ownerName, double startingBalance) {
        this.owner = ownerName;
        this.balance = startingBalance;
    }

    // A PUBLIC action that lets people safely change the private balance
    public void deposit(double amount) {
        if (amount > 0) {
            this.balance += amount;
            System.out.println(this.owner + " deposited $" + amount);
        }
    }

    // A PUBLIC action that lets people safely see the balance without changing it
    // Note: By Java convention, we name this 'getBalance'
    public double getBalance() {
        return this.balance;
    }
}
```

How it works in practice:

- **Allowed:** `my_account.deposit(50)`
    - _Why?_ You are using the official public door to add money safely.
- **Allowed:** `my_account.check_balance()`
    - _Why?_ You are asking the bank clerk nicely to show you the number.
- **❌ NOT Allowed / Blocked:** `my_account.__balance = 1000000`
    - _Why?_ The computer will give you an error. You are trying to break into the private vault directly from the outside!

![[Pasted image 20260919194710.png]]

Therefore this way we make sure certain properties can be private and accessible to only appropriate users or class.
# Getter & Setters

Getter and setters are the conventions function that can be created for any objects that we are creating.

Get : To return 
Set : to modify the value 

**this** : this keyword is used to refer to the current object.
## What are Getters and Setters?

**Getters** and **Setters** are special public functions used to safely look at (get) or change (set) the value of a hidden, private variable.

Instead of letting the outside world touch your private data directly, you put a **Getter** and a **Setter** at the door.

- **The Getter:** A function that simply **returns** the private value. (Like asking a bank teller, _"Can you tell me my balance?"_)
    
- **The Setter:** A function that **updates** the private value, but usually checks it first to make sure it makes sense. (Like giving money to a teller and saying, _"Add this to my balance if the bill isn't fake."_)

---

🛠 Why do we use them? (The Control Room)

If you make a variable public, anyone can set it to a ridiculous value. For example, someone could set a person's `age` to `-50` or a car's `speed` to `999999`.

Setters act as a **filter** or **validation rule** to stop bad data before it ruins your program.

---

💻 Code Example (Java Style)

Java is the most famous language for using traditional getter and setter conventions. Here is how a `Person` class uses them to protect an `age` variable:

java

```
public class Person {
    // 1. The variable is PRIVATE (hidden from the outside world)
    private int age;

    // 2. The GETTER function (Convention: starts with "get")
    public int getAge() {
        return this.age; // Just passes the value out safely
    }

    // 3. The SETTER function (Convention: starts with "set")
    public void setAge(int newAge) {
        // Validation: Make sure the age makes sense before saving it!
        if (newAge >= 0 && newAge <= 120) {
            this.age = newAge; 
        } else {
            System.out.println("Error: Invalid age entered!");
        }
    }
}
```

How you use it in the program:

java

```
Person user = new Person();

// ❌ This will cause a compiler error because 'age' is private:
// user.age = -50; 

//  Using the Setter with bad data:
user.setAge(-50); // Prints: "Error: Invalid age entered!" (The age doesn't change)

//  Using the Setter with good data:
user.setAge(25);  // Works perfectly!

// 🔍 Using the Getter to see the value:
System.out.println(user.getAge()); // Prints: 25
```

Naming Conventions

By standard programming convention across almost all languages:

- **Getters** always start with the word **`get`** followed by the variable name with a capital letter (e.g., `getSalary()`, `getName()`).
- **Setters** always start with the word **`set`** followed by the variable name with a capital letter (e.g., `setSalary()`, `setName()`).

# Encapsulation 

Encapsulation is defined as the wrapping up of data & methods under a single unit . It also implements data hiding.
## Encapsulation in Java

In Java, Encapsulation is ==the practice of hiding a class's data (fields) from the outside world and making it accessible _only_ through public methods==.

Java is built from the ground up to support OOP, and it achieves encapsulation through a strict combination of private variables and public getter/setter methods.

---
##  How Encapsulation is Performed in Java (The 3 Steps)

To properly encapsulate a class in Java, you follow three standard steps:

1. Declare the class variables as `private`. This completely blocks outside code from accessing or changing the variables directly.
2. Provide a public `getter` method to read the variable value.
3. Provide a public `setter` method to modify the variable value safely with validation rules.

---
##  Complete Java Code Example

Here is a fully encapsulated `Employee` class. We want to protect the `salary` variable so nobody can set a negative salary.

```java
public class Employee {
    // Step 1: Make the variable PRIVATE. 
    // No other class can touch this directly.
    private double salary;

    // Step 2: Provide a public GETTER method
    public double getSalary() {
        return this.salary;
    }

    // Step 3: Provide a public SETTER method with safety checks
    public void setSalary(double newSalary) {
        // Enforce a business rule: Salary cannot be negative
        if (newSalary >= 0) {
            this.salary = newSalary;
        } else {
            System.out.println("Error: Salary cannot be negative!");
        }
    }
}
```

## How it works in the Main program:

```java
public class Main {
    public static void main(String[] args) {
        Employee emp = new Employee();

        // ❌ BLOCKED: This will cause a compile-time error.
        // emp.salary = -5000; 

        // 🛑 Trying to set a negative salary using the setter
        emp.setSalary(-5000); 
        // Output: Error: Salary cannot be negative!

        // ✅ Setting a valid salary using the setter
        emp.setSalary(65000.00);

        // 🔍 Reading the value using the getter
        System.out.println("Employee Salary: $" + emp.getSalary());
        // Output: Employee Salary: $65000.0
    }
}
```

---

##  The Java Keyword to Remember: `this`

Notice the use of `this.salary = newSalary;` inside the setter. In Java, `this` is a keyword that refers to the current object you are working inside of. It tells Java, _"Take the `newSalary` given to this method, and save it into the `salary` variable belonging to this specific instance of the Employee class."_

In Java, **a class is the container** that lets you perform encapsulation. It acts as the protective outer shell that bundles your data (variables) and actions (methods) together into a single package.

By using a class, you gain the power to place `private` locks on your data and create `public` doors (getters and setters) to control exactly how that data is used. Without the class structure, encapsulation wouldn't be possible.
# Constructors 


Constructors is a special method which is invoke automatically at the time of object creation.

- Constructors have the same name as class or structure.
- Constructors don't have a return type. (Not even void)
- Constructors are only called once ; at object creation 
- Memory allocation happens when constructor is called .

#### What is a Constructor?

A **Constructor** is ==a special block of code inside a class that is automatically called **the exact moment you create a new object**==.

Think of it as the **assembly line worker** for your class blueprint. Its main job is to set up the starting data (initialize variables) so the object is instantly ready to use.

---

#### Rules of a Java Constructor

1. **Same Name:** It must have the exact same name as the class.
2. **No Return Type:** It does not have a return type (not even `void`).
3. **Triggered by `new`:** It executes automatically when you use the `new` keyword.

---

#### A Short & Simple Java Example

Let's look at a `Dog` class. When we create a new dog object, we want to give it a name and an age right away.

java

```
public class Dog {
    // 1. Instance variables
    public String name;
    public int age;

    // 2. THE CONSTRUCTOR (Same name as class, no return type)
    public Dog(String dogName, int dogAge) {
        this.name = dogName; // Saves the given name into the object
        this.age = dogAge;   // Saves the given age into the object
        System.out.println(dogName + " has been created!");
    }
}
```

#### What happens if you don't write a constructor?

If you forget to write one, Java automatically creates a hidden, empty **Default Constructor** for you behind the scenes. It takes no arguments and sets numbers to `0` and text to `null`

# Types of Constructors 

1. Non - Parameterized 
2. Parameterized 
3. Copy constructor

In Java, there are three main types of constructors you will use. Each serves a different purpose depending on how much information you have when creating a new object.

---
## 1. Default Constructor (The Automated Worker)

If you do not write any constructor in your class, Java automatically builds an empty one behind the scenes. It takes no inputs and sets all your variables to their default values (numbers become `0`, text becomes `null`).

```java
public class Smartphone {
    public String brand; // Defaults to null
    public int storage;  // Defaults to 0

    // (No constructor code is written here! Java provides the default one automatically)
}
```

How to use it:

```java
// Java calls the hidden default constructor
Smartphone phone = new Smartphone(); 
System.out.println(phone.brand); // Prints: null
```

---
## 2. No-Argument Constructor (The Preset Constructor)

This is a constructor that you write yourself that explicitly takes no inputs, but instead sets up your object with default fallback values that you choose.

```java
public class Coffee Cup {
    public String size;
    public String type;

    // No-Argument Constructor
    public CoffeeCup() {
        this.size = "Medium";     // Preset default size
        this.type = "Regular";    // Preset default type
    }
}
```

How to use it:

```java
// Instantly creates a standard Medium Regular coffee
CoffeeCup myCoffee = new CoffeeCup(); 
System.out.println(myCoffee.size); // Prints: Medium
```

---

## 3. Parameterized Constructor (The Custom Constructor)

This is the most common type. It accepts inputs (parameters) so you can pass custom data to the object at the exact moment you create it.

```java
public class VideoGame {
    public String title;
    public double price;

    // Parameterized Constructor
    public VideoGame(String gameTitle, double gamePrice) {
        this.title = gameTitle;
        this.price = gamePrice;
    }
}
```

How to use it:

```java
// You pass the exact details you want right into the parentheses
VideoGame game1 = new VideoGame("Minecraft", 29.99);
VideoGame game2 = new VideoGame("Elden Ring", 59.99);

System.out.println(game1.title + " costs $" + game1.price); // Minecraft costs $29.99
```

---

## 🔥 Pro Tip: Constructor Overloading (Mixing and Matching)

You can actually put both a No-Argument constructor and a Parameterized constructor inside the _same_ class. Java is smart enough to know which one to run based on whether you pass information inside the `new ClassName()` parentheses or leave them empty!

A **Copy Constructor** is ==a special constructor used to **create a new object by copying an existing object of the same class**==.

Think of it like a **"Clone" button**. Instead of setting every variable manually for a new object, you simply hand the constructor an existing object and say, _"Make me an exact duplicate of this one."_

Unlike languages like C++, **Java does not provide a default copy constructor**. If you want one, you have to write it yourself. 

Default we need to create this constructor explicitly cause java never provide us with one 


```
class Student {
    public String name;
    public int grade;

    // 1. Regular Constructor (To create the first/original student)
    public Student(String studentName, int studentGrade) {
        this.name = studentName;
        this.grade = studentGrade;
    }

    // 2. EXPLICIT COPY CONSTRUCTOR (Takes another Student object as input)
    public Student(Student otherStudent) {
        this.name = otherStudent.name;   // Copy the name from the other student
        this.grade = otherStudent.grade; // Copy the grade from the other student
    }
}

public class Main {
    public static void main(String[] args) {
        // Step 1: Create the original student object
        Student original = new Student("Rahul", 10);

        // Step 2: Create a clone using our explicit Copy Constructor
        Student clone = new Student(original);

        // Step 3: Print out values to verify they are identical copies
        System.out.println("Original: " + original.name + ", Grade: " + original.grade);
        System.out.println("Clone:    " + clone.name + ", Grade: " + clone.grade);

        // Step 4: Prove they are independent! Changing the clone won't affect the original.
        clone.name = "Amit";
        System.out.println("\n--- After changing the clone's name ---");
        System.out.println("Original Name: " + original.name); // Stays "Rahul"
        System.out.println("Clone Name:    " + clone.name);    // Becomes "Amit"
    }
}
```

---
## Constructor Overloading 

What is Constructor Overloading?

**Constructor Overloading** is ==a technique that allows a class to have **more than one constructor**, as long as each constructor has a **different list of inputs (parameters)**==.

Think of it like ordering a pizza:

- **Option A:** You order a default pizza (No inputs → Java gives you a plain cheese pizza).
- **Option B:** You specify just the size (1 input → Java gives you a Medium cheese pizza).
- **Option C:** You specify the size and custom toppings (2 inputs → Java gives you a Large Pepperoni pizza).

Java is smart enough to know exactly which constructor to run based on **the number, types, or order of the data** you pass inside the `new ClassName(...)` parentheses.

---

💻 A Clear Java Example

Let's look at a `User` profile class. Sometimes a user signs up with both a name and an email, and sometimes they only want to provide a name. We can handle both situations using overloaded constructors.

java

```
public class User {
    public String username;
    public String email;

    // Constructor 1: Takes NO arguments (Sets up default guest profile)
    public User() {
        this.username = "Guest";
        this.email = "Not Provided";
    }

    // Constructor 2: Takes ONE argument (If they only provide a username)
    public User(String name) {
        this.username = name;
        this.email = "Not Provided";
    }

    // Constructor 3: Takes TWO arguments (If they provide a username AND an email)
    public User(String name, String emailAddress) {
        this.username = name;
        this.email = emailAddress;
    }
}
```


# Shallow & Deep Copy 

The Core Issue: Shallow Copy vs. Deep Copy

When a class contains reference types—like **Arrays** or other **Objects**—a standard, straightforward copy constructor creates a **Shallow Copy** by default. This causes ==a massive bug where the original object and the copied object end up **sharing the same inner array or object in memory**==.

If the cloned object modifies its copy of the array, the original object's array changes too!

---

💻 The Problem in Code (Shallow Copy Bug)

Let's look at a `Team` class that holds an array of player names. If we copy it naively, look at what goes wrong:

java

```
class Team {
    public String teamName;
    public String[] players; // ⚠️ Reference Type (Array)

    // Standard Constructor
    public Team(String teamName, String[] players) {
        this.teamName = teamName;
        this.players = players;
    }

    // ❌ BAD COPY CONSTRUCTOR (Shallow Copy)
    public Team(Team otherTeam) {
        this.teamName = otherTeam.teamName;
        this.players = otherTeam.players; // ⚠️ BUG: Both teams now point to the EXACT same array!
    }
}
```

What happens when you run this?

java

```
public class Main {
    public static void main(String[] args) {
        String[] originalPlayers = {"Alice", "Bob"};
        Team team1 = new Team("Alpha", originalPlayers);

        // Clone team1 using the bad copy constructor
        Team team2 = new Team(team1);

        // 💥 THE ISSUE: team2 changes its first player...
        team2.players[0] = "Charlie";

        // Let's check team1 (the original)
        System.out.println(team1.players[0]); // 😱 Prints: "Charlie"! 
    }
}
```


**Why did this happen?** Because `team2.players = otherTeam.players` didn't duplicate the array; it just copied the _memory address_ (the pointer) of the array. You have two team objects, but only **one** shared list of players in your computer's memory.

---

🛠️ The Solution: A Deep Copy

To fix this issue, your copy constructor must explicitly create a **brand new array** (or a brand new object) and manually copy every single item over. This is called a **Deep Copy**.

Here is how you rewrite the copy constructor to fix the bug safely:

java

```
    //  GOOD COPY CONSTRUCTOR (Deep Copy)
    public Team(Team otherTeam) {
        this.teamName = otherTeam.teamName;
        
        // 1. Create a brand new array of the exact same size
        this.players = new String[otherTeam.players.length];
        
        // 2. Loop through and copy each individual element manually
        for (int i = 0; i < otherTeam.players.length; i++) {
            this.players[i] = otherTeam.players[i];
        }
    }
```


Now, `team1` and `team2` each own their own independent arrays. Changing a player on `team2` will leave `team1` completely safe and untouched!

# Destructors 

Destructors in Java: The Short Answer

Strictly speaking, **Java does not have destructors**.

Unlike languages like C++, Java manages memory automatically, so it doesn't provide a direct `~ClassName()` destructor mechanism.

Historically, Java had a method called `finalize()` that was intended to act like a destructor, but it caused massive performance issues and bugs. It was **deprecated** (marked for removal) in Java 9 and completely disabled/removed in recent Java versions.

---

🧱 Why Aren't Destructors Used in Java?

Java relies on a built-in background assistant called the **Garbage Collector (GC)**.

1. **Automatic Memory Allocation:** When your code finishes using an object, the Garbage Collector identifies it as "trash" and frees up the memory automatically. You never have to manually delete an object.
2. **Unpredictable Timing:** The Garbage Collector runs on its own schedule. If Java allowed a destructor method, you would have no idea _when_ it would actually execute. It could run minutes after the object died, or not at all.

---

🛠️ What Java Uses Instead: The Modern Solution

Even though Java cleans up _memory_ automatically, it cannot automatically close external things like **open files, database connections, or network sockets**. If you leave these open, your system will slow down or crash.

Instead of destructors, modern Java uses an interface called **`AutoCloseable`** combined with a code block called **`try-with-resources`**. This ensures your resources are destroyed and cleaned up **instantly** the moment you are done with them.

---

💻 A Simple Java Example (The Destructor Replacement)

Here is how you achieve the exact behavior of a destructor in Java using modern, safe conventions.

java

```
import java.io.Closeable;

// We implement Closeable (which extends AutoCloseable)
class SafeFile implements Closeable {
    
    // 1. Constructor: Runs when the object is created
    public SafeFile() {
        System.out.println("File opened successfully!");
    }

    // 2. The "Destructor" Replacement: Runs automatically to clean up resources
    @Override
    public void close() {
        System.out.println("File closed safely. Resources cleared!");
    }
}

public class Main {
    public static void main(String[] args) {
        
        // This 'try-with-resources' block manages the object's lifecycle
        try (SafeFile file = new SafeFile()) {
            System.out.println("Reading data from the file...");
            // Object is alive and working inside this block
        } 
        // 💥 The moment the try block ends, Java AUTOMATICALLY calls file.close()
        
        System.out.println("Program continues running outside the block.");
    }
}
```

📋 Output of this program:

text

```
File opened successfully!
Reading data from the file...
File closed safely. Resources cleared!
Program continues running outside the block.
```

🔍 Why this is superior:

You don't have to wait for the unpredictable Garbage Collector to run. The second the program leaves the `try` block's curly braces `{ }`, Java steps in and executes the `close()` method immediately, guaranteeing a clean and safe environment.

# Inheritance 

Inheritance is when properties & methods of base class are passed on to a derived class. 

What is Inheritance?

**Inheritance** is a mechanism in OOP that allows a **new class (Child)** to adopt all the properties (variables) and behaviors (methods) of an **existing class (Parent)**.

Instead of writing the exact same code over and over for similar objects, a child class can inherit the common features from its parent and then add its own unique twist.

- **The Rule of Thumb:** Inheritance follows an **"IS-A" relationship**. For example, a `Car` **is a** `Vehicle`. A `Dog` **is an** `Animal`.

---

🗺️ The Visual Blueprint (Diagram)

Think of it like a family tree of features. The parent class sits at the top with the core features, and the child classes branch down, gaining those features automatically while introducing their own specialized actions.

text

```
               ┌──────────────────────────┐
               │    PARENT CLASS:         │
               │    Vehicle               │
               ├──────────────────────────┤
               │ 🔹 brand                 │
               │ ⚙️ startEngine()          │
               └────────────┬─────────────┘
                            │
            ┌───────────────┴───────────────┐
            ▼                               ▼
┌───────────────────────┐       ┌───────────────────────┐
│  CHILD CLASS:         │       │  CHILD CLASS:         │
│  Car                  │       │  Bicycle              │
├───────────────────────┤       ├───────────────────────┤
│ 🟢 Inherits everything │       │ 🟢 Inherits everything │
│ ➕ adds:              │       │ ➕ adds:              │
│ 🔹 numberOfDoors      │       │ 🔹 hasBell            │
│ ⚙️ openTrunk()         │       │ ⚙️ ringBell()          │
└───────────────────────┘       └───────────────────────┘
```
---

💻 A Simple Java Example

Let's turn this real-world hierarchy into simple code. In Java, we use the keyword **`extends`** to create inheritance.

java

```
// 1. THE PARENT CLASS (Superclass)
class Vehicle {
    public String brand;

    public void startEngine() {
        System.out.println("The engine of this " + brand + " is now running.");
    }
}

// 2. THE CHILD CLASS (Subclass) inheriting from Vehicle
class Car extends Vehicle {
    public int numberOfDoors; // Unique feature just for Cars

    public void openTrunk() {
        System.out.println("The trunk is now open.");
    }
}
```

How it works in practice:

java

```
public class Main {
    public static void main(String[] args) {
        // Create an instance of the Child class
        Car myCar = new Car();

        // ✅ 1. We can access parent variables and methods!
        myCar.brand = "Toyota"; 
        myCar.startEngine(); // Output: The engine of this Toyota is now running.

        // ✅ 2. We can access the child's own unique features!
        myCar.numberOfDoors = 4;
        myCar.openTrunk();   // Output: The trunk is now open.
    }
}
```

---

🏆 Why is this useful?

Imagine you need to add a `Truck`, a `Motorcycle`, and a `Bus` to your program. Instead of writing `brand` and `startEngine()` four separate times, you write it **once** inside `Vehicle`. Every new class you create can simply `extends Vehicle` and get that code instantly for free!

## There four types of inheritance

1. Single level inheritance 
2. Multi level inheritance 
3. Hierarchical inheritance 
4. hybrid inheritance 
# Single level inheritance

What is Single Inheritance?

**Single Inheritance** is the simplest and most common form of inheritance. ==It occurs when **a single Child class inherits from exactly one Parent class**==.

Think of it like a straight line connection: One parent has one child. In Java, this means a class uses the `extends` keyword on only **one** other class.

---

🗺️ The Structure

text

```
┌────────────────────────┐
│  PARENT CLASS (Animal) │
└───────────┬────────────┘
            │
            ▼
┌────────────────────────┐
│   CHILD CLASS (Dog)    │
└────────────────────────┘
```
---

💻 Simple Java Example

Let's look at an `Animal` parent class and a `Dog` child class. The `Dog` inherits the general traits of an animal but adds its own custom action (`bark`).

java

```
// 1. THE PARENT CLASS (Superclass)
class Animal {
    public String name;

    public void eat() {
        System.out.println(name + " is eating food.");
    }
}

// 2. THE CHILD CLASS (Subclass) - Single Inheritance in action
class Dog extends Animal {
    // The Dog class automatically gets the 'name' variable and 'eat()' method
    
    public void bark() {
        System.out.println(name + " says: Woof! Woof!");
    }
}
```

How it is used in the program:

java

```
public class Main {
    public static void main(String[] args) {
        // Create an object of the child class
        Dog myDog = new Dog();

        // 1. Access the inherited variable and method from the Parent (Animal)
        myDog.name = "Buddy";
        myDog.eat();  // Output: Buddy is eating food.

        // 2. Access the unique method belonging only to the Child (Dog)
        myDog.bark(); // Output: Buddy says: Woof! Woof!
    }
}
```

---

⚠️ A Critical Rule in Java

Java **strictly limits** you to single inheritance for classes. A class **cannot** extend more than one parent class at the same time. Writing something like `class Dog extends Animal, Pet` is **illegal** in Java and will cause a compiler error.

# Multi Level inheritance 

🪜 What is Multilevel Inheritance?

**Multilevel Inheritance** happens when a class inherits from a child class, creating a **chain of inheritance**. Think of it like a family tree going through generations: ==**Grandparent → Parent → Child**==.

In this setup, the class at the bottom of the chain automatically inherits the properties and methods of **all** the classes above it.

---

🗺️ The Structure

text

```
┌───────────────────────────┐
│ GRANDPARENT CLASS (Animal)│
└─────────────┬─────────────┘
              │
              ▼
┌───────────────────────────┐
│    PARENT CLASS (Dog)     │
└─────────────┬─────────────┘
              │
              ▼
┌───────────────────────────┐
│    CHILD CLASS (Puppy)    │
└───────────────────────────┘
```

---

💻 Simple Java Example

Let's look at a three-level chain: `Animal` (Grandparent) → `Dog` (Parent) → `Puppy` (Child).

java

```
// LEVEL 1: The Grandparent Class
class Animal {
    public void eat() {
        System.out.println("This animal eats food.");
    }
}

// LEVEL 2: The Parent Class (Inherits from Animal)
class Dog extends Animal {
    public void bark() {
        System.out.println("The dog barks: Woof!");
    }
}

// LEVEL 3: The Child Class (Inherits from Dog)
class Puppy extends Dog {
    public void weep() {
        System.out.println("The puppy weeps: Yip!");
    }
}
```
How it works in practice:

java

```
public class Main {
    public static void main(String[] args) {
        // Create an object of the bottom-most class (Puppy)
        Puppy myPuppy = new Puppy();

        // ✅ Level 1: Inherited all the way from Grandparent (Animal)
        myPuppy.eat();  // Output: This animal eats food.

        // ✅ Level 2: Inherited from Parent (Dog)
        myPuppy.bark(); // Output: The dog barks: Woof!

        // ✅ Level 3: The Puppy's own unique action
        myPuppy.weep(); // Output: The puppy weeps: Yip!
    }
}
```

---

💡 Why use this?

It allows you to make your code more and more **specialized** as you move down the chain. An `Animal` is very general, a `Dog` is a specific type of animal, and a `Puppy` is a highly specific type of dog. Each step down adds more detailed behaviors without breaking or rewriting the core code above it.

# Hierarchical inheritance 

What is Hierarchical Inheritance?

**Hierarchical Inheritance** occurs when **one single Parent class has multiple distinct Child classes**. 

Think of it like a family where one parent has two or three children. All the children inherit the exact same traits from that one parent, but each child goes on to develop their own unique hobbies and skills independent of their siblings. 

---

🗺️ The Structure

text

```
               ┌───────────────────────────┐
               │    PARENT CLASS (Animal)  │
               └─────────────┬─────────────┘
                             │
            ┌────────────────┴────────────────┐
            ▼                                 ▼
┌───────────────────────┐         ┌───────────────────────┐
│   CHILD 1 (Dog)       │         │   CHILD 2 (Cat)       │
└───────────────────────┘         └───────────────────────┘
```

---

💻 Simple Java Example

Let's look at an `Animal` parent class. Both `Dog` and `Cat` are animals, so they both inherit the core `eat()` function. However, a dog shouldn't meow and a cat shouldn't bark, so they keep their unique voices separate. 

java

```
// 1. THE SINGLE PARENT CLASS
class Animal {
    public void eat() {
        System.out.println("This animal is eating food.");
    }
}

// 2. CHILD CLASS 1 (Extends Animal)
class Dog extends Animal {
    public void bark() {
        System.out.println("The dog says: Woof!");
    }
}

// 3. CHILD CLASS 2 (Extends Animal)
class Cat extends Animal {
    public void meow() {
        System.out.println("The cat says: Meow!");
    }
}
```

How it is used in the program: 

java

```
public class Main {
    public static void main(String[] args) {
        // Create objects of both distinct child classes
        Dog myDog = new Dog();
        Cat myCat = new Cat();

        // ✅ Both children can use the common parent function
        myDog.eat(); // Output: This animal is eating food.
        myCat.eat(); // Output: This animal is eating food.

        // ✅ Each child uses its own unique function
        myDog.bark(); // Output: The dog says: Woof!
        myCat.meow(); // Output: The cat says: Meow!

        // ❌ ERROR: Siblings cannot access each other's unique features!
        // myDog.meow();  <-- This will break and cause a compilation error.
    }
}
```

---

🤝 Quick Summary of the 3 Inheritances We Covered

|Type|Connection Style|Real-World Analogy|
|---|---|---|
|**Single**|One Parent<br><br>![](data:image/gif;base64,R0lGODlhAQABAIAAAP///wAAACH5BAEAAAAALAAAAAABAAEAAAICRAEAOw==)<br><br>→right arrow<br><br>→<br><br>One Child|Father<br><br>![](data:image/gif;base64,R0lGODlhAQABAIAAAP///wAAACH5BAEAAAAALAAAAAABAAEAAAICRAEAOw==)<br><br>→right arrow<br><br>→<br><br>Son|
|**Multilevel**|Chain of classes|Grandfather<br><br>![](data:image/gif;base64,R0lGODlhAQABAIAAAP///wAAACH5BAEAAAAALAAAAAABAAEAAAICRAEAOw==)<br><br>→right arrow<br><br>→<br><br>Father<br><br>![](data:image/gif;base64,R0lGODlhAQABAIAAAP///wAAACH5BAEAAAAALAAAAAABAAEAAAICRAEAOw==)<br><br>→right arrow<br><br>→<br><br>Son|
|**Hierarchical**|One Parent<br><br>![](data:image/gif;base64,R0lGODlhAQABAIAAAP///wAAACH5BAEAAAAALAAAAAABAAEAAAICRAEAOw==)<br><br>→right arrow<br><br>→<br><br>Multiple Children|One Father<br><br>![](data:image/gif;base64,R0lGODlhAQABAIAAAP///wAAACH5BAEAAAAALAAAAAABAAEAAAICRAEAOw==)<br><br>→right arrow<br><br>→<br><br>Multiple Siblings|

Now that we have covered how classes share structure, would you like to see how a child class can completely change the way a parent function works using **Method Overriding**, or should we jump into **Polymorphism**?

# Hybrid Inheritance 

What is Hybrid Inheritance?

**Hybrid Inheritance** is ==a combination of **two or more types of inheritance** (such as Single, Multilevel, or Hierarchical) within a single program==.

Think of it like a complex family tree that mixes different kinds of relationships. For example, a grandfather passing traits down to a father and uncle (Hierarchical), and then the father passing traits down to a son (Single).

---

🚨 The Big Java Problem: The Diamond Problem

In languages like C++, you can combine types of inheritance freely. However, **Java does not support Hybrid Inheritance using regular classes**.

The reason is a famous issue called **The Diamond Problem**. Look at this structure:

text

```
       ┌───────────────┐
       │   Class A     │  (Grandparent)
       └───────┬───────┘
       ┌───────┴───────┐
       ▼               ▼
┌───────────────┐     ┌───────────────┐
│   Class B     │     │   Class C     │  (Parents)
└───────┬───────┘     └───────┬───────┘
       └───────┬───────┘
               ▼
       ┌───────────────┐
       │   Class D     │  (Child trying to inherit from both B and C)
       └───────────────┘
```

If Class A has a method called `print()`, and both Class B and Class C modify it in their own ways, **Class D cannot inherit from both B and C at the same time.** Java wouldn't know which version of `print()` Class D should use!

Because of this confusion, Java completely bans a class from extending more than one parent (`class D extends B, C` is **illegal**).

---

🛠️ The Solution: How Java achieves Hybrid Inheritance

Java solves this limitation by using **Interfaces** instead of regular classes. A Java class can only `extends` **one** parent class, but it can `implements` **multiple** interfaces.

Here is a clean, realistic example of Hybrid Inheritance in Java mixing **Hierarchical** and **Multiple** inheritance models using interfaces.

💻 Simple Java Code Example

Imagine a game where we have a general `Hero` class, and then specific traits like `Flyer` and `Swimmer`.

java

```
// 1. The Grandparent Class
class Hero {
    public void attack() {
        System.out.println("The hero attacks!");
    }
}

// 2. Interfaces representing special abilities
interface Flyer {
    void fly();
}

interface Swimmer {
    void swim();
}

// 3. HYBRID INHERITANCE: SuperHero extends ONE class and implements MULTIPLE interfaces
class SuperHero extends Hero implements Flyer, Swimmer {
    
    // Implement the fly behavior
    public void fly() {
        System.out.println("Flying high in the sky!");
    }

    // Implement the swim behavior
    public void swim() {
        System.out.println("Swimming fast underwater!");
    }
}
```

How it works in the program:

java

```
public class Main {
    public static void main(String[] args) {
        SuperHero aquaman_with_wings = new SuperHero();

        // ✅ Inherited from the Parent Class (Hero)
        aquaman_with_wings.attack(); // Output: The hero attacks!

        // ✅ Inherited from the Flyer Interface
        aquaman_with_wings.fly();    // Output: Flying high in the sky!

        // ✅ Inherited from the Swimmer Interface
        aquaman_with_wings.swim();   // Output: Swimming fast underwater!
    }
}
```

There also one more type of inheritance known as multiple inheritance but in java we don't have the direct provision to implement them they are implemented with the help of interfaces .

# Polymorphism 

There are two types of polymorphism in java 

1. Compile Time polymorphism 
		Method Overloading 
2. Run Time polymorphism 
		Method Overriding 


What is Polymorphism?

**Polymorphism** comes from two Greek words: _Poly_ (many) and _Morphs_ (forms). In OOP, it means **the ability of an action or a method to behave differently depending on the object performing it**.

- **Real-world analogy:** Think of the word **"Play"**.
    - If a musician hears "play", they pick up an instrument.
    - If an actor hears "play", they act on a stage.
    - If a gamer hears "play", they turn on a video game console.  
        The _command_ ("play") is exactly the same, but the _action_ changes based on who is doing it.

In Java, polymorphism is split into two distinct types based on **when** the decision is made by the computer: **Compile-Time** and **Runtime**.

---

1. Compile-Time Polymorphism (Static Binding)

This type is handled by the Java compiler while you are writing your code. It is achieved using **Method Overloading**—when a class has multiple methods with the **same name but different input parameters**.

### Method Overloading has its two types 

1. Same function with same type with different in numbers of parameters .  
2. Same function with different types with same numbers of parameters .

Java knows exactly which method to execute by looking at the data arguments you pass inside the parentheses.

💻 Code Example:

java

```
class Calculator {
    // Version 1: Adds TWO numbers
    public int add(int a, int b) {
        return a + b;
    }

    // Version 2: Adds THREE numbers (Same name, different inputs!)
    public int add(int a, int b, int c) {
        return a + b + c;
    }
}

public class Main {
    public static void main(String[] args) {
        Calculator calc = new Calculator();
        
        // The compiler figures out which method to map BEFORE the program runs
        System.out.println(calc.add(5, 10));     // Calls Version 1. Output: 15
        System.out.println(calc.add(5, 10, 20)); // Calls Version 2. Output: 35
    }
}
```

---

2. Runtime Polymorphism (Dynamic Binding)

This type is evaluated while the program is **actively running**, not during compilation. It is achieved using **Method Overriding** combined with **Inheritance**.

This happens when a Child class provides its own specific version of a method that is already defined in its Parent class.

💻 Code Example:

java

```
// Parent Class
class Animal {
    public void makeSound() {
        System.out.println("The animal makes a sound");
    }
}

// Child Class 1
class Dog extends Animal {
    @Override
    public void makeSound() {
        System.out.println("The dog barks: Woof! Woof!");
    }
}

// Child Class 2
class Cat extends Animal {
    @Override
    public void makeSound() {
        System.out.println("The cat meows: Meow!");
    }
}
```

How Java decides at Runtime:

java

```
public class Main {
    public static void main(String[] args) {
        // We create a general Animal reference pointing to a specific Dog object
        Animal myAnimal = new Dog(); 
        
        // At compile time, Java only checks if Animal has a 'makeSound' method (it does).
        // At runtime, Java sees it's actually a Dog and triggers the Dog's version!
        myAnimal.makeSound(); // Output: The dog barks: Woof! Woof!

        // Changing the reference to point to a Cat object
        myAnimal = new Cat();
        myAnimal.makeSound(); // Output: The cat meows: Meow!
    }
}
```
---

📊 Quick Comparison Summary

|Feature|Compile-Time Polymorphism|Runtime Polymorphism|
|---|---|---|
|**Achieved Via**|Method Overloading|Method Overriding|
|**When it resolves**|During compilation (Static binding)|While running (Dynamic binding)|
|**Requirements**|Same class, different parameters|Inheritance hierarchy, same method signature|
|**Speed**|Faster execution (already mapped)|Slightly slower overhead (mapped on the fly)|

# Method Overloading 

Multiple functions with the same name but different parameters

What is Method Overloading?

**Method Overloading** is a feature in Java that ==allows a class to have **more than one method with the exact same name**, as long as their **input parameters are different**== (different number of arguments, different data types, or a different order of types).

It is the secret behind **Compile-Time Polymorphism**. Instead of forcing you to invent awkward new names for functions that do essentially the same job (like `addInt()`, `addDouble()`, `addThreeNumbers()`), you just name them all `add()`. Java automatically figures out which one you want to use by looking at the values you put inside the parentheses!

---

💻 A Simple Java Example

Let's look at a `Printer` class. We want it to be able to print numbers, text, or multiple pieces of information without changing the method name.

java

```
class Printer {
    
    // Version 1: Takes ONE String argument
    public void printInfo(String text) {
        System.out.println("Printing text: " + text);
    }

    // Version 2: Takes ONE Integer argument (Same name, different data type!)
    public void printInfo(int number) {
        System.out.println("Printing number: " + number);
    }

    // Version 3: Takes TWO arguments (Same name, different number of parameters!)
    public void printInfo(String text, int number) {
        System.out.println("Printing combination: " + text + " with ID " + number);
    }
}
```


How it works in the program:

java

```
public class Main {
    public static void main(String[] args) {
        Printer machine = new Printer();

        // Java checks the inputs and automatically matches them to the correct version!
        
        machine.printInfo("Hello World");     // Triggers Version 1
        // Output: Printing text: Hello World

        machine.printInfo(404);               // Triggers Version 2
        // Output: Printing number: 404

        machine.printInfo("Error Code", 500); // Triggers Version 3
        // Output: Printing combination: Error Code with ID 500
    }
}
```

---

⚠️ The Golden Rule of Overloading

For Java to tell your overloaded methods apart, their **signatures must be unique**.

Changing the **return type** (e.g., changing `public void` to `public int`) **does not count** as overloading. If two methods have the exact same name and inputs, Java will throw a compiler error even if one returns an integer and the other returns nothing, because it wouldn't know which one to run when you call it!

# Method Overriding 

Parent and child classes both contain the same function with a different definition 

What is Method Overriding?

**Method Overriding** ==occurs when a **Child class provides its own specific implementation** for a method that it has already inherited from its **Parent class**==.

Think of it like upgrading a recipe. Your parents pass down a classic recipe for a cake (Inheritance). You use the exact same name for the cake, but you rewrite the instructions to add extra chocolate and modern baking steps. You have **overridden** the original family recipe.

It is the driving force behind **Runtime Polymorphism**. It allows a program to execute a child class's customized actions even if the object is being referred to through a general parent type variable.

---

💻 A Simple Java Example

Let's look at a parent class called `Payment` and a child class called `CreditCardPayment`. All payments can be processed, but credit cards require extra validation steps.

java

```
// 1. THE PARENT CLASS
class Payment {
    public void process() {
        System.out.println("Processing a standard payment...");
    }
}

// 2. THE CHILD CLASS
class CreditCardPayment extends Payment {
    
    // The @Override annotation tells Java we are replacing the parent's version
    @Override
    public void process() {
        System.out.println("Validating card digits... Processing credit card payment safely!");
    }
}
```

How it works in the program:

java

```
public class Main {
    public static void main(String[] args) {
        // Example A: Standard parent object calls the parent method
        Payment normalPayment = new Payment();
        normalPayment.process(); 
        // Output: Processing a standard payment...

        // Example B: The child object overrides the method
        Payment cardPayment = new CreditCardPayment();
        cardPayment.process(); 
        // Output: Validating card digits... Processing credit card payment safely!
    }
}
```

---

⚖️ The Critical Rules of Overriding

To successfully override a method in Java, you must follow these rules:

1. **Exact Match:** The method in the child class must have the **exact same name, same input parameters, and same return type** as the parent method.
2. **Inheritance Required:** You cannot override a method within the same class; it must be between a Parent and a Child class.
3. **Keyword Check:** You **cannot** override methods that are marked as `static` or `final` in the parent class.

---

📊 Quick Recapitulation: Overloading vs. Overriding

To ensure these two terms never trip you up, think of them like this:

|Feature|Method Overloading (Compile-Time)|Method Overriding (Runtime)|
|---|---|---|
|**Location**|Happens inside the **same class**.|Happens across **different classes** (Parent & Child).|
|**Method Name**|Must be the **same**.|Must be the **same**.|
|**Parameters**|Must be **different**.|Must be the **exact same**.|

# Packages in Java

Packages is a group of similar types of classes , interfaces and sub-packages.

What is a Package?

A **Package** in Java is simply ==a **folder** used to group related classes, interfaces, and sub-folders together==.

Think of your computer's operating system: you don't throw every single document, photo, and song onto your desktop. You organize them into folders like _"Music"_, _"Tax_2026"_, or _"Photos"_. In the same way, Java uses packages to keep massive codebases clean and organized.

---

🛠️ Why do we use Packages?

1. **Avoid Name Conflicts:** You cannot have two classes named `User` in the same folder. However, you _can_ have `company.admin.User` and `company.website.User` inside two different packages.
2. **Better Organization:** It makes finding and maintaining your files much easier.
3. **Access Control:** Packages act as a security layer. You can hide certain classes or methods so that only other classes _inside the same package_ can use them.

---

🧭 The Two Categories of Packages

A. Built-in Packages (From Java itself)

Java comes with thousands of pre-written classes organized into packages. You use the **`import`** keyword at the top of your file to pull them in.

- `java.util`: Contains utility classes like `Scanner` (for user input) or `ArrayList`.
- `java.lang`: Contains core classes like `System` and `String`. _(Java automatically imports this one for you; you don't have to write it!)_

B. User-Defined Packages (Created by You)

You can create your own packages to structure your software.

---

💻 Simple Step-by-Step Example

Step 1: Create the Package and Class

To put a class inside a package, you must write the **`package`** keyword as the **very first line** of your code.

Let's say we create a folder named `utilities` on our computer, and inside it, we place a file called `Calculator.java`:

java

```
package utilities; // 📁 This tells Java this file belongs in the 'utilities' folder

public class Calculator {
    public int add(int a, int b) {
        return a + b;
    }
}
```

Step 2: Use the Package in another file

Now, let's say we are working on our main file (`Main.java`) which is sitting outside that folder. To use our `Calculator`, we have to **import** it:

java

```
import utilities.Calculator; // 🔍 Pulling in the custom class we created

public class Main {
    public static void main(String[] args) {
        Calculator calc = new Calculator(); // Works perfectly now!
        System.out.println("Result: " + calc.add(10, 5)); 
    }
}
```

---

💡 Pro Naming Convention Rule

In the professional world, package names are written in **all lowercase** and usually mirror a reversed website domain to ensure they are globally unique.

- Example: If your company website is `myawesomegame.com`, your package names will start with `com.myawesomegame.core`, `com.myawesomegame.ui`, etc.

# Abstraction 

Hiding all the necessary details and showing only the important parts to the user. 
Abstraction is achieved with the help of two things as shown below : In short abstraction is to give an idea about something not the actual implementation.

1. Abstract Classes 
2. Interface 

What is Abstraction?

**Abstraction** is ==the process of **hiding the complex internal details** of how something works and showing only the **essential features** you need to interact with it==.

Think of it like **driving a car**:

- To drive, you only need to know how to use the steering wheel, the gas pedal, and the brake. This is the **simple interface**.
- You _don't_ need to know how the engine burns fuel, how the transmission changes gears, or how the brake fluid pressure works under the hood. Those **complex implementation details** are hidden from you.

In OOP, abstraction means you design your classes so that whoever uses them only sees _what_ the object does, not _how_ it does it.

---

🏆 What Do We Achieve Through Abstraction?

By hiding the messy details, abstraction gives your code three major superpowers:

- **1. Extreme Simplicity:** It makes your program much easier to understand. Other programmers don't get drowned in millions of lines of complex logic; they just use simple, clean functions.
- **2. Reduced Code Duplication:** It allows you to group common concepts together in one master blueprint, so you don't rewrite basic setup logic across different parts of your app.
- **3. Freedom to Change (Flexibility):** Because the outside world doesn't know _how_ your code works inside, you can completely change, upgrade, or rewrite the internal mechanics later without breaking anything for the user.
    - _Analogy:_ If a car manufacturer upgrades the engine from petrol to electric, the driver still uses the exact same gas pedal to go forward. The driver's experience doesn't change, even though the internal mechanics completely flipped!

---

🛠️ How Do We Achieve Abstraction in Java?

In Java, abstraction is achieved using two primary tools:

1. **Abstract Classes (Partial Abstraction):** A blueprint class that can have a mix of regular methods (with details) and abstract methods (blank methods with no instructions).
2. **Interfaces (Full Abstraction):** A pure structural contract that contains _only_ blank definitions. It forces any class that signs it to fill out the instructions from scratch.

# Abstract Classes 

1. Cannot create an instance of abstract class.
2. Can have abstraction - abstract methods 
3. Can have constructors 

What is an Abstract Class?

An **Abstract Class** is a **restricted class that cannot be used to create objects directly**. You cannot say `new Animal()` if `Animal` is abstract.

Instead, it acts strictly as a **half-finished master blueprint** for other classes to inherit from. It allows you to define a common structure for a group of related classes while forcing child classes to fill in the specific details.

An abstract class can contain two types of methods:

1. **Abstract Methods:** Blank methods that have **no body** (no code inside `{}`). They just declare a rule: _"Any child class MUST implement this action."_ [1]
2. **Regular (Concrete) Methods:** Normal methods that **do have a body** and contain shared code that all child classes can use instantly without rewriting it.

---

💻 A Simple Java Example

Let's look at a master blueprint for a `Clothing` item. Every clothing item has a brand (shared trait) and a price, but different items are washed differently.

java

```
// 1. THE ABSTRACT CLASS (The master blueprint)
abstract class Clothing {
    public String brand;
    public double price;

    // A Regular Method: Every piece of clothing displays price the same way
    public void displayPrice() {
        System.out.println(brand + " item costs: $" + price);
    }

    // An Abstract Method: It is BLANK. No curly braces!
    // Every child class MUST write its own custom version of this.
    public abstract void washInstructions();
}
```
Creating the Child Classes:

java

```
// 2. CHILD CLASS 1: Shirt
class Shirt extends Clothing {
    
    // We MUST implement the abstract method, or Java will throw an error!
    @Override
    public void washInstructions() {
        System.out.println("Shirt: Machine wash cold, tumble dry low.");
    }
}

// 3. CHILD CLASS 2: LeatherJacket
class LeatherJacket extends Clothing {
    
    @Override
    public void washInstructions() {
        System.out.println("Leather Jacket: DO NOT WASH. Dry clean only.");
    }
}
```
How it works in the Main program:

java

```
public class Main {
    public static void main(String[] args) {
        // ❌ ILLEGAL: This will cause a compiler error because Clothing is abstract!
        // Clothing item = new Clothing(); 

        // ✅ LEGAL: Create instances of the concrete child classes
        Shirt myShirt = new Shirt();
        myShirt.brand = "Nike";
        myShirt.price = 25.00;
        
        myShirt.displayPrice();      // Output: Nike item costs: $25.0
        myShirt.washInstructions();  // Output: Shirt: Machine wash cold, tumble dry low.

        LeatherJacket myJacket = new LeatherJacket();
        myJacket.brand = "Zara";
        myJacket.price = 120.00;
        
        myJacket.displayPrice();      // Output: Zara item costs: $120.0
        myJacket.washInstructions();  // Output: Leather Jacket: DO NOT WASH. Dry clean only.
    }
}
```
---

💡 Why not just use a regular class?

By making `Clothing` abstract, you prevent anyone from accidentally creating a generic "Clothing" object that doesn't exist in reality. It guarantees that every object in your program is a specific, real item (like a `Shirt` or `Jacket`) while keeping the shared code (`displayPrice`) organized in one single place.

# Interfaces 

Interface is a blueprint of a class 

1. All methods are public , abstract & without implementation 
2. Used to achieve total abstraction
3. Variables in the interface are final , public and static .

Understanding Java Interfaces (Deep Dive)

An **Interface** in Java is a pure architectural contract. It is a tool that allows you to specify **what** a class must do, but completely leaves out the details of **how** the class does it.

---

1. How Interfaces are Defined (Syntax Rules)

When you define an interface, you use the `interface` keyword instead of `class`. Inside an interface, two strict rules apply by default:

1. **Methods:** Every method you declare is automatically **`public`** and **`abstract`** (meaning it has no body/code block, just a semicolon `;`).
2. **Variables:** Any variable you create inside an interface is automatically **`public static final`** (meaning it is a constant value that cannot be changed).

📝 The Blueprint Definition:

java

```
public interface VehicleOperations {
    // Variable: Automatically a constant
    int MAX_SPEED = 120; 

    // Methods: Automatically public and abstract (No curly braces {})
    void start();
    void stop();
}
```
---

2. A Complete Working Example

Let's look at an interface called `PaymentProcessor`. A website might want to accept payments through different companies (like PayPal or Stripe). The website doesn't care _how_ they handle the money internally; it just demands that both processors have a standard `pay` method.

Step A: Define the Interface

java

```
interface PaymentProcessor {
    // Every payment processor must be able to process an amount
    void pay(double amount); 
}
```

Step B: Implement the Contract in Different Classes

To sign the contract, a class uses the keyword **`implements`**. It is then strictly forced by Java to fill in the code for the `pay` method.

java

```
// First Implementation
class PayPalProcessor implements PaymentProcessor {
    @Override
    public void public void pay(double amount) {
        System.out.println("Connecting to PayPal secure servers...");
        System.out.println("Charged $" + amount + " via PayPal.");
    }
}

// Second Implementation
class StripeProcessor implements PaymentProcessor {
    @Override
    public void public void pay(double amount) {
        System.out.println("Processing credit card tokens via Stripe...");
        System.out.println("Charged $" + amount + " via Stripe.");
    }
}
```

Step C: Use it in your Application

java

```
public class Main {
    public static void main(String[] args) {
        // You can use the interface as the universal Reference Type!
        PaymentProcessor processor;

        // The user chooses PayPal at checkout
        processor = new PayPalProcessor();
        processor.pay(49.99); // Triggers PayPal's logic

        // The user changes their mind and chooses Stripe
        processor = new StripeProcessor();
        processor.pay(49.99); // Triggers Stripe's logic
    }
}
```
---

🎯 Why Are Interfaces Used? (The Core Need)

Without interfaces, large software projects would become chaotic and fragile. We need them for three critical reasons:

1. Achieving 100% Full Abstraction

Interfaces completely separate the structure of your application from its actual working code. If you work in a team, one developer can design the interfaces (the plan), while other developers write the concrete classes (the code) to match that plan without stepping on each other's toes.

2. The Solution to Multiple Inheritance

In Java, a class can only inherit from **one** parent class to avoid the "Diamond Problem" (confusion over conflicting methods). However, a class can implement **as many interfaces as you want**!

- _Example:_ `class FlyingCar extends Vehicle implements Flyable, Drivable` is perfectly legal.

3. Loose Coupling (Plugging and Playing)

Interfaces make your code modular. In our payment example, if a new payment method like ApplePay comes out next year, you do not need to change any of your core website checkout code. You simply create a new class `class ApplePayProcessor implements PaymentProcessor` and plug it straight into the website!


# Static Keyword

Static keyword in java is used to share the same variable or method of a given class.

- Properties 
- Functions 
- Blocks 
- Nested Classes 

What is the `static` Keyword?

In Java, the **`static`** keyword means that ==a variable or method belongs to the **Class itself**, rather than to individual **Objects (instances)** created from that class==.

- **Non-static (Instance-based):** Every time you use `new ClassName()`, a brand-new copy of the variable is created in memory for that specific object.
- **Static (Class-based):** There is **only one single copy** of that variable or method shared across your entire program. It is created once when the program starts and stays in one memory slot, no matter how many objects you build.

---

📦 1. Static Variables (Shared Data)

Imagine a game where you want to keep track of the total number of players currently online. If you make the counter variable non-static, every single player object will have their own independent count starting at 1. By making it `static`, all players share the exact same counter.

💻 Code Example:

java

```
class Player {
    public String name;             // Non-static: Each player has their own unique name
    public static int playerCount = 0; // STATIC: One global counter shared by ALL players

    public Player(String name) {
        this.name = name;
        playerCount++; // Increment the shared class counter every time a new player joins
    }
}
```
How it works in the program:

java

```
public class Main {
    public static void main(String[] args) {
        Player p1 = new Player("Alice");
        Player p2 = new Player("Bob");

        // ✅ You can access static variables using the CLASS name directly!
        System.out.println("Total Players: " + Player.playerCount); // Output: 2

        // Individual variables are still unique to the objects
        System.out.println(p1.name); // Output: Alice
        System.out.println(p2.name); // Output: Bob
    }
}
```

---

⚙️ 2. Static Methods (Utility Actions)

A **static method** is a function that can be executed **without creating an object** first. You call it directly using the class name.

These are perfect for **utility actions** or math calculations that don't rely on any specific object data. (For example, Java's built-in `Math.sqrt()` or `Math.max()` are static methods).

💻 Code Example:

java

```
class MathUtils {
    // A static method to convert Celsius to Fahrenheit
    public static double celsiusToFahrenheit(double celsius) {
        return (celsius * 9 / 5) + 32;
    }
}
```
How it works in the program:

java

```
public class Main {
    public static void main(String[] args) {
        // ✅ No need to write 'MathUtils utils = new MathUtils();'
        // Just call it directly using the Class name!
        double result = MathUtils.celsiusToFahrenheit(25.0);
        System.out.println("Temperature: " + result + "°F"); // Output: Temperature: 77.0°F
    }
}
```

---

⚠️ The Golden Rule of Static Methods

Static methods have one huge restriction: **A static method cannot directly call non-static variables or methods.**

Think of it logically: A `static` method exists instantly when the class loads. At that point, no objects have been created yet. If a static method tries to read a variable like `this.name`, it will panic and throw a compiler error because it doesn't know _which_ object's name you are talking about!

---

🔑 Why is `public static void main` written that way?

Now you can finally understand Java's most famous line of code!

- **`public`**: Anyone can access it.
- **`static`**: The Java Virtual Machine (JVM) can run this method instantly to start your program **without needing to create an object of your Main class first**.
- **`void`**: It finishes its job and returns no value.

# Super Keyword 

Super keyword is used to refer immediate parent class object 

- to access parent's properties 
- to access parent's function 
- to access parent's constructor 

What is the `super` Keyword?

The **`super`** keyword in Java is a special reference variable used to **point directly to an object's immediate Parent class**.

Think of it like a **red phone that connects a child directly to their parent**. Whenever a child class wants to use a variable, run a method, or call a constructor belonging to its parent, it picks up the phone and uses the word `super`.

---

🛠️ The Two Main Uses of `super`

1. Calling the Parent's Constructor (`super()`)

When you create a child object, the parent part of that object must be built first. You use `super()` inside the child's constructor to pass data up to the parent's constructor.

2. Accessing Parent Methods or Variables

If a child class overrides a parent's method, but still wants to run the original parent version alongside its own new logic, it uses `super.methodName()`.

---

💻 A Simple Java Example

Let's look at an `Employee` (Parent) and a `Manager` (Child). A manager is an employee but has a unique bonus added to their profile.

java

```
// 1. THE PARENT CLASS
class Employee {
    public String name;

    // Parent Constructor
    public Employee(String name) {
        this.name = name;
    }

    public void work() {
        System.out.println(name + " is completing daily tasks.");
    }
}

// 2. THE CHILD CLASS
class Manager extends Employee {
    public double bonus;

    // Child Constructor
    public Manager(String name, double bonus) {
        // STEP 1: Pass the name up to the Parent constructor using super()
        super(name); 
        this.bonus = bonus;
    }

    // Overriding the parent's method
    @Override
    public void work() {
        // STEP 2: Run the parent's original work logic first
        super.work(); 
        
        // Step 3: Add unique manager actions
        System.out.println(name + " is also reviewing team performance and allocating a $" + bonus + " budget.");
    }
}
```

How it works in the program:

java

```
public class Main {
    public static void main(String[] args) {
        // Create a Manager object
        Manager mgr = new Manager("Diana", 5000.0);

        // Run the overridden method
        mgr.work();
    }
}
```

📋 Output of the program:

text

```
Diana is completing daily tasks.
Diana is also reviewing team performance and allocating a $5000.0 budget.
```
---

⚠️ Two Important Rules for `super`

1. **Must Be First:** If you use `super()` to call a parent constructor, it **must be the absolute first line of code** inside the child constructor. Java will throw a compiler error if you try to put it anywhere else.
2. **Immediate Parent Only:** You can only look one level up. You cannot write `super.super` to skip a parent and talk directly to a grandparent class.


