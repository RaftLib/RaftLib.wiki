# Welcome to the RaftLib wiki!
There's a nice intro into the history, and goals of RaftLib here: [raftlib page](http://www.raftlib.io).  That's not what this page is for.....what you can find here are the instructions and background you need to actually use RaftLib.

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
```.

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

