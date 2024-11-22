<h1>
  <span class="headline">Java Methods and Scope</span>
  <span class="subhead">Write Methods</span>
</h1>

**Learning objective:** By the end of this lesson, students will be able to write methods using the correct naming conventions for methods and variables.

## Demo: More Methods (10 min)

### Method Name

The method name is what the method is called. It's important to be explicit in naming your method so that, when a new developer comes in, they'll understand what the method does just by looking at its name.

By convention, a method name should be a **verb** in **camel case** — just like variable names. For example: `getName()`, not `GetName()` or `getname()` or `get_name()`.

### Parameters (Enclosed Within Parentheses)

Parameters are arguments passed into a method when it's called. This makes the method more dynamic.

Let's look back at the `returnSum()` method.

<blockquote class="knowledge-check">
  ❓ What would you need to do if you wanted to pass a number to this method?
</blockquote>

```java
public static int returnSum(int num1) {
    int sum = num1 + num1;
    return sum;
}
```

<blockquote class="knowledge-check">
  ❓ How about two numbers?
</blockquote>

```java
public static int returnSum(int num1, int num2) {
    int sum = num1 + num2;
    return sum;
}
```

Note that the method can be called like so:

```java
public static void main(String[] args) {
    int returned = returnSum(2,4);
    System.out.println(returned);
    
    int returned = returnSum(10,52);
    System.out.println(returned);
}
```

<!--**Instructor Note**: Emphasize the ability to reuse code without rewriting it. Remind students of the DRY principle.-->

It's also possible to have a return type for an unknown number of arguments, which can be declared like this:

```java
public static void myMethod(String... vars) {}
```

Or like this:

```java
public static void myMethod(String[] vars) {}
```

These two signatures are the same thing under the hood.

<blockquote class="knowledge-check">
  ❓ Does the last one look familiar?
</blockquote>

Like `main`, `myMethod()` will take an indefinite amount of parameters of the type `String`. For now, just know that it exists.

In Java, if a method declares a parameter, that **parameter** is required to be sent as an **argument** from the calling method.

### Method Body (Enclosed Within Curly Braces)

This is where the main functionality of your method will be called.

## Independent Practice: Write a Few Methods (15 min)

Create a new Java project in Eclipse and work through as many of these exercises as you can within the next 15 minutes. Use the official [Oracle Java Docs](https://docs.oracle.com/javase/tutorial/java/javaOO/methods.html) to help you through these exercises and look up the different class methods available.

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

## Conclusion (5 min)

- Why do we use methods?
- When might you use a method?
