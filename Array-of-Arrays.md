1D Array
--------------
```go
arr = []int(1,2,3)
```

2D Array
--------------
`[][]T(...)` translates to a variable sized vector of vectors.  `None` is allowed as a sub-vector because each sub-vector is wrapped by `std::shared_ptr`.  Array comprehensions can be used in the constructor as sub-vectors.
https://github.com/rusthon/Rusthon/blob/master/regtests/c%2B%2B/array_of_arrays.py
```go
	arr = [][]int(
		(1,2,3),
		(4,5,6,7,8),
		None,
		(x for x in range(20)),
	)
```

2D Array of Objects
--------------
```go
arr = [][]MyClass( ... )
```
https://github.com/rusthon/Rusthon/blob/master/regtests/c%2B%2B/array_of_arrays_objects.py

3D Array
--------
TODO