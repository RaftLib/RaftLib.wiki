###Building Kernels

All kernels within RaftLib extend the base raft::kernel class. It defines an interface for building more advanced objects. It cannot be instantiated as is. For one, it wouldn't be very interesting, and two it contains pure virtual functions which the compiler should complain about if no implementation exists.  Lets take a look at what an extension should look like:

```cpp
#include <raft>

class someclass : public raft::kernel
{
public:
    someclass()
    {
       /** 
        * you'll want to add ports, that's how
        * you communicate with the outside world
        */
       input.addPort< int >( "a" /** name them whatever you like **/);
       /** you can even chain like-typed ports in one invocation **/
       output.addPort< float >( "a" /** if you want, you can have same name as input **/, "b" );
       /** 
        * NOTE: names must be unique for each "side" of the kernel, i.e., across the 
        * input space all names must be unique, and across output as well, but output
        * can have the same name defined that exists within the input.
        */
    }
    virtual ~someclass() = default;

    virtual raft::kstatus run()
    {
       /** this is where you'll access ports, and do work **/
       /** 
        * There are two return types:
        * raft::proceed - usual return when you're not done, if you're
        * not a producer kernel (explained next), this should be the 
        * default return
        *
        * raft::stop - if you're a producer kernel (i.e., you have
        * output only, no input, you'll need to send this when you're
        * totally done producing output, otherwise the scheduler won't
        * know when to exit the application.
        */
       return( raft::proceed );
    }
};
```

There's another kernel type that can be extended that is designed for parallelizing producers or consumers, i.e. if you have an output or input that doesn't care about ordering, then you can extend <tt>raft::parallel_k</tt> in order to let the scheduler know that it can add input ports at will, without disrupting the output flow of data, or the correctness of the application.

```cpp
//TODO, finish this example
```

###Enabling cloning and parallelization.

First, you'll need to make a copy constructor for your kernel (class). Second, you'll need to add the CLONE() macro which inserts some C++ code within each compilation unit so your kernel can be cloned by the run-time without knowing specifically what the original arguments were, or even have specific type information about it. 

