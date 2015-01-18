A list in regular Python can hold a variable number of items of any type, they do not all have to be of the same type.  An array in regular Python also has dynamic size, but constrained to items of a single type.

How lists and arrays work in Rusthon depends on the target backend.  JavaScript lists (called Arrays) support the regular Python rules for a list, so when using the JavaScript backend, there is not much you have to think about.
```python
a = [1, None, "hello"]
```
The above list syntax is compatible with the JavaScript backend.

For the other backends: Go, Rust and C++, a list is translated to the native vector type, and needs to be typed, the syntax is inspired by Go.
```go
a = []int( 1,2,3 )
```
As a special case, a list than contains a literal int, float, or string, will have its type inferred automatically.  Below produces the same results as above.
```python
a = [1,2,3]
```
In both cases above the list will become `std::vector<int>` with the C++ backend.

Fixed sized arrays can be created with this syntax:
```go
a = [4]int(1,2,3,4)
```
Above creates a fixed size array of length 4, this becomes `std::array<int>` with the C++ backend.

Array comprehension syntax:
```go
a = []int( x for x in range(10) )
```