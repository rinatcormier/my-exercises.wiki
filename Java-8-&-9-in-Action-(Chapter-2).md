## Notes from [Java 8 & 9 in Action](https://www.manning.com/books/java-8-and-9-in-action) book.
### Chapter 2. Passing code with behavior parameterization
_Behavior parameterization_ is a software development pattern that lets you handle frequent requirement changes. In a nutshell, it means taking a block of code and making it available without executing it. This block of code can be called later by other parts of your programs, which means that you can defer the execution of that block of code. For instance, you could pass the block of code as an argument to another method that will execute it later. As a result, the method's behavior is parameterized based on that block of code.
### Summary
Following are the key concepts you should take away from this chapter:
* Behavior parameterization is the ability for a method to _take_ multiple different behaviors as parameters and use them internally to _accomplish_ different behaviors.
* Behavior parameterization lets you make your code more adaptive to changing requirements and saves on engineering efforts in the future.
* Passing code is a way to give new behaviors as arguments to a method. But it's verbose prior to Java 8. Anonymous classes helped a bit before Java 8 to get rid of the verbosity associated with declaring multiple concrete classes for an interface that are needed only once.

The Java API contains many methods that can be parameterized with different behaviors, which include sorting, threads, and GUI handling.