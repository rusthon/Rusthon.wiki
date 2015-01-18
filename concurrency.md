Python has many frameworks and libraries for concurrent programming, too many, just take a look at the standard library docs on concurrency:
https://docs.python.org/3/library/concurrency.html

Perhaps, the best thing about the Go language, is you do not have to read some huge document like above.  You can jump right into concurrent programming with the simple syntax it provides to send and receive data on channels.

Rusthon supports concurrency with channels and `<-` syntax inspired by Go.  This is supported in the Go, Rust and C++ backends.  The Rust backend uses the channel implementation from its standard library.  The C++ backend uses **cpp-channel** by Alex Horn.  Note cpp-channel is included in Rusthon's source, and gets built along with your code if you use channels: https://github.com/rusthon/Rusthon/blob/master/pythonjs/runtime/c%2B%2B/cpp-channel.h

channels
--------
The builtin function `channel` is called with the data type of the channel, it returns two channel objects: the sender and receiver.

**rusthon**
```python
sender, recver = channel(int)
```
Note, when using the Rust backend, these two channel objects are distinct types, while in Go and C++ they are actually the same object, because sending and receiving can be done on the same channel.  This is just an implementation detail, the only practical difference is that you have more strongly typed channels when using the Rust backend.

**rust output**
```rust
let (sender,recver) = channel::<int>();
```

**go output**
```go
sender := make(chan int); recver := sender
```

**c++ output**
```c++
auto sender = cpp::channel<int>{};
auto recver = sender;
```
