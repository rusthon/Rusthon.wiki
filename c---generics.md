Below `myfunc` is defined twice, in each definition `x` is given a different type, `int` and `string`.

```python
def myfunc( x:int ):
	print( x * 100 )

def myfunc( x:string ):
	print( x + 'world' )
```
Now `myfunc` can be called with an int or string type.
```python
def main():
	myfunc( 10 )
	myfunc( 'hello' )
```
https://github.com/rusthon/Rusthon/blob/master/regtests/c%2B%2B/generics.py