The command line option `--go` is used to enable the Golang backend.  Example:
```bash
transpile myscript.py --go
```

The Go backend is fully statically typed, and follows many of the same syntax and restrictions as the C++ and Rust backends.  Primitive types are heap allocated, like integers and floats.  Any container type (array or map), or user class, are stack allocated.

Examples
---------
* [regression tests](https://github.com/rusthon/Rusthon/tree/master/regtests/go)


