# Hollow Rectangle Pattern & DRY RUN 

![[Pasted image 20260831193516.png]]

```
// Online Java Compiler

// Use this editor to write, compile and run your Java code online

class Main {
    public static void main(String[] args) {
        for(int i = 1 ; i<=4 ; i++){
            for( int j = 1 ; j<=5 ; j++){
                if(i == 1 || i == 4 || j == 1 || j == 5 ){
                    System.out.print("*");
                }
                else{
                    System.out.print(" ");
                }
            }
            System.out.println();
        }
    }
}
```

# Inverted & Rotated Half Pyramid 

![[Pasted image 20260831203128.png]]

```
class Main {
    public static void main(String[] args) {
        int n = 4;
        for(int i = 1 ; i<=n ; i++){
            for( int j = 1 ; j<=n-i ; j++){
                System.out.print(" ");
            }
            for(int k = 1 ; k<=i ; k++){
                System.out.print("*");
            }
            System.out.println();
        }
    }
}
```

# Inverted half - pyramid with number 

![[Pasted image 20260831204729.png]]

```
class Main {
    public static void main(String[] args) {
        int n = 5;
        for(int i = 1 ; i<=n ; i++){
            for( int j = 1 ; j<=n-i+1 ; j++){
               System.out.print(j);
            }
            System.out.println();
        }
    }
}
```

# FLOYD's Triangle 

![[Pasted image 20260901190617.png]]

```
class Main {
    public static void main(String[] args) {
        int n = 5;
        int counter = 1;
        for(int i = 1 ; i<=n ; i++){
            for(int j = 1 ; j<=i ; j++){
                System.out.print(counter+" ");
                counter++;
            }
           System.out.println("");
        }
    }
}
```


# 0-1 Triangle Pattern

![[Pasted image 20260901191219.png]]

Always try to form the matrix across the pattern and try to analysis the pattern to find the hint in the pattern itself.

From above pattern what hint do you find The Big Hint

Look at the relationship between the row number and the column number for any position:

- **Rule:** If the sum of the current row index and column index `(i + j)` is **even**, print **`1`**. Otherwise, print **`0`**.

📊 Tracing the Hint (Assuming indexes start at 1):

- **Row 1, Col 1:** \(1 + 1 = 2\) (Even) ➔ Prints **1**
- **Row 2, Col 1:** \(2 + 1 = 3\) (Odd) ➔ Prints **0**
- **Row 2, Col 2:** \(2 + 2 = 4\) (Even) ➔ Prints **1**

```
class Main {
    public static void main(String[] args) {
        int n = 5;
        for(int i = 1 ; i<=n ; i++){
            for(int j = 1 ; j<=i ; j++){
              if((i+j)%2 == 0){
                System.out.print("1");
              }
              else{
                System.out.print("0");
              }
            }
            System.out.println("");
        }
    }
}
```

# Butterfly Pattern 

![[Pasted image 20260901192155.png]]

```
class Main {
    public static void main(String[] args) {
        int n = 5;
        for(int i = 1 ; i<=n ; i++){
            for(int j = 1 ; j<=i ; j++){
              System.out.print("*");
            }
            for(int j= 1; j<= 2*(n-i) ; j++){
                System.out.print(" ");
            }
            for(int j = 1 ; j<=i ; j++){
                System.out.print("*");
            }
            System.out.println("");
        }

        // Scecond half
        for(int i = n ; i>=1 ; i--){
            for(int j = 1 ; j<=i ; j++){
              System.out.print("*");
            }
            for(int j= 1; j<= 2*(n-i) ; j++){
                System.out.print(" ");
            }
            for(int j = 1 ; j<=i ; j++){
                System.out.print("*");
            }
            System.out.println("");
        }   
    }
}
```

# Solid Rhombus Pattern

![[Pasted image 20260901194616.png]]

```
class Main {
    public static void main(String[] args) {
        int n = 5;
       for(int i = 1 ; i<n ; i++){
            for(int j = 1 ; j<= n-i ; j++){
                System.out.print(" ");
            }
            for(int j = 1 ; j<=n ; j++){
                System.out.print("*");
            }
            System.out.println("");
       }
    }
}
```

# Hollow Rhombus Pattern

![[Pasted image 20260901195646.png]]

**NOTE : Dry run this code specially cause then we'll understand how the hollow rectangle code worked here along with the spaces**

spaces = n-i

```
class Main {
    public static void main(String[] args) {
        int n = 5;
       for(int i = 1 ; i<n ; i++){
            for(int j = 1 ; j<= n-i ; j++){
                System.out.print(" ");
            }
            for( int j = 1 ; j<=n ; j++){
                if(i == 1 || i == 4 || j == 1 || j == 5 )
                {
                System.out.print("*");
                }
                else{
                System.out.print(" ");
                }
            }
            System.out.println("");
       }
    }
}
```

# Diamond Pattern

![[Pasted image 20260901200059.png]]

Star = 2i-1
Space = n-i

```
class Main {
    public static void main(String[] args) {
        int n = 4;
       for(int i = 1 ; i<=n ; i++){
            for(int j = 1 ; j<= n-i ; j++){
                System.out.print(" ");
            }
            for(int j = 1 ; j <=2*i-1 ; j++){
                System.out.print("*");
            }
            System.out.println("");
       }
        //second half
       for(int i = n ; i>=1 ; i--){
            for(int j = 1 ; j<= n-i ; j++){
                System.out.print(" ");
            }
            for(int j = 1 ; j <=2*i-1 ; j++){
                System.out.print("*");
            }
            System.out.println("");
       }
    }
}
```