<h1>
  <span class="headline">Java Methods and Scope</span>
  <span class="subhead">Methods</span>
</h1>

**Learning objective:** By the end of this lesson, you'll be able to:
- Explain what a Java method is.
- Identify each part of a Java method definition and describe their function.

## Methods
A **method** in Java is a block statement (a group of statements enclosed within curly braces`{}`) that performs a specific task. Once a method is defined, It can be called multiple times from other parts of the program, whenever that task needs to be performed.

## Method structure and functions

Java method structure:
```java
modifier returnType methodName(parameters) {
    // method's block statement
}
```
A Java method consists of :
### **Modifier** 
Modifiers are used to declare location from where a method can be called and when the method is available to be called. A method definition can have two types of modifiers.and **non-access modifiers** which define 

1. **Access modifiers** which define from where a method can be called. Mentioning an access modifier is optional while defining the method. Their values could be:

   - **`private`**: Can be called only from within the class where the method is defined. `private` methods are not visible to other classes, even within the same package.
   - **`protected`**: Can be called only from classes which reside in the same package in which the method's class resides, and its subclasses (child classes derived from a parent class to reuse the parent's code and add some more on top of it) which may reside in other packages.
   - **`public`**: Can be called from any other java classes or packages.
   - **_Default_ :**  If no modified is specified, the method can be called from classes within the same package.
2. **Non-accesss modifiers** which define the ownership of the method. They are declared after the access modifier by convention. When dealing with simple classes, like we are doing now, a method could be:
   - `static` : The method belongs to the class and is ready to be used once the class is defined.
   - **_Default_** : If not specified, the method belongs to any object that has been instantiated (created) using the class. Until such an object is created, the method is not available to used.

### **Return Type**
The return type defines what the method produces as output after execution. The return type declaration is mandatory and follows the modifiers in a method declaration. A method could return the output of its execution as a primitive data type such as `int`, `float`, `double`, `char`, or `boolean`. It could return other java data structures such as `String`, `List`, arrays `[]`, etc. Once the return type is declared, a method must use a `return` statement to provide a value that matches the declared return type.

Returning an output is optional for a method. However, declaring the return type in the method definition is mandatory. If a method just completes a task but doesn't return any output, the return type should be declared as `void`.

Let's see how that works.

**A method that returns the output of its task:**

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

**A method that doesn't return any output:**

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

### **Method Name**
**Conventions**
- The purpose of a method name is to be descriptive enough to indicate the method's task clearly.
- Use a verb or verb phrases to describe that action
- Method names should follow **camelCase** notation

**Rules**
- A method name can contain only letters (`a-z`,`A-Z`), digits (`0-9`) and underscores (`_`).
- A method name cannot use spaces, special characters or java keywords.
- A method name cannot start with a digit.

### **Parameters**

Parameters are placeholders in the method definition that accept values (known as arguments) when the method is called. They specify the type and number of inputs a method can accept. In Java:
- Methods parameters are always passed by value.
- A parameter is declared within paranthesis following the method name as `(<variable_type> <variable_name>)`.
- A method can have no parameters, a single parameter or multiple parameters.
- A method call must supply the parameters mentioned in the method declaration and they must match the number, order and type of the parameters.

### **Method Block Statement**
All the statements within the curly braces `{}` that follow the method declaration form the method's statement block.
A method executes until it reaches a `return` statement or a closing curly brace. If a data type has been specified, that data (or `null`) must be returned, or the code will not compile.


## Independent practice: Discussion on the `main` method

(10 minutes)


We've already encountered the `main` method multiple times. Every Java program needs it. It's the entry point to the rest of the application, and it will invoke all of the other methods required by our program. Let's briefly review it and reflect on the following questions:

```java
public static void main(String[] args)
```

1. Why is the `main` method's access modifier `public`?
2. Why is the `main` method's non-access modifier `static`?
3. Why is the `main` method's return type `void`?
4. Why does the `main` method needs to have a string array parameter called 'args'?
