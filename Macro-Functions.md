Macro functions are defined inline with special `with` blocks.

```python
with T as "std::vector<int>":
   v = new( T(1,2,3) )
```

https://github.com/rusthon/Rusthon/blob/master/examples/macro_templates.md