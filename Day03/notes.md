# To Compile and Execute a Java Program

There are three main steps to compile and execute a Java program.

Step 1: Create a Source File

First, create a Java source file.

Example: Hello.java

class Hello {

}
- Hello – Class name
- .java – File extension
- This is called a Java source file.

Step 2: Command to Compile

Use the command to compile the Java program.

Syntax:
javac filename.java

Now, the compiler will create a .class file.

- `.class` – Bytecode file.
- It contains the compiled Java code.

Step 3: Command to Execute Java Program

Use the following command to execute the Java program.

Syntax:
java classname

# Main Method :-
Syntax:

public static void main(String[] args) 
{

}

### **Explanation**

1. The main method is the starting point and ending point of execution.
2. JVM starts execution from main method and end with the main method.
3. if main method is not present in class then we can't execute java program.


# Print Statement in Java

In Java, we use two types of print statements:

1. `System.out.print()`
2. `System.out.println()`

Example Program

```java program
class Test {

    public static void main(String[] args) {

        System.out.print(10);
        System.out.print(20);

    }
}
```

1. System.out.print()

- `System.out.print()` displays the output on the same line.
- It does not move the cursor to the next line.

**Example:**

```java
System.out.print(10);
System.out.print(20);
```

**Output:**

```plaintext
1020
```

2. System.out.println()

- `System.out.println()` displays the output and moves the cursor to the next line.
- The next statement prints its output on a new line.

Example:

```java
System.out.println(10);
System.out.println(20);
```

Output:

```plaintext
10
20
```


# Tokens in Java

Tokens are the smallest individual units in a programming language.

There are **5 types of tokens in Java:**

1. Keywords
2. Identifiers
3. Literals
4. Separators
5. Comments

**1. Keywords**

- Keywords are reserved words in Java.
- These words already have a predefined meaning in Java.
- We cannot use keywords as identifiers.

**Examples:**

```java
class
public
static
void
int
if
else
```

- java have 53+ keywords.

**2. Identifiers**

- The name given by a programmer to a Java element is known as an identifier.
- We can give names to programming components such as classes, methods and variables.

# Rules of Identifiers

**Rule 1: An identifier should not start with a number.**

```java
demo123;  // Valid
123demo;  // Invalid
```

**Rule 2: Special characters are not allowed**, except underscore (`_`) and dollar sign (`$`).

```java
demo_123;  // Valid
demo$123;  // Valid
demo@123;  // Invalid
```

**Rule 3: We cannot use keywords as identifiers.**

```java
int number;  // Valid
int class;   // Invalid
```

# Naming Conventions

**1. Upper Camel Case (Pascal Case)**

The first letter of every word is capitalized.

Examples:

- `Hello`
- `TestBook`
- `MyFirstJava`

**2. Lower Camel Case**

The first letter starts with lowercase, and the first letter of each following word is uppercase.

Examples:

- `hello`
- `testBook`
- `myFirstJava`
