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