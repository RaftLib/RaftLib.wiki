TODO, Write Me

Not quite a kernel interface, but a decorator...goes here
```cpp
auto force_b( raft::manip< raft::parallel::process, raft::vm::isolate >( b ) );
a >> force_b
```