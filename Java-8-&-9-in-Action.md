## Notes from [Java 8 & 9 in Action](https://www.manning.com/books/java-8-and-9-in-action) book.
### Chapter 2. Passing code with behavior parameterization
_Behavior parameterization_ is a software development pattern that lets you handle frequent requirement changes. In a nutshell, it means taking a block of code and making it available without executing it. This block of code can be called later by other parts of your programs, which means that you can defer the execution of that block of code. For instance, you could pass the block of code as an argument to another method that will execute it later. As a result, the method's behavior is parameterized based on that block of code.
### Summary
Following are the key concepts you should take away from this chapter:
* Behavior parameterization is the ability for a method to _take_ multiple different behaviors as parameters and use them internally to _accomplish_ different behaviors.
* Behavior parameterization lets you make your code more adaptive to changing requirements and saves on engineering efforts in the future.
* Passing code is a way to give new behaviors as arguments to a method. But it's verbose prior to Java 8. Anonymous classes helped a bit before Java 8 to get rid of the verbosity associated with declaring multiple concrete classes for an interface that are needed only once.

The Java API contains many methods that can be parameterized with different behaviors, which include sorting, threads, and GUI handling.

### Chapter 3. Lambda expressions
A _lambda expression_ can be understood as a concise representation of an anonymous function that can be passed around: it doesn't have a name, but it has a list of parameters, a body, a return type, and also possibly a list of exceptions that can by thrown. That's one big definition; let's break it down:
* _Anonymous_ - We say _anonymous_ because it doesn't have an explicit name like a method would normally have: less to write and think about!
* _Function_ - We say _function_ because a lambda isn't associated with a particular class like a method is. But like a method, a lambda has a list of parameters, a body, a return type, and a possible list of exceptions that can be thrown.
* _Passed around_ - A lambda expression can be passed as argument to a method or stored in a variable.
* _Concise_ - You don't need to write a lot of boilerplate like you do for anonymous classes.

_Functional interface_ is an interface that specifies exactly one abstract method.

Lambda expressions let you provide the implementation of the abstract method of a functional interface directly inline and _treat the whole expression as an instance of a functional interface_ (more technically speaking, an instance of a _concrete implementation_ of the functional interface).

The signature of the abstract method of the functional interface essentially describes the signature of the lambda expression. We call this abstract method a _function descriptor_.

### Common functional interfaces in Java 8
![Common functional interfaces in Java 8](https://3.downloader.disk.yandex.ru/disk/81b8e1fe1f92fc9bc67e1c74e61e0fcc4edab757575599acc13a1c5bfe8646ef/5a218918/Kn0Kvk4Ok1jpH8eMITTB1TM8sBKygsFqOt6teuJAfTCbfO22D3toXF1JjNHY7QyRjyoh7TGtzCqE7JK1FpA4ew%3D%3D?uid=0&filename=Screenshot_1.png&disposition=inline&hash=&limit=0&content_type=image%2Fpng&fsize=104426&hid=15f3507cdbc11917df8805f63d973354&media_type=image&tknv=v2&etag=bc0e4b6f584f2a3f213f5922eafb155b)