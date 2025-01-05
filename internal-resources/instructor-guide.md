<h1>
  <span class="headline">Java Methods and Scope</span>
  <span class="subhead">Instructor Guide</span>
</h1>

## Answers to the Knowledge Check questions in the Methods lesson

1. Why is the main method's access modifier public?
   - When we run a Java program, the Java Virtual Machine (JVM) looks for the main method to call it to start the program. Since the JVM is an entity outside the `main` method's class and package, its access modifier should be declared as `public` to be visible and accessible to the JVM.
2. Why is the main method's non-access modifier static?
   - The JVM does not instantiate (create an object) the class in which the `main` method is defined. It calls it using the class name. Hence, the `main` method needs to be declared as a `static` method to belong to the class and not its instantiated object.
3. Why is the main method's return type void?
   - The `main` method's only job is to start the program execution. The JVM does not expect any data to be returned from the `main` method.
4. Why does the main method need to have a string array parameter called 'args'?
   - `string[] args` represents a variable array of strings. If we create a class called 'MyProgram' and place the `main` method inside it, this class becomes a Java program whose execution can be triggered by any other entity (software, other Java programs, other language programs, etc.). When such a request to execute the program is made to the JVM, arguments or options can usually be passed with that request. For example, this Java program can be triggered from a shell script, as shown below:
   - `java MyProgram Hello World`
   - 'Hello' and 'World' are two values passed as arguments in this command. In this case, the string 'Hello' will be stored in `args[0]`, and the string 'World' will be stored in `args[1]`, and they become accessible inside the main method to be received and perform any task using them.
   - Essentially, declaring `string[] args` as parameters of the `main` method makes it possible to provide an indefinite amount of parameters to the program while triggering its execution
