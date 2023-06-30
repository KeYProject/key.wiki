# Roadmap for Java 21

## Phase One: JavaParser

We have an own fork of [JavaParser](https://github.com/wadoon/key-javaparser) with support for the KeY-Java extensions. 

*Deliverable*: KeY works the same with Recoder. No direct new support for Java 1.5+.

## Phase Two: AST adaptions

New syntactical AST elements are required to capture the features of Java 1.5 to 21. We need to decide which of the new features are represented by AST elements, and which are resolved by translation.


|--------------------+--------------|
| Generics | 
| For/in loop |
| Autoboxing/Unboxing |
| Typesafe Enums
|Varargs|
|Static Import|
|Annotations |
|--------------------+--------------|
| [Binary Literals](https://docs.oracle.com/javase/7/docs/technotes/guides/language/binary-literals.html) | |
| [Underscores in Numeric Literals](https://docs.oracle.com/javase/7/docs/technotes/guides/language/underscores-literals.html) | |
| [Strings in switch Statements](https://docs.oracle.com/javase/7/docs/technotes/guides/language/strings-switch.html) | |
| [Type Inference for Generic Instance Creation](https://docs.oracle.com/javase/7/docs/technotes/guides/language/type-inference-generic-instance-creation.html) | |
| [Improved Compiler Warnings and Errors When Using Non-Reifiable Formal Parameters with Varargs Methods](https://docs.oracle.com/javase/7/docs/technotes/guides/language/non-reifiable-varargs.html) | |
| [The try-with-resources Statement](https://docs.oracle.com/javase/7/docs/technotes/guides/language/try-with-resources.html) | |
| [Catching Multiple Exception Types and Rethrowing Exceptions with Improved Type Checking](https://docs.oracle.com/javase/7/docs/technotes/guides/language/catch-multiple.html) | |
|--------------------+--------------|
| Lambda Expressions ||
| Method references  | |
| Default methods     ||
| Repeating Annotations | |
| Type Annotations | |
| Improved type inference ||
| Method parameter reflection ||
| Switch Expressions||
| Text Blocks || 
| Records ||
| Pattern Matching (`instanceof`) || 
| Sealed Classes || 
| Pattern Matching (`switch`) || 
| Record Patterns ||






