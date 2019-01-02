When you override the `equals` method, you must adhere to its general contract. Here is the contract, from the specification for `Object`:
* _Reflexive_: For any non-null reference value `x`, `x.equals(x)` must return `true`.
* _Symmetric_: For any non-null reference values `x` and `y`, `x.equals(y)` must return `true` if and only if `y.equals(x)` returns `true`
* _Transitive_: For any non-null reference values `x`, `y`, `z`, if `x.equals(y)` returns `true` and `y.equals(z)` returns `true`, then `x.equals(z)` must return `true`.
* _Consistent_: For any non-null reference values `x` and `y`, multiple invocations of `x.equals(y)` must consistently return `true` or consistently return `false`, provided no information used in `equals` comparisons is modified.
* For any non-null reference value `x`, `x.equals(null)` must return `false`.