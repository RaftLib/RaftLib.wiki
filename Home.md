Welcome to the RaftLib wiki!
---------------

This page is intentionally left sparse. The point of the wiki is not to bore you to death, but provide a space to learn how to use the platform. 

## Application Programmer Level
* [Getting started](https://github.com/jonathan-beard/RaftLib/wiki/Getting-Started)
* [Building kernels](https://github.com/jonathan-beard/RaftLib/wiki/Building-Kernels)
* [Accessing data from within a kernel](https://github.com/jonathan-beard/RaftLib/wiki/Accessing-data-from-within-a-kernel)
* [Linking compute kernels](https://github.com/jonathan-beard/RaftLib/wiki/Linking-Kernels)
* [Generating pictures of RaftLib Kernels](https://github.com/RaftLib/RaftLib/wiki/Generating-Pictures-of-RaftLib-Graphs)
* Multi-node RaftLib
* Signaling

## Examples
Once you have RaftLib compiled and installed, compiling these examples with pkg-config (on Linux/MacOS) should be 
straightforward with:
```bash
g++ `pkg-config --cflags raftlib` <example.cpp> -o <example> `pkg-config --libs raftlib`
```
* [Hello World](https://gist.github.com/jonathan-beard/6a2fe1d9796cb7bb102cb8b34800fff1)
* [FizzBuzz](https://dearlovesoftware.com/2020/05/fizzbuzz-c-raftlib-example/)
* [Pi Estimator](https://github.com/RaftLib/RaftLib/blob/master/examples/general/pi/pisim.cpp)
* [Parallel Bzip2](https://github.com/RaftLib/RaftLib/blob/master/examples/general/rbzip2/rbzip2.cpp) - with write-up
at [link](https://medium.com/cat-dev-urandom/simplifying-parallel-applications-for-c-an-example-parallel-bzip2-using-raftlib-with-performance-f69cc8f7f962)

## Run-time Hacker Level
  * [High Level Layout](https://github.com/jonathan-beard/RaftLib/wiki/High-Level-Layout)
  * [Stream Operators](https://github.com/jonathan-beard/RaftLib/wiki/Stream-Operators)
  * [Exe() Function](https://github.com/jonathan-beard/RaftLib/wiki/Exe()-Function)
  * Memory, it's what streams are made of
  * Buffer Sizing
  * Partitioning
  * Mapping

## Specs (remember, it's a living document...always evolving)
 * [Execution Model](https://github.com/RaftLib/RaftLib/wiki/Execution-Model)
 * [Memory Model](https://github.com/RaftLib/RaftLib/wiki/Memory-Model)
 * [Kernel Interface **TODO**](https://github.com/RaftLib/RaftLib/wiki/Kernel-Interface)
 * [Kernel Linkage Modifiers](https://github.com/RaftLib/RaftLib/wiki/Kernel-Linkage-Modifiers)