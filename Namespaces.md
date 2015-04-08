Rusthon supports normal C++ syntax for namespaces `::`, this allows you to easily integrate with external c++ libraries. note that below `[...]` is used to dereference the pointer (default vectors are wrapped by `std::shared_ptr`).
```c++
v = []int(1,2,3)
std::max_element( std::begin(v[...]), std::end(v[...]) )
```
[example](https://github.com/rusthon/Rusthon/blob/master/examples/namespaces.md)

namespace("")
---------------------
the builtin `namespace(...)` is translated to `using namespace ...` in c++.

```python
namespace("foo::bar")
```
