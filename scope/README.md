<h1>
  <span class="headline">Java Methods and Scope</span>
  <span class="subhead">Scope</span>
</h1>

**Learning objective:** By the end of this lesson, students will be able to explain what scope is in Java and use that information to distinguish between variable scope and method scope to avoid scoping errors while writing Java code.

## Scope

In Java, scope refers to the **lifetime** and **accessibility** of Java class members, namely variables and methods.

**Lifetime** refers to the period between the creation of reserved memory space for a member (execution of its declaration statement) and releasing that memory space. That member stops to exist after its reserved memory space is released.

In Java, a fundamental difference exists between where a variable can be declared and where a method can be declared.

Variables within a class can be declared in any statement block (`if` statement block, method statement block, `for` statement block, and so on). Methods can be declared only at the level of a class statement block and not inside nested statement blocks within a class.

Due to this, the definition of accessibility and, in turn, the meaning of scope varies for variables and methods.

## Variable scope

A Java variable's scope refers to all the locations where a variable can be accessed or manipulated within a Java program during the variable's lifetime. There are three types of variables based on their scope.

**Local variables**: A variable is said to be a local variable relative to the statement block in which it is declared. Any variable is accessible anywhere within its statement block (enclosed by curly braces`{}`) after it is declared.

Local variables inside control flow statement blocks (`if`, `for`, `while`, etc.) are called **block variables** to differentiate them from local variables of the method in which those control flow statement blocks exist. This lifetime lasts only during the block execution.

**Static variables**: Static variables are declared inside a class's statement block with the keyword `static`. They cannot be declared inside any other statement blocks. They are accessible throughout the program. They are accessed in the format `ClassName.variableName`. Only one memory space is allocated to them even if multiple instances of the class (objects) are created. Their lifetime lasts as long as the program is running.

**Instance scope**: Instance variables are declared inside a class's statement block **without** the `static` keyword. They cannot be declared inside any other statement blocks. An instance of the class (object) must be created to use instance variables. They are accessed in the format `objectName.variableName`. Each object's variable will have its own memory space. Their lifetime lasts as long as the object exists.

## Method scope

Methods' lifetime lasts as long as the program is running. Due to this, method scope refers to where a method can be called or invoked. This is determined solely by the access modifiers used for the method (`public`, `private`, `protected`, and the default)

### Scope of variables in a method

Let's analyze the scope of different types of variables depending on where and how they were created:

**Local variables**: These are variables that are declared inside the method. They must be initialized before use. Their scope is limited to the method's statement block.

**Method parameters**: Parameters are variables that receive the values passed to a method. They are also considered as local variables of their methods, even though they are declared just outside the method's curly braces `{}`.

**Return values**: Return values are always passed by value. Hence, a `return` statement does not affect the local scope of the variable it uses.

**Variables declared outside the method**: These are not a method's local variables. They may or may not be accessible from inside the method statement block, depending on their access modifiers.

**Block variables within the method**: Variables declared inside other block statements, such as `if` and `for`, are scoped to that block. Once the block's execution ends, these variables are no longer accessible.

## Key differences between variable scope and method scope

|Aspect|Variable Scope|Method Scope|
|:-----|:-----|:----|
|**Definition**    | From where a variable can be accessed.                                                        | From where a method can be invoked.                                                 |
|**Determined by** | The location of or statement block of variable declaration.                                   | Access modifier keywords used in the method's declaration.                          |
|**Lifetime**      | The statement block in which they are declared.                                               | The lifetime of the program's execution.                                            |
|**Granularity**   | Narrow scope. It can be as narrow as the smallest statement block in which they are declared. | Broad scope. Typically at class or package level, depending on its access modifier. |

<div class="activity partner-exercise">
  <h2 class="title">Experimenting with variable and method scope</h2>
  <span class="minutes">20 min</span>
</div>

This program illustrates the interaction of variable and method scope. Try executing it to generate various method and variable scope error scenarios. Work with a partner to attempt to fix any errors and understand the scope of each variable and method.

```java
public class ScopeDemo {
    private int instanceVar = 10; // Instance scope
    private static int staticVar = 20; // Static scope

    // Method is public (accessible anywhere)
    public void methodScopeDemo() { 
        int localVar = 30; // Local scope
        System.out.println("Instance Var: " + instanceVar);
        System.out.println("Static Var: " + staticVar);
        System.out.println("Local Var: " + localVar);

        for (int i = 0; i < 5; i++) { // Block scope
            System.out.println("Block Var: " + i);
        }
        // System.out.println(i); // Error: 'i' is out of scope
    }

    // Method is private (accessible only in this class)
    private void privateMethod() { 
        System.out.println("This is a private method.");
    }

    public static void main(String[] args) {
        ScopeDemo demo = new ScopeDemo();
        demo.methodScopeDemo();
        // demo.privateMethod(); // Error: 'privateMethod' is not accessible here
    }
}
```

<div class="activity solo-exercise">
  <h2 class="title">Write a few methods</h2>
  <span class="minutes">15 min</span>
</div>

Create a new Java project in Eclipse and work through as many of these exercises as you can within the next 15 minutes. Use the official [Oracle Java Docs](https://docs.oracle.com/javase/tutorial/java/javaOO/methods.html) to help you with these exercises, and look up the available class methods.

1. Write a method called `divide152By()`. It should accept a number as an argument and divide `152` by the given number. For example, the `divide152By` result of `2` — `152/2` — is `76`. Your method should return the result.

   Use your method to find the following:

   ```java
   divide152By(3);
   divide152By(43);
   divide152By(8);
   ```

2. Write a method called `transmogrify()`. This method should accept three arguments, which you can assume will be numbers. Your method should return the transmogrified result, which is the product of the first two numbers raised to the power of the third number. For example, the transmogrified result of `5`, `3`, and `2` — `(5 times 3) to the power of 2` — is `225`.

   Use your method to find the following:

   ```java
   transmogrify(5, 4, 3);
   transmogrify(13, 12, 5);
   transmogrify(42, 13, 7);
   ```
