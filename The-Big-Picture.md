The Raft Library is built to bring together systems programming techniques and algorithms from the high performance computing community and apply them to the big data analytics world that is currently dominated by very high level language constructs. The project was started by people who started programming in C and C++, and by those who found themselves doing data analytics in Perl/Python/Mathematica because it was easier to use. This ran into a wall when scaling (and is such for just about everyone). HPC communities deal with petabyte scale data sets, thousands of processor nodes, and heterogeneous processor systems. Yet optimal programming for these environments is something that only a few should have to experience as it requires knowledge that shouldn't have to be known by a single person. Data scientists shouldn't have to know low level details, and the engineers shouldn't have to re-engineer/re-algorithm code from data scientists to scale it. The problem we're trying to solve and driving force behind this library is to make parallel programming as simple, and easy as possible for as many people as possible.

The Raft parallel runtime system begins by dividing compute into stateful classes called "kernels." Each kernel should contain all the state that is needed for computation. To do this we need a class or struct along with a function that can be called over and over. The best model for this at the time was Java's _runable_ or _callable_ objects. The C++ framework provides virtual functions which we can use to emulate this behavior (everything is virtual in Java right :) ). Some might say that virtual functions are slow. The answer to this, is another question. Slower than what? There's a nice Stack Overflow article ([link](http://stackoverflow.com/questions/113830/performance-penalty-for-working-with-interfaces-in-c)) which provides some details. Basically as long as you put more than a few ops inside the virtual function then the overhead is minimal. Calling the function many times reduces the overhead even further (i.e., calling on a nice warm cache is always better than calling on a cold one). Each of these compute kernels can run in parallel, either on a separate thread or in a thread pool (currently provided by [Sandia National Lab's QThreads Project](https://github.com/Qthreads/qthreads)). One issue with concurrent kernels and C++ is that the user could potentially still inject state through global variables or references into the kernel. I hope to fix this issue with language extension proposals, but have yet to have time ([see my rant on CPPNow about a pure keyword](http://cppcast.com/2016/03/jonathan-beard/)). 

## Ports & Allocations
The next issue is to provide a simple means of allocating and synchronizing memory. One of the biggest issues for parallel program developers is where to allocate memory, how to allocate it (shared memory, stack, heap, etc.) and then how to synchronize it between other threads. There are many heavyweight solutions (mutex, semaphore, spinlock, etc.) and a few lighter weight ones (_mwait_). There are also atomic variables (which are often implemented with the same types of mechanisms used in locks). Most programmers that write applications have only a cursory idea of what these constructs do, and employ them badly (my favorite example is the fluidanimate application in Parsec, see the lock around the reduce with a single floating point accumulate [file link](https://github.com/bamos/parsec-benchmark/blob/master/pkgs/apps/fluidanimate/src/pthreads.cpp) around line 733

```cpp
if( border[ index ] )
{
   pthread_mutex_lock(&mutex[index][ipar % MUTEXES_PER_CELL]);
   cell->density[ipar % PARTICLES_PER_CELL] += tc;
   pthread_mutex_unlock(&mutex[index][ipar % MUTEXES_PER_CELL]);
}
```

an experienced developer would likely have written this much differently by breaking the reduce into larger chunks). The Raft library tries to nudge the programmer into embracing lock free programming, where this accumulate would be expressed as a streaming reduction which implicitly chunks the join operation. 

The Raft library handles the allocates for the programmer based on a port interface. When the programmer specifies a kernel connection:

```cpp
raft::map m;
raft::kernel a,b;
m += a[ "y0" ] >> b[ "x0" ];
m.exe();
```

The runtime decides first where to run the kernels a & b, then decides what type of memory to allocate. An initial guess is made as to the allocation size (see various [allocate](https://github.com/RaftLib/RaftLib/blob/master/raftinc/allocate.hpp) functions, from the [standard allocate](https://github.com/RaftLib/RaftLib/blob/master/raftinc/stdalloc.hpp) which is a fixed allocate to the slightly more advanced [dynamic allocator](https://github.com/RaftLib/RaftLib/blob/master/raftinc/dynalloc.hpp)). Along the way there are many heuristics that guide the buffer reallocator to size the buffers up and down as needed to maximize throughput through the overall application. Too large of buffers increases latency and increases the stress on the hardware (TLB, paging system, etc.). Too small of buffers and performance of up-stream kernels is stifled when [bursty behavior](http://www.jonathanbeard.io/blog/2016/09/04/managing-parallelism.html) causes compute kernels to block and stall. Current RaftLib main-line uses a branch and bound solution, however there is also a support vector machine guided approach that uses the built-in online instrumentation.

At the core of the ability to re-allocate buffers between compute kernels, is an efficient lock free mechanism to do so. The current solution is initiated through the dynamic allocator thread, however it is mediated through several intervening layers to maintain type agnosticism. Basically the top layer of RaftLib (the user facing layer) knows about types. The underlying run-time itself only cares about bytes. This makes developing on one end or the other rather easy. This also means that re-allocating is a bit tricky. Mediating the re-allocation and orchestrating the handoff between producer, consumer, and allocator is they [data manager](https://github.com/RaftLib/RaftLib/blob/master/raftinc/datamanager.tcc) class which is the wrapper for each buffer object within every port. 

**TODO, finish thought, deep dive on dynamic allocation method and how the in-place allocations work for SHM**

**TODO, go into need to re-integrate NUMA move in more generic manner so that it'll work with QThreads and the simple thread system**

With the state contained entirely inside a single compute kernel and the edge links generic, the runtime is very free to optimize the application as it sees fit. This includes distributed computation as well. The next phase in RaftLib evolution is re-building the distributed infrastructure to something that is production ready. This means handling several edge cases:
* cloning file systems (we'll handle this through LXC and fuse on Linux and through OS X's sandbox groups)
* TCP/UDP links between compute cores. These are tricky, and performance critical.
* Preserving locality based computation (i.e., computation that is tied to specific local resources like sensor input) will be handled by forcing directives (see issues page) to inform the run-time that these constraints exist. 
* Launching jobs remotely, with the correct byte ordering and the correct code to run. There are two solutions to this problem, fat binaries and on-demand compilation. They both have their places, but right now we're leaning towards on-demand compilation. For long running distributed jobs, the initial compilation hit is small compared the the performance gains of compiling native, optimized code.

TODO, finish thoughts...