
In this lesson we are going to learn how nested loops are formed to print  the patterns.
A nested loop is ==a loop statement placed inside the body of another loop statement==. 
# Into to Nested Loop(Start Pattern)

![[Pasted image 20260826191040.png]]

we are tryin to observe the pattern and print this pattern using exactly two loops which is loop within loop.

The problem will be solved in three steps

1. The number of lines I need to println.
2. number of times *  should get printed.
3. What to print ( ) * ?

```
public class Pattern1 {

    public static void main(String args[]) {

        for (int i = 1; i <= 4; i++) {

            for (int j = 1; j <= i; j++) {

                System.out.print("*");

            }

            System.out.println();

        }

    }

}
```

output :

```
*
**
***
****
```

# Inverted Star Pattern 

```
public class Pattern2 {

    public static void main(String args[]) {

        for (int i = 1; i <= 4; i++) {

            for (int j = 1; j <= 4 - i + 1; j++) {

                System.out.print("*");

            }

            System.out.println();

        }

    }

}
```

output 

```
****
***
**
*
```

# Half Pyramid Pattern 

```
public class Pattern3 {

    public static void main(String args[]) {

        for (int i = 1; i <= 4; i++) {

            for (int j = 1; j <= i; j++) {

                System.out.print(j);

            }

            System.out.println();

        }

    }

}
```

output 

```
1
12
123
1234
```

# Print Character Paattern

```
public class Pattern4 {

    public static void main(String args[]) {

        char ch = 'A';

        for (int i = 1; i <= 4; i++) {

            for (int j = 1; j <= i; j++) {

                System.out.print(ch);

                ch++;

            }

            System.out.println();

        }

    }

}
```

output 

```
A
BC
DEF
GHIJ
```

In all above solutions " i " decides the number of lines and " j " decides the number of time to print specific pattern , symbol or character.

