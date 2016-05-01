###Philosophy
Writing parallel code is hard, lets make it easy. Any hardware details 
should be abstracted away. Lets concentrate on figuring out how to make
the run-time handle everything that it has knowledge of, and enable the
programmer to focus on building algorithms.

###Requirements Description (feel free to add more)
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

  we must have a function that traverses the graph to:
  * match <tt>\<=</tt> and <tt>\>=</tt> operators within the graph
  * duplicate the right compute kernels, along with all associated data structures
  * connect ports to the correct compute kernels to match (e.g., in the above example the RaftLib runtime would duplicate the gaussian kernel eight times and connect it to the stoch\_function's input ports).
* To enable use of the <tt>raft::order::out</tt> stream modifier as in the following example:

  ```cpp
  kernel a,b,c;
  raft::map m;
  m += a >> raft::order::out >> b;
  m += b >> raft::order::out >> c;
  m.exe();
  ```
  
  we need yet more infrastructure to:
  * detect single entry, single exit (SESE) regions bounded by <tt>raft::order::out</tt> (the exception being a single <tt>raft::order::out</tt> in which case the solution is rather trivial).
  * in addition to kernel duplication, we need the ability to add input/output ports on the compute kernels bounding the SESE regions (e.g., we duplicate the kernels within the SESE region, link them together in the same order as the programmer specified topology, then need to add output/input ports onto the existing topology). 
  * This happens at run-time, and potentially throughout the lifetime of the application so we also need to add to the specification locking/exclusion for the time-frame that the run-time is adding in compute kernels so that the new compute kernel section isn't used until it's read.
* We also can't forget that we need a way for the user to interact with the runtime. Experience suggests
that the best way for this to happen is through standard FIFO commands.
* Lastly, to remain relevant, RaftLib must remain compatible with the C++ stdlib and most of the Boost libraries. 

