![customtypes](http://rusthon.github.io/Rusthon/images/RusthonCustomTypes.svg)

When using the C++ backend the translator will use standard C++11 template arrays and smart pointers.  You can configure the translator to instead output your own custom types by blocking code under `with syntax(...):` and defining a JSON config file.

* [simple example](https://github.com/rusthon/Rusthon/blob/master/examples/custom_syntax.md)
* [weakref example](https://github.com/rusthon/Rusthon/blob/master/examples/unreal_cyclic_weakptr.md)
