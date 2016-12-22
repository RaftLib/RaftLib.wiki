The memory model for RaftLib is quite simple, and can be summarized as FIFO with respect to **ports**
and standard C/C++ within the compute kernel, for those that don't want to read further.

**Terms**
* **Enqueue** - used in place of head or tail of a FIFO to avoid confusion. This term indicates
that an item is inserted into a FIFO. In RaftLib's case, all ports are abstracted as FIFOs.
* **Dequeue** - used in place of head or tail of a FIFO to avoid confusion. This term indicates
that an item is popped (removed) from a FIFO. In RaftLib's case, all ports are abstracted as FIFOs.

**The Model**
RaftLib views ports as the primary abstraction for communicating between compute kernels, 
in fact it is the only way two kernels should be communicating in RaftLib. There are varying
levels of ordering implied by each port, however there are several guarantees that are given.
* **single port ordering** - given message _i_ inserted into a port at time _t_ and message
_i+1_ inserted at time _t+1_, _i_ will always be received at the 
* **multi path routing** - given TODO FINISH ME
**Single Producer Single Consumer** 