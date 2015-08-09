# Welcome to the RaftLib wiki!
There's a nice intro into the history, and goals of RaftLib here: [raftlib page](http://www.raftlib.io).  That's not what this page is for.....what you can find here are the instructions and background you need to actually use RaftLib.  If after following this example you'd like more, there are more in /examples, /testsuite, /benchmarks.

Lets start with a simple example, not quite a hello world since well..that doesn't make too much sense in a multi-threaded streaming environment so we're going to look at a sum application which as the name suggests takes a potentially infinite stream of numbers, adds each pair and writes the output to an output stream.

```cpp
#include <cassert>
#include <iostream>
#include <cstdint>
#include <cstdlib>
#include <raft>
#include <raftio>
#include <raftrandom>
#include <raftmath>
#include <raftutility>

template< typename T  > class Sum : public raft::kernel
{
public:
   Sum() : raft::kernel()
   {
      input.template addPort< T >( "a" );
      input.template addPort< T >( "b" );
      output.template addPort< T  >( "sum" );
   }
   
   virtual raft::kstatus run()
   {
      auto &out( output[ "sum" ].template allocate< T >() );
      out = raft::sum< T >( input[ "a" ], input[ "b" ] );
      output[ "sum" ].send();
      return( raft::proceed );
   }

};


int
main( int argc, char **argv )
{
   const auto count( 1000 );
   /** define type for streams **/
   using type_t = std::int64_t;
   /** define random number generator types **/
   using gen    = raft::random_variate< type_t, raft::sequential >;
   /** this will be our worker 'sum' kernel **/
   using sum    = Sum< type_t >;
   /** make shorter name for print kernel **/
   using p_out  = raft::print< type_t, '\n' >;

   /** link the kernels, explained in detail within text **/
   auto linked_kernels( 
      raft::map.link( raft::kernel::make< gen >( 1    /* min range */,
                                                 100  /* max range */, 
                                                 1    /* delta */,
                                                 count ),
                      raft::kernel::make< sum >(), "a" ) );

   /** link other sum port to second random number generator **/
   raft::map.link( 
      raft::kernel::make< gen >( 1     /* min range */, 
                                 100   /* max range */,
                                 1     /* delta */, 
                                 count ),
      &linked_kernels.getDst(), "b"  );

   /** link sum to print to see output **/
   raft::map.link( 
      &linked_kernels.getDst(), 
      raft::kernel::make< p_out >() );
   
   /** execute map **/
   raft::map.exe();
   return( EXIT_SUCCESS );
}
```


Ok, lets take it line by line starting from main. Which is declared below
```cpp
int
main( int argc, char **argv )
{
```

Moving on we get to our declarations and instantiations, where first we'll define a variable which determines how many numbers to sum. 
```cpp
 const auto count( 1000 );
```

Next we'll define some types.
```cpp
   /** define type for streams **/
   using type_t = std::int64_t;
   /** define random number generator types **/
   using gen    = raft::random_variate< type_t, raft::sequential >;
   /** this will be our worker 'sum' kernel **/
   using sum    = Sum< type_t >;
   /** make shorter name for print kernel **/
   using p_out  = raft::print< type_t, '\n' >;
```
So the above code defines the types (c++11 style), which shorthand 
the namespaces and types for the code below.

RaftLib defines streams as links to a global map.  An advanced user can
define multiple maps (more on this later).  After the user defines the 
map, it must be executed (with the exe function, future versions might 
execute on scope exit..but the exe will always be usable for immediate
execution and blocking till completion).  

The code below shows a link statement to the global map.  There are 
several versions of the link function, but the basic syntax is this
map.link( [source kernel pointer], [source port name if more than one], 
[destination kernel pointer], [destination port name if more than one]).  
There are a few rules for connecting ports, the types must be convertible,
and the all ports must be connected (both are verified by the runtime
during the execution of the exe function).  The function below allocates
a random number generation kernel of type <i>gen</i> and connects it to
the "a" port of the sum kernel.  The map takes ownership of any pointers
passed to it, and should not be accessed by the user once given.  The 
return from the kernel is important when connecting strings of kernels.
which is covered next.
```cpp
   raft::map.link( raft::kernel::make< gen >( 1    /* min range */,
                                              100  /* max range */, 
                                              1    /* delta */,
                                              count ),
                   raft::kernel::make< sum >(), "a" );
```
So the full version of the above code looks like this (including the assignment
of the return value from the link function).
```cpp
   auto linked_kernels( 
      raft::map.link( raft::kernel::make< gen >( 1    /* min range */,
                                                 100  /* max range */, 
                                                 1    /* delta */,
                                                 count ),
                      raft::kernel::make< sum >(), "a" ) );
```

The return struct is defined as such:
```cpp
/**
 * kernel_pair_t - struct to be returned by mapbase link functions,
 * in order to allow inline "new" construction of kernels that
 * might be re-used in multiple instances.
 */
class kernel_pair_t
{
public:
   kernel_pair_t( raft::kernel *a, raft::kernel *b ) : 
                                           src( a ),
                                           dst( b )
   {
   }

   kernel_pair_t( const kernel_pair_t &other ) : src( other.src ),
                                                 dst( other.dst )
   {
   }
   
   kernel_pair_t& operator == ( kernel_pair_t &&other )
   {
      src = other.src;
      dst = other.dst;
      return( *this );
   }

   raft::kernel& getSrc()
   {
      return( *src );
   }

   raft::kernel& getDst()
   {
      return( *dst );
   }

private:
   raft::kernel *src = nullptr;
   raft::kernel *dst = nullptr;
};
```

So the above struct is returned, which restricts access a bit to the 
raw kernel pointers which the map now owns.  The references of the
pointers can be accessed by the <it>getSrc</it> and <it>getDst</it>
functions which can be used in subsequent calls to link commands (quite
useful you want to allocate the kernel within the link call and still
have access to the pointer.  Future versions might extend smart pointer
definitions to restrict access further, however this version will always
be supported.  

So once a map is fully linked (run-time exceptions will be thrown for 
unconnected edges and type-mismatches), the map is executed.  Currently
there are quite a few schedulers and thread handlers for research purposes,
however the default is to launch a thread per user-space kernel and 
execute.  The run-time will dynamically handle the rest, optimizing the 
performance of the application as it executes.  The next few sections
will cover the base libraries that are currently included in RaftLib,
many of which make assembling performant parallel applications quite simple. 
NOTE: although the current production version of RaftLib doesn't yet support
distributed execution, future versions will (distributed networking support 
is in the experimental private branch and will soon migrate to the development
one).  Support will also soon be available for <i>libcontainer</i> to provide a 
uniform file system view across heterogeneous resources for streaming applications
(i.e., a user can define an app that expects multiple resources at each node and 
those resources will be imported via container).  