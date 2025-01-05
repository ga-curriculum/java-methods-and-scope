<h1>
  <span class="headline">Java Methods and Scope</span>
  <span class="subhead">Methods</span>
</h1>

**Learning objective:** By the end of this lesson, students will be able to explain what a Java method is, identify each part of a Java method definition, and describe the function of each part.

## Methods

A *method* in Java is a block statement (a group of statements enclosed within curly braces`{}`) that performs a specific task. Once a method is defined, it can be called multiple times from other parts of the program whenever that task needs to be performed.

## Method structure and functions

Java method structure:

```java
modifier returnType methodName(parameters) {
    // method's block statement
}
```

A Java method consists of the following parts:

### Modifier

Modifiers are used to declare the ownership of the method and where it's available to be called. A method definition can have two types of modifiers:

1. **Access modifiers** define where a method can be called. Mentioning an access modifier is optional while defining the method. Their values could be:

   - `private`: Can be called only from within the class where the method is defined. Methods with `private` access are not visible to other classes, even within the same package.
   - `protected`: Can be called only from classes that reside in the same package in which the method's class resides and its subclasses (child classes derived from a parent class), which may reside in other packages.
   - `public`: Can be called from any other Java classes or packages.
   - **Default**:  If no modifier is specified, the method can be called from classes within the same package.

2. **Non-access modifiers** define the ownership of a method. They are declared after the access modifier by convention. When dealing with simple classes, like we are doing now, a method could be:

   - `static`: The method belongs to the class and is ready to be used once the class is defined.
   - **Default**: If not specified, the method belongs to any object that has been instantiated (created) using the class. Until such an object is created, the method cannot be used.

### Return type

The return type defines what the method produces as output after execution. The return type declaration is mandatory and follows the modifiers in a method declaration.

A method could return the output of its execution as a primitive data type such as `int`, `float`, `double`, `char`, or `boolean`. It could return other Java data structures such as `String`, `List`, arrays `[]`, and more.

Once the return type is declared, a method must use a `return` statement to provide a value that matches the declared return type.

Returning an output is optional for a method. However, declaring the return type in the method definition is mandatory. If a method doesn't return any output, the return type should be declared as `void`.

Let's see how that works. Below, you'll see a method that returns the output of its task:

```java
class Main {
    int mySum;
    
    public static void main(String[] args) {
        int returned = returnSum();
        System.out.println(returned);
    }
    
    public static int returnSum() {
        int sum = 2 + 2;
        System.out.println(sum);
        return sum;
    }
  }
```

And this method that doesn't return any output:

```java
class Main {
    int mySum;
    
    public static void main(String[] args) {
        getSum();
    }
    
    public static void getSum() {
        int sum = 2 + 2;
        System.out.println(sum);
    }
  }
```

## Naming

### Method name rules

Methods names must adhere to the following rules:

- A method name can contain only letters (`a-z`, `A-Z`), digits (`0-9`), and underscores (`_`).
- A method name cannot contain spaces, special characters, or Java keywords.
- A method name cannot start with a digit.

### Method name conventions

Keep the below conventions in mind when naming methods. While you don't need to follow them, they make your code more readable and maintainable.

- The purpose of a method's name is to describe a method's job succinctly.
- Use a verb or verb phrase to describe that action.
- Method names should follow **camelCase** notation.

## Parameters

Parameters are placeholders in the method definition that accept values (known as arguments) when the method is called. They specify the type and number of inputs a method can take.

In Java:

- Methods parameters are always passed by value.
- A parameter is declared within parenthesis following the method name as `(<variable_type> <variable_name>)`.
- A method can have no parameters, a single parameter, or multiple parameters.
- A method call must supply arguments matching the quantity of parameters in the same order and data type.

### Method block statement

All the statements within the curly braces `{}` that follow the method declaration form the method's statement block.
A method executes until it reaches a `return` statement or a closing curly brace. If a data type has been specified, that data (or `null`) must be returned, or the code will not compile.

<div class="activity knowledge-check">
  <h2 class="title">Review of the <code>main</code> method</h2>
  <span class="minutes">10 min</span>
</div>

We've already encountered the `main` method multiple times. Every Java program needs it. It's the entry point to the rest of the application, and it will invoke all of the other methods required by our program. Let's briefly review it and reflect on the following questions:

```java
public static void main(String[] args)
```

1. Why is the `main` method's access modifier `public`?
2. Why is the `main` method's non-access modifier `static`?
3. Why is the `main` method's return type `void`?
4. Why does the `main` method need to have a string array parameter called 'args'?
