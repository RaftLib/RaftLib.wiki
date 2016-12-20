RaftLib implements a data-flow/stream processing execution model. Each RaftLib application begins with the same _main_ thread as the application executes from. RaftLib applications specify **independent** sections of code by containing the code within kernel constructs. Each kernel can be thought of as a component connected to the outside world by ports or wires. Each port has directionality, for RaftLib either **input** or **output**. Complex applications can be built from composing kernel components into more complex graphs. A kernel containers only link to outside state (aside from the constructor and specially denoted objects) is through these ports. This port-centric interface means that the application developer doesn't have to care how each kernel is connected, just that the link is specified (and this is the only guarantee given to the programmer). Each kernel can be executed sequentially or in parallel, completely asynchronously or synchronously depending on the runtime and hardware available. 

Giving the programmer an interface that frees them from low level details of resource mapping/allocation/etc. lets them focus on the algorithm and not placement/optimization. The feedforward and explicit syntax (user specified ordering) enable lock free parallelism as well, which frees the programmer from having to think about how data is transferred, again, freeing them to focus on the algorithm. Execution order of any given _raft::kernel_ sub-class cannot be guaranteed 
outside of the data-flow path defined by the programmer through links (i.e., given kernels a,b,c the order of execution
of **a** then **b** then **c** can never be guaranteed, only that the data from **a** will always flow to **b**, and the data from **b** will always flow to **c** if that is the linkage specified by the programmer). 

With RaftLib's model, the programmer creates objects that extend _raft::kernel_. These objects are added to a _raft::map_ object. The runtime can choose to execute them in separate processes, threads, thread pools, or fibers (green threads/user-space threads). This execution can be multi-node (not currently implemented in GitHub version) or single node. Yet additional features that can be added include GPGPU and FPGA support (email @jonathan-beard if interested). Basically a RaftLib kernel can execute on any resource to which executable code is available (or can be compiled). In RaftLib kernels can migrate from one resource to another on the fly (with a few exceptions). 

The link type of RaftLib must be completely agnostic application topology specified, and only decided
once execution resources have been chosen by the runtime. Links implement a generic FIFO interface which
is flexible enough to be implementable for almost every possible link type. Buffer sizing is also guaranteed
to be sufficient for the execution (i.e., no need to attempt to size links). This is accomplished by 
blocking on a call to allocate more space than is available for a single item until the buffer either 
has space or it is re-allocated to a larger size. The buffer is guaranteed to have at least two entries
of the type size specified for the port (there are min/max limits set within the run-time at compile 
to prevent the off-chance of a run-away buffer allocation). 

The runtime should allow *submap* objects with multiple potential graph topologies for a specific task 
(e.g., multiple search kernels). These can be nested within other *submap* objects, or added to a larger
_raft::map_ object. The _raft::map_ container is not designed to be nested, however there could be multiple
_raft::map_ containers defined within a given program and they can execute concurrently if the _raft::map.barrier()_
function is used. The _raft::map.exe()_ function should be used to block at the end of an application for 
each defined map so that the main thread waits until all child threads have executed and shut down. 