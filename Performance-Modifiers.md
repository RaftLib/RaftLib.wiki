# Modifying behavior 

## Kernel bind
Defined in header file ```raftmanip```

### Function signature
```
template < class... MODS > class manip
{
template < class... KERNELS > constexpr static auto bind( KERNELS&&... kernels );
}
```

### Description
This is a general purpose struct that takes in **modifiers** as template parameters
to ```manip```, and the **bind** function takes in ```raft::kernel``` objects, the
function applies each of the modifiers to the kernel objects in left to right order
first with respect to each kernel then applied to each modifier. The user can define
modifiers by following the example in the ```kernelmanip.tcc``` header file. We'll 
expand these to stream modifiers in the future. 

### Usage Example

```
/**
 * define an affinity group, this enables the runtime to group kernels
 * that should be grouped together with respect to locality. 
 */
using group_one = raft::parallel::affinity_group<1>;

/**
 * define a particular resource to force affinity to, in this 
 * case we're defining a general purpose CPU, and core 1, future
 * versions of this will allow the programmer to specify other 
 * types of resources and even define custom resources. 
 */
using cpu_one   = raft::parallel::device< raft::parallel::cpu, 1 >;

/**
 * define some kernels. 
 */
start  s;
middle m;
end    e;

/** 
 * binds kernels 's' and 'm' to **group\_one** and **cpu\_one**, the function
 * returns a constant _std::array_ with length equal to the number of parameters
 * and filled with _std::reference\_wrapper< raft::kernel >_ objects. This will
 * enable easy access to the "group" once created. 
 */
auto group_one_container = raft::manip< group_one, cpu_one >::bind( s, m );
```

### Available modifiers

```
namespace raft::parallel
```

#### Affinity group
Sets an affinity group as an integer value _N_. This value should be unique 
across the application. Currently there is no check to ensure that this is 
the case, however, because it is baked into the type signature, you cannot 
create two of the same affinity group. 

```
template < _size_t N > struct affinity_group
```

#### Force PE affinity

This class defines a device type, e.g., ```raft::parallel::cpu```, which 
is the only defined type, and is used to force a group of kernels to this 
device. Usage of a "group" and "affinity" modifier together are not required,
however, it makes sense to label all the kernels on a single core into an 
affinity group so that they can be identified at a future point. 

```
template < device_t D, _size_t N > struct device
```