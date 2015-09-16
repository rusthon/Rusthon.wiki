* [test runner source code](https://github.com/rusthon/Rusthon/blob/master/regtests/test-rust.py)
* [rust reg tests source code](https://github.com/rusthon/Rusthon/tree/master/regtests/rust)
* [rust regression test results](https://github.com/rusthon/Rusthon/blob/master/regtests/regtest-report-rust.md)

Gotchas
-------
* it is not safe to use `list.append` because in rust that method is defined to take another list/vector and drain its items into list.  You should use `list.push` instead, and read the document for rusts vector class: http://doc.rust-lang.org/std/vec/struct.Vec.html