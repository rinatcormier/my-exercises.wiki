## Notes from [Java 8 & 9 in Action](https://www.manning.com/books/java-8-and-9-in-action) book.
### Chapter 4. What are streams
The Stream API in Java 8 lets you write code that's
* _Declarative_ - More concise and readable
* _Composable_ - Greater flexibility
* _Parallelizable_ - Better performance
### Chapter 4. Getting started with streams
Collections in Java 8 support a new `stream` method that returns a stream (the interface definition is available in `java.util.stream.Stream`). You can also get streams in various other ways (for example, generating stream elements from a numeric range or from I/O resources).
What exactly is a _stream_? A short definition is "a sequence of elements from a source that supports data processing operations". Let's break down this definition step by step:
* _Sequence of elements_ - Like a collection, a stream provides an interface to a sequenced set of values of a specific element type. Because collections are data structures, they're mostly about storing and accessing elements with specific time/space complexities (for example, an `ArrayList` vs. a `LinkedList`). But streams are about expressing computations such as `filter`, `sorted`, and `map` that you saw earlier. Collections are about data; streams are about computations.
* _Source_ - Streams consume from a data-providing source such as collections, arrays, or I/O resources. Note that generating a stream from an ordered collection preserves the ordering. The elements of a stream coming from a list will have the same order as the list.
* _Data processing operations_ - Stream support database-like operations and common operations from functional programming languages to manipulate data, such as `filter`, `map`, `reduce`, `find`, `match`, `sort`, and so on. Stream operations can be executed either sequentially or in parallel.

In addition, stream operations have two important characteristics:
* _Pipelining_ - Many stream operations return a stream themselves, allowing operations to be chained and from a larger pipeline. This enables certain optimizations that we explain in the next chapter, such as _laziness_ and _short-circuiting_. A pipeline of operations can be viewed as a database-like query on the data source.
* _Internal iteration_ - In contrast to collections, which are iterated explicitly using an iterator, stream operations do the iteration behind the scenes for you.

### Summary
Here are some key concepts to take away from this chapter:
* A stream is a sequence of elements from a source that supports data processing operations.
* Streams make use of internal iteration: the iteration is abstracted away through operations such as _filter_, _map_, and _sorted_.
* There are two types of stream operations: intermediate and terminal operations.
* Intermediate operations such as _filter_ and _map_  return a stream and can be chained together. They're used to set up a pipeline of operations but don't produce any result.
* Terminal operations such as _forEach_ and _count_ return a nonstream value and process a stream pipeline to return a result.
* The elements of a stream are computed on demand.