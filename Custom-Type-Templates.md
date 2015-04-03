![customtypes](http://rusthon.github.io/Rusthon/images/RusthonCustomTypes.svg)

When using the C++ backend the translator will use standard C++11 template arrays and smart pointers.  You can configure the translator to instead output your own custom types by blocking code under `with syntax(...):` and defining a JSON config file.

[weakref example](https://github.com/rusthon/Rusthon/blob/master/examples/unreal_cyclic_weakptr.md)
