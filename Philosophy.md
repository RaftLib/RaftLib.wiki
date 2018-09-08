### Philosophy
Writing parallel code is hard, lets make it easy. Any hardware details 
should be abstracted away. Lets concentrate on figuring out how to make
the run-time handle everything that it has knowledge of, and enable the
programmer to focus on building algorithms.

### Notes
This is a more technical description starting, as the title suggests, 
from a high level and extending to a low level. I'd like this page to 
begin linking to the lower levels of description so that programmers
wishing to hack on RaftLib, can simply go from the high level, directly
to the parts they're interested in. 

### Hacking Rules
I'll take requests, pull requests, etc. from any source. The original code is 
mostly 3 spaces per tab, I've since moved on to 4 and am slowly migrating the 
code. I prefer coding to the latest standard. As of right now C code is <em>c99</em>
and C++ is <em>c++14</em>. A few notes on syntax:
* If you have an if statement, put a curly brace after it as in

  ```cpp
  if( condition )
  {
      //do something
  }
  ```
  I won't accept code with bare conditionals. It's far too easy to miss something. 
* If you have long template conditionals for [SFINAE](https://en.wikipedia.org/wiki/Substitution_failure_is_not_an_error) 
  pull them out of the template function for which they are intended to be used as in this [example]     (http://www.jonathanbeard.io/blog/2016/04/01/template-type-sizing.html) so that test cases may be used separate
from the function to test the logic of both the conditional and the function itself.
* If you're using std integer types, use the C++ version as in <tt>std::uint8_t</tt>. This also goes for most of the
other C++ versions of older C headers.
* It is inevitable that we write some non-portable code (as evidenced by the fun I'm having with porting to Windows),
I totally understand. If you do, however, make sure you have conditional compilation rules so that people on 
other platforms won't be surprised when their apps stop working.
* CI. If you have build conditions not covered under the current Travis CI yaml file, add them. 

### Requirements Description (feel free to add more)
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
  raft::map m;
  m += gaussian >= stoch_function >> print;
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
