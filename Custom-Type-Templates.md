![customtypes](http://rusthon.github.io/Rusthon/images/RusthonCustomTypes.svg)

When using the C++ backend the translator will use standard C++11 template arrays and smart pointers.  You can configure the translator to instead output your own custom types by blocking code under `with syntax(...):` and defining a JSON config file.

* [simple example](https://github.com/rusthon/Rusthon/blob/master/examples/custom_syntax.md)
* [weakref example](https://github.com/rusthon/Rusthon/blob/master/examples/unreal_cyclic_weakptr.md)

JSON Format
-----------
The C++ translator type configuration format.  Replace `My*` with your own types.

@myconfig.json
```json
{
	"vector"   : {
		"template": "MyArray<%s>",
		"append"  : "myappend",
		"len"     : "mylen"
	},
	"string" : {
		"type": "MyString",
		"new" : "MyString(%s)"
	},
	"shared" : {
		"template" : "MySharedRef<%s>",
		"type"     : "MySharedRef",
		"reset"    : "myreset"
	},
	"weakref": {
		"template": "MyWeakref<%s>",
		"type": "MyWeakref",
		"lock": "mylock",
		"reset": "myreset",
		"valid": "myvalid"
	}
}
```