This isn't hugely exciting, however it is quite critical if you want 
to modify the current syntax to figure out where the overloads are, 
how they're organized and what each does.

Within the <em>mapbase.hpp</em> there is a <tt>link</tt> function with multiple
linking options. Each of these takes a source and destination kernel
along with a src or destination port or both. If no ports are given,
then the source is assumed to have a single output and destination 

The overloads themselves rely on these <tt>link</tt> functions. The
overloads are located in the <em>kpair.hpp</em> and <em>kpair.cpp</em>
files. 

These definitions include the following:
```cpp
kpair& operator >> ( raft::kernel &a,  raft::kernel &b  );
kpair& operator >> ( raft::kernel &&a, raft::kernel &&b );
kpair& operator >> ( kpair &a, raft::kernel &b );
kpair& operator >> ( kpair &a, raft::kernel &&b );

LOoOkpair& operator >> ( raft::kernel &a, const raft::order::spec &&order );
kpair&     operator >> ( LOoOkpair &a, raft::kernel &b );
kpair&     operator >> ( LOoOkpair &a, raft::kernel &&b );

ROoOkpair& operator >> ( kpair &a, const raft::order::spec &&order );
kpair&     operator >> ( ROoOkpair &a, raft::kernel &b );
kpair&     operator >> ( ROoOkpair &a, raft::kernel &&b );

kpair& operator <= ( raft::kernel &a, raft::kernel  &b );
kpair& operator <= ( raft::kernel &&a, raft::kernel &&b );
kpair& operator <= ( raft::kernel &a,  kpair &b );
kpair& operator <= ( raft::kernel &&a, kpair &b );

kpair& operator >= ( kpair &a, raft::kernel &b );
kpair& operator >= ( kpair &a, raft::kernel &&b );
kpair& operator >= ( kpair &a, kpair &b );

kpair& operator >= ( raft::kernel &a, kpair &b );
kpair& operator >= ( raft::kernel &&a, kpair &b );
```

Two object types that might not be immediately familiar are
<em>LOoOkpair</em> and the <em>ROoOkpair</em> which are created
when instantiated when a raft::order::out is seen in the 
input stream on the left side of a kernel or on the
right hand side. The other operators are relative self
explanatory.

Each of these overloads builds a linked list of the stream
from left to right (essentially source to sink). This stream
is actually processed once the assignment equals operator
of the <em>raft::map</em> object is called.