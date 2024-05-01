# ![[tktk Module Name] - tktk Microlesson Name](./assets/methods.png)

**Learning objective:** By the end of this lesson, students will be able to explain the data types a method could retrun. 

## Opening (5 min)

In this lesson, we will learn about the two topics methods and scope. **Methods** are reusable chunks of code that complete some task, while **scope** defines where the variables actually have relevance in your program.

----

## Introduction: Writing Methods (5 min)

#### `main` Method

We've already met a method: the `main` method. Every Java program needs it. It's the entry point to the rest of the application, and it will invoke all of the other methods required by your program.

Let's briefly review it:

```java
public static void main(String[] args)
```

-----

## Demo: Let's Break It Down (15 min)

Let's look at what each part of this method does. We'll start with the basics, which we covered a bit in explaining the `main` method.

<!-- **Instructor Note**: Write the method on the board (or add `body` to the `main` method signature at the appropriate time) and underline and label each part as you go through the following sections.-->

```java
public                       void            interestingMethod(  String input  )     throws IOException
//<modifiers or visibility>  <return type>   <method name>    (  <parameters>  )     <exception list>
{
<opening brace>
    System.out.println("I am making " + input + " interesting.")
    <method body>
}
<closing brace>

```

#### Modifiers
 
Modifiers are used to modify how a method can be called.

Access modifiers include:
- **`private`**: Visible only to the class.
- **`protected`**: Visible to the package and all subclasses.
- **`public`**: Visible to the world.

When no access modifier is specified, the method is only visible to the class and package.

Non-access modifiers include:
- **`static`**: For creating class methods and variables.
- **`final`**: For making something permanent.
- **`abstract`**: For creating abstract classes and methods.
- **`synchronized`**: For threads.

We'll explain more of what all of these keywords mean in later lessons. For now, use `public`.

<!--**Instructor Note**: Refer back to `main` method and point out `static` modifier. Maybe eliminate `static` from a method and point out the error. -->

Any method called from within a `static` context must also be `static`. So for now, use `public static` for all methods. Again, we'll explain more on what this means later.

#### Return Type

A method can return a value, but the type of that returned value must be specified so the calling method knows what to do with it.

Let's see how that works. Create a new Java program using the given console template from Eclipse, or create a basic class with an inner `main` method. Then, code the two methods below. Use the commented `print` statements to explain local scope.

The problem:

```java
class Main {
    int mySum;
    
    public static void main(String[] args) {
        getSum();
        // System.out.println(sum); // not available
    }
    
    public static void getSum() {
        int sum = 2 + 2;
        System.out.println(sum);
    }
  }
```

The solution:

```java
class Main {
    int mySum;
    
    public static void main(String[] args) {
        int returned = returnSum();
        System.out.println(returned);
    }
    
    // public static void getSum() {
        // int sum = 2 + 2;
        // System.out.println(sum);
    // }
    
    public static int returnSum() {
        int sum = 2 + 2;
        System.out.println(sum);
        return sum;
    }
  }
```

A method executes until it reaches a `return` statement or a closing curly brace. If a data type has been specified, that data (or `null`) must be returned, or the code will not compile.

----

## Independent Practice: Discuss (10 min)

Take five minutes and discuss the following questions with the person next to you:

- What are some data types a method could return?
- Why might you want to return a value from a method?

Be ready to share your answers to the class.

_Written by Kristen Tonga_