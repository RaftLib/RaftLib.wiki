So there's this <tt>exe()</tt> function implemented within the [map.hpp](https://github.com/jonathan-beard/RaftLib/blob/master/raftinc/map.hpp) file. It is actually a template function which looks something
like this:
```cpp
template< class scheduler           = simple_schedule, 
          class allocator           = dynalloc,
          class parallelism_monitor = basic_parallel > 
   void exe()
{
   //some implementation
}
```
The main reason to have these template parameters is to swap out the scheduler, allocator, and parallelization
implementation quickly...if needed by the end programmer. Almost all the examples I've shown in the code (in
fact all of the ones as of this writing) use the default template parameters, however I expect that won't always
be the case as more of these "plug-ins" are developed. We'll break each one of these down, along with the plug-in
interface for each. 

Starting at the entrance to the function, it:
*  Breaks sub-maps that were added into this map, into their substituent compute kernels so
that this map may schedule them.
*  The map is checked for connectivity using functions found in [graphtools.hpp](https://github.com/jonathan-beard/RaftLib/blob/master/raftinc/graphtools.hpp) to performa a search through the graph for unconnected edges
(remember, we've already done a type check at link time).
*  Next, the allocator is instantiated and invoked on it's own thread. The time of thread termination
is really up to the actual allocator. The main reason to have this is to dynamically monitor the health
of the allocations throughout the system. The least the allocator must do, is traverse the graph and
allocate memory for the compute kernel edges. 
* 