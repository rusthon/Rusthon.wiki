The JavaScript backend uses special syntax inspired by Golang to make working with WebWorkers clean and simple.

Blocking Assignment
-------------
Waits until the next message comes from myworker.
```go
result = <- myworker
```

Non-blocking Select
-------------------
Continues if worker currently has no new messages.
```go
select:
  case result = <- myworker1:
    print result
  case result = <- myworker2:
    print result
```

Define WebWorker Code
----------------------
```python
with webworker:
  def mywebworkerfunction(a):
    ...
```

Multiple Return Data
-----------
Spawned objects can return a data stream to the main thread using `self <- object`.
The `send` method is called the worker is written to from the main thread using `worker <- object`.
Note: if sending objects from the main thread to the worker, you must restore the `__proto__` property of the object sent, if you will call methods on it in the webworker.

```python
with webworker:
  class Worker:
    def send(self, input):
       self <- 'hello'
       self <- 'world'
       return 'foobar'
```