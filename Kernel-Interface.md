RaftLib constructs applications by linking together strings of compute kernels
(which in RaftLib are sub-classes of _raft::kernel_).There are many ways to
describe this type of model: communicating sequential processes, data-flow,
stream processing, job-shop networks, task programming, reactive programming, etc.
There are hundreds of names for what is basically the exact same paradigm. 
MapReduce is a small subset of this much broader paradigm.

**Definitions**
* **sequential** - a single thread of execution, for the purposes of this 
page that includes user-space threads as well as kernel scheduled threads. 
Sequential means just one thread with temporal ordering internally that 
flows forward in time with program order as specified. Sequential in this
definition could include [instruction level parallelism](https://en.wikipedia.org/wiki/Instruction-level_parallelism).

A kernel in RaftLib is itself a **sequential** chunk of code at the 
operating system/run-time level (let us exclude instruction level
parallelism from our definition of sequential for the moment). It
interacts with other kernels through ports (a term used in most [flow-based](https://en.wikipedia.org/wiki/Flow-based_programming) models. 

Not quite a kernel interface, but a decorator...goes here
```cpp
raft::manip< raft::parallel::process, raft::vm::isolate >::bind( b,c,d,... );
a >> b
```