When you override the `equals` method, you must adhere to its general contract. Here is the contract, from the specification for `Object`:
* _Reflexive_: For any non-null reference value `x`, `x.equals(x)` must return `true`.
* _Symmetric_: For any non-null reference values `x` and `y`, `x.equals(y)` must return `true` if and only if `y.equals(x)` returns `true`
* _Transitive_: For any non-null reference values `x`, `y`, `z`, if `x.equals(y)` returns `true` and `y.equals(z)` returns `true`, then `x.equals(z)` must return `true`.
* _Consistent_: For any non-null reference values `x` and `y`, multiple invocations of `x.equals(y)` must consistently return `true` or consistently return `false`, provided no information used in `equals` comparisons is modified.
* For any non-null reference value `x`, `x.equals(null)` must return `false`.

Putting it all together, here's a recipe for a high-quality `equals` method:
1. **Use the == operator to check if the argument is a reference to this object.** If so, return `true`. This is just a performance optimization but one that is worth doing doing if the comparison is potentially expensive.
1. **Use the `instanceof` operator to check if the argument has the correct type.** If not, return `false`. Typically, the correct type is the class in which the method occurs. Occasionally, it is some interface implemented by this class. Use an interface if the class implements an interface that refines the `equals` contract to permit comparisons across classes that implement the interface. Collection interfaces such as `Set`, `List`, `Map`, and `Map.Entry` have this property.
1. **Cast the argument to the correct type.** Because this cast was preceded by an `instanceof` test, it is guaranteed to succeed.
1. **For each "significant" field in the class, check if that field of the argument matches the corresponding field of this object.** If all these tests succeed, return `true`; otherwise, return `false`. If the type in Step 2 is an interface, you must access the argument's fields via interface methods; if the the type is a class, you may be able to access the fields directly, depending on their accessibility.

**When you are finished writing your `equals` method, ask yourself three questions: Is it symmetric? Is it transitive? Is it consistent?** And don't just ask yourself; write unit tests to check, unless you used AutoValue to generate your `equals` method, in which case you can safely omit the tests. Of course your `equals` method must also satisfy the other two properties (reflexivity and non-nullity), but these two usually take care of themselves.

Here are a few final caveats:
* **Always override `hashCode` when you override `equals`**.
* **Don't try to be too clever**. If you simply test fields for equality, it's not hard to adhere to the `equals` contract. If you are overly aggressive in searching for equivalence, it's easy to get into trouble. It is generally a bad idea to take any form of aliasing into account. For example, the `File` class shouldn't attempt to equate symbolic links referring to the same file. Thankfully, it doesn't.
* **Don't substitute another type for `Object` in the `equals` declaration.** It is not uncommon for a programmer to write an `equals` method that looks like this and then spend hours puzzling over why it doesn't work properly:
```
// Broken - parameter type must be Object!
public boolean equals(MyClass o) {
  ...
}
```