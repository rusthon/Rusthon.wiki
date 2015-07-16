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