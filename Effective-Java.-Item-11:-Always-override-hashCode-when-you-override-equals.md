**You must override `hashCode` in every class that overrides `equals`.** If you fail to do so, your class will violate the general contract for `hashCode`, which will prevent it from functioning properly in collections such as `HashMap`, and `HashSet`. Here is the contract, adapted from the `Object` specification:
* When the `hashCode` method is invoked on an object repeatedly during an execution of an application, it must consistently return the same value, provided no information used in `equals` comparisons is modified. This value need not to remain consistent from one execution of an application to another.
* If two objects are equal according to the `equals(Object)` method, then calling `hashCode` on the two objects must produce the same integer result.
* If two objects are unequal according to the `equals(Object)` method, it is _not_ required that calling `hashCode` on each of the objects must produce distinct results. However, the programmer should be aware that producing distinct results for unequal objects may improve the performance of hash tables.

**The key provision that is violated when you fail to override `hashCode` is the second one: equal objects must have equal hash codes.** 

A good hash function tends to produce unequal hash codes for unequal instances. This is exactly what is meant by the third part of the `hashCode` contract. Ideally, a hash function should distribute any reasonable collection of unequal instances uniformly across all `int` values. Achieving this ideal can be difficult. Luckily it's not too hard to achieve a fair approximation. Here is a simple recipe:
1. Declare an `int` variable named `result`, and initialize it to the hash code `c` for the first significant field in your object, as computed in step 2.i.
1. For every remaining significant field `f` in your object, do the following:
   1. Compute an `int` hash code `c` for the field:
      1. If the field is of a primitive type, compute `Type.hashCode(f)`, where `Type` is the boxed primitive class corresponding to `f`'s type.
      1. If the field is an object reference and this class's `equals` method compares the field by recursively invoking `equals`, recursively invoke `hashCode` on the field. If a more complex comparison is required, compute a "canonical representation" for this field and invoke `hashCode` on the canonical representation. If the value of the field is `null`, use `0` (or some other constant, but `0` is traditional).
      1. If the field is an array, treat it as if each significant element were a separate field. That is, compute a hash code for each significant element by applying these rules recursively, and combine the values per step 2.ii. If the array has no significant elements, use a constant, preferably not `0`. If all elements are significant, use `Arrays.hashCode`.
   1. Combine the hash code `c` compared in step 2.i into result as follows: `result = 31 * result + c;`
1. Return `result`.

When you are finished writing the `hashCode` method, ask yourself whether equal instances have equal hash codes.