###How to link compute kernels

So there's lots of ways to link compute kernels. So we'll start with the simple in-line connection. First we'll need a map object:
```cpp
raft::map m;
```
We'll also need some compute kernels:
```cpp
kernel source;
kernel destination;
```

Before we go over linking, it must be said that it is assumed that each link has the same time (within the current implementation). In past versions (and will be again in the future) type conversion can take places (just need to make it a bit more efficient). Getting on to the link connection, hhere's a few variations on a simple sequential link:
```cpp
/**
 * Assumes source only has a single output
 * port and destination has only a single
 * input port, otherwise an exception will
 * be thrown. 
m += source >> destination;

/**
 * Assumes that source has an output port 
 * named "output" and that destination has
 * a single input port
 */
m += source[ "output" ] >> destination;

/** 
 * Assumes that the source has an output
 * port named "output" and that destination
 * has an input port named "input"
 */
m += source >> destination[ "input" ];

/**
 * Of course, both kernels can also have 
 * named ports
 */
m += source[ "output" ] >> destination[ "input" ];
```

The current release doesn't yet support it, but you will soon be able to chain these further as in:
```cpp
kernel middle;
m += source >> middle >> destination;
```
So that source connects to middle which connects to the destination. There's also more complicated ways to connect compute kernels that enable explicit task parallelization (each kernel that I've shown so far is linked and executed in a pipe-lined parallel fashion). There is a difference between explicit parallelization and auto-parallelization which I'll note as they come up.

Explicit parallelization means linking a number of kernels together as a single "pipeline" stage within a streaming graph. As an example (pulled from the rbzip2 application in examples/general/rbzip2):
```cpp
    /** declare kernels **/
    fr_t reader( inputfile,
                 num_threads /** manually set threads for b-marking **/ );
    fw_t writer( outputfile, 
                 num_threads /** manually set threads for b-marking **/ );
    comp c( blocksize, 
            verbosity, 
            workfactor );
    
    /** set-up map **/
    raft::map m;
    
    /** 
     * detect # output ports from reader,
     * duplicate c that #, assign each 
     * output port to the input ports in 
     * writer
     */
    m += reader <= c >= writer;
```
Lets walk through this example. We start off by instantiating our kernels, and instantiating our map. The reader and writer objects both have multiple output ports (they also instantiate the raft::parallel_k class that extends raft::kernel). The parallel_k class tells the run-time that ports can be added safely to any kernels that extend it. It also means that there is a manual kernel count function built in that can be used as well. This is what we've used in this instance since I wanted to benchmark specific numbers of threads. Moving to the actual linking operation, you should notice that there's a <tt>reader</tt>, <tt>c</tt>, and <tt>writer</tt>. There's only a single user-instantiated <tt>c</tt> kernel. The <tt>"<="</tt> operator tells the runtime that we intend on splitting the streams as wide as we can, and that the user has provided either enough ports (we'll get to this in a second), or a kernel that can safely be duplicated. In this case, we've provided <tt>c</tt> which can be <tt>cloned()</tt> by the run-time at will. The topology that this produces is a simple split/join topology where the run-time has duplicated the <tt>c</tt> kernel enough times to match the port count of the <tt>reader</tt> and <tt>writer</tt> kernels. 