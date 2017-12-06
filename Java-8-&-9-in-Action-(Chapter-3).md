## Notes from [Java 8 & 9 in Action](https://www.manning.com/books/java-8-and-9-in-action) book.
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
![Common functional interfaces in Java 8](https://image.prntscr.com/image/8ekZFvYKToetM1MGRLEfAA.png)

### Examples of lambdas with functional interfaces
![Examples of lambdas with functional interfaces](https://image.prntscr.com/image/67wXnOMYSTKnxXJYhCZNmg.png)

### Predicate
The `java.util.function.Predicate<T>` interface defines an abstract method named `test` that accepts an object of generic type `T` and returns a `boolean`. You might want to use this interface when you need to represent a boolean expression  that uses an of type `T`.

### Consumer
The `java.util.function.Consumer<T>` interface defines an abstract method `accept` that takes an object of generic type `T` and returns no result (`void`). You might use this interface when you need to access an object of type `T` and perform some operations on it.

### Function
The `java.util.function.Functions<T, R>` interface defines an abstract method named `apply` that takes an object of generic type `T` as input and returns an object of generic type `R`. You might use this interface when you need to define a lambda that maps information from an input object to an output (for example, extracting the weight of an apple or mapping a string to its length).

### Primitive specializations
We described three functional interfaces that are generic: `Predicate<T>`, `Consumer<T>`, and `Function<T, R>`. There are also functional interfaces that are specialized with certain types. Java 8 brings a specialized version of the functional interfaces we described earlier in order to avoid autoboxing operations when the inputs or outputs are primitives. In general, the names of functional interfaces that have a specialization for the input type parameter are preceded by the appropriate primitive type, for example, `DoublePredicate`, `IntConsumer`, `LongBinaryOperator`, `IntFunction`, and so on. The `Function` interface has also variants for the output type parameter: `ToIntFunction<T>`, `IntToDoubleFunction`, and so on. Keep in mind that they're only a starter kit. You can always make your own if needed! It is often recommended to use your own interfaces because a domain-specific name can help with program comprehension and maintenance.

### Common functional interfaces in Java 8
![Common functional interfaces in Java 8](https://image.prntscr.com/image/lJQwo5gYTAyAXMEin2phBA.png)

### Examples of lambdas with functional interfaces
![Examples of lambdas with functional interfaces](https://image.prntscr.com/image/JrexPuUiTsGxsK2Iekgrug.png)

### What about exceptions, lambdas, and functional interfaces?
Note that none of the functional interfaces allow for a checked exception to be thrown. You have two options if you need a lambda expression to throw an exception: define your own functional interface that declares the checked exception, or wrap the lambda with a `try/catch` block.

Example of explicitly declared checked exception of your own functional interface:
```
@FunctionalInterface
public interface BufferedReaderProcessor {
    String process(BufferedReader b) throws IOException;
}
```

Example of explicitly catching the exception:
```
Function<BufferedReader, String> f = (BufferedReader b) -> {
    try {
        return b.readLine();
    } catch (IOException e) {
        throw new RuntimeException(e);
    }
};
```

### Type checking
The type of a lambda is deduced from the context in which the lambda is used. The type expected for the lambda expression inside the context (for example, a method parameter that it's passed to or a local variable that it's assigned to) is called the _target type_.

### Deconstructing the type-checking process of a lambda expression
![Deconstructing the type-checking process of a lambda expression](https://image.prntscr.com/image/Hs9OC9yTRP_oPvZaAGwrcQ.png)

The type-checking process is deconstructed as follows:
* First, you look up the declaration of the _filter_ method.
* Second, it expects as the second formal parameter an object of type _Predicate<Apple>_ (the target type).
* Third, _Predicate<Apple>_ is a functional interface defining a single abstract method called _test_.
* Fourth, the method _test_ describes a function descriptor that accepts an _Apple_ and returns a _boolean_.
* Finally, any actual argument to the _filter_ method needs to match this requirement.

Note that if the lambda expression were throwing an exception, then the declared `throws` clause of the abstract method would also have to match.

### Restrictions on local variables. Closure.
You may have heard of the term _closure_ and may be wondering whether lambdas meet the definition of a closure (not to be confused with the Clojure programming language). To put it scientifically, a _closure_ is an instance of a function that can reference nonlocal variables of that function with no restrictions. For example, a closure could be passed as argument to another function. It could also _access_ and _modify_ variables defined outside its scope. Now Java 8 lambdas and anonymous classes do something similar to closures: they can be passed as argument to methods and can access variables outside their scope. But they have a restriction: they can't modify the content of local variables of a method in which the lambda is defined. Those variables have to be implicitly final. It helps to think that lambdas close over _values_ rather than _variables_. As explained previously, this restriction exists because local variables live on the stack and are implicitly confined to the thread they're in. Allowing capture of mutable local variables opens new thread-unsafe possibilities, which are undesirable (instance variables are fine because they live on the heap, which is shared across threads).

## Method reference
### Examples of lambdas and method reference equivalents
![Examples of lambdas and method reference equivalents](https://image.prntscr.com/image/GPDKtRUpQ3SVCocM385y7Q.png)

You can think of method references as syntactic sugar for lambdas that refer only to a single method because you write less to express the same thing.

### Recipe for constructing method references
There are three main kinds of method references:
1. A method reference to a _static method_ (for example, the method `parseInt` of `Integer`, written `Integer::parseInt`)
1. A method reference to an instance of an arbitrary type (for example, the method `length` of a `String`, written `String::length`)
1. A method reference to an _instance method of an existing object or expression_ (for example, suppose you have a local variable `expensiveTransaction` that holds an object of type `Transaction`, which supports an instance method `getValue`; you can write `expensiveTransaction::getValue`)

The second and third kinds of method references may be a bit overwhelming at first. The idea with the second kind of method references such as `String::length` is that you're referring to a method to an object that will be supplied as one of the parameters of the lambda. For example, the lambda expression `(String s) -> s.toUpperCase()` can be rewritten as `String::toUpperCase`. But the third kind of method references refers to a situation when you're calling a method in a lambda to an external object that already exists. For example, the lambda expression `() -> expensiveTransaction.getValue()` can be rewritten as `expensiveTransaction::getValue`. This third kind of method reference is particularly useful when you need to pass around a method defined as a private helper. For example, say you defined a helper method `isValidName`:
```
private boolean isValidName(String string) {
    return Character.isUpperCase(string.charAt(0));
}
```
You can now pass this method around in the context of a `Predicate<String>` using a method reference:
```
filter(words, this::isValidName)
```
**Recipes for constructing method references for three different types of lambda expressions**
![Recipes for constructing method references for three different types of lambda expressions](https://image.prntscr.com/image/0cz0tm9eTiqYe0FqHO8OXQ.png)
Note that there are also special forms of method references for constructors, array constructors, and super-calls. Let's apply method references in a concrete example. Say you'd like to sort a `List` of strings, ignoring case differences. The `sort` method on a `List` expects a `Comparator` as parameter. You saw earlier that `Comparator` describes a function descriptor with the signature `(T, T) -> int`. You can define a lambda expression that leverages the method `compareToIgnoreCase` in the `String` class as follows (note that `compareToIgnoreCase` is predefined in the `String` class):
```
List<String> str = Arrays.asList("a","b","A","B");
str.sort((s1, s2) -> s1.compareToIgnoreCase(s2));
```
The lambda expression has a signature compatible with the function descriptor of `Comparator`. Using the recipes described previously, the example can also be written using a method reference as follows, which is more to the point:
```
List<String> str = Arrays.asList("a","b","A","B");
str.sort(String::compareToIgnoreCase);
```
Note that the compiler goes through a similar type-checking process as for lambda expressions to figure out whether a method reference is valid with a given functional interface: the signature of the method reference has to match the type of the context.

### Summary
* A _lambda expression_ can be understood as a kind of anonymous function: if doesn't have a name, but it has a list of parameters, a body, a return type, and also possibly a list of exceptions that can be thrown.
* Lambda expressions let you pass code concisely.
* A _functional interface_ is an interface that declares exactly one abstract method.
* Lambda expression can be used only where a functional interface is exprected.
* Lambda expressions let you provide the implementation of the abstract method of a functional interface directly inline and _treat the whole expression as an instance of functional interface_.
* Java 8 comes with a list of common functional interfaces in the `java.util.function` package, which includes `Predicate<T>`, `Function<T, R>`, `Supplier<T>`, `Consumer<T>`, and `BinaryOperator<T>`.
* There are primitive specializations of common generic functional interfaces such as `Predicate<T>` and `Function<T, R>` that can be used to avoid boxing operations: `IntPredicate`, `IntToLongFunction`, and so on.
* The execute around pattern (that is, you need to execute a bit of behavior in the middle of code that's always required in a method, for example, resource allocation and cleanup) can be used with lambdas to gain additional flexibility and reusability.
* The type expected for a lambda expression is called the _target_ type.
* Method references let you reuse an existing method implementation and pass it around directly.
* Functional interfaces such as `Comparator`, `Predicate`, and `Function` have several default methods that can be used to combine lambda expressions.