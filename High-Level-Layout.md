###Philosophy
Writing parallel code is hard, lets make it easy. Any hardware details 
should be abstracted away. Lets concentrate on figuring out how to make
the run-time handle everything that it has knowledge of, and enable the
programmer to focus on building algorithms.

###Twenty Thousand Foot View
At it's core, we're enabling connecting compute kernels with C++ streaming
operators, so we want something like this:
```cpp
raft::map m;
m += src_kernel >> destination_kernel;
m.exe();
```
Which seems simple enough. Lets break down what needs to happen:
* Operator overload for <tt>\>\></tt> operator. which takes two kernels.
* RaftLib needs functions that:
   * check to see if src\_kernel has a single output port
   * check to see if destination\_kernel has a single input port
   * check the types of both the the input and output port to ensure they are compatible
   * decide where to run (which type of processor, which processor, and even which node)
   * once the compute resource is chosen, and mapping decided, there needs to be something that allocates the right type of memory.
* To enable broadcasting and reduce syntax as in:
  ```cpp
  /** fake names used for brevity **/
  randgen gaussian;
  kernel  stoch_function /** 8 input ports **/;
  kernel  print;
  //make 8 of gaussian, link then to stoc_function, stream to print
  raft::map += gaussian >= stoch_function >> print;
  ```

* A func