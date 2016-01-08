###How to use ports
So you've built a compute kernel, how do you access information from the external environment? The answer lies in ports. Ports are implemented many different ways, the run-time handles that. If you want more info, go to (TODO, write advanced port info). The thing to remember is that you access data in a first in, first out manner. This means that all you, as a programmer, have to worry about is pulling data in from "input" ports and writing data to "output" ports. Once you write data it is gone to your kernel, and released to the downstream compute kernel. 

//TODO, make this more readable....I just cut & paste from the header file
In lieu, or addition to (perhaps), the Doxygen documentation. Lets go through the different ways that we can use to access data:

```cpp
   /**
    * allocate - returns a reference to a writeable 
    * member at the tail of the FIFO.  You must have 
    * a subsequent call to send in order to release
    * this object to the FIFO once it is written.
    * If the user needs to de-allocate the memory without
    * using it, they can call the deallocate function.
    * @return  T&
    */
   template < class T > T& allocate();
   template < class T > T& allocate( Args&&... params );
```

```cpp
   /**
    * allocate_s - "auto-release" version of allocate,
    * where the action of pushing the memory allocated
    * to the consumer is handled by the returned object
    * exiting the calling stack frame. There are two functions
    * here, one that uses the objec constructor type. This
    * one is for object types.
    * @return autorelease< T, allocatetype >
    */
   template < class T > autorelease_obj allocate_s();
   template < class T > autorelease_obj allocate_s( Args&&... params );
```

```cpp
   /**
    * allocate_range - returns a std::vector of references to 
    * n items on the queue.  If for some reason the capacity
    * of the queue is less than n or some other unspecified
    * error occurs then the number allocated is returned in 
    * n_ret. To release items to the queue, use push_range
    * as opposed to the standard push.
    * @param   n - const std::size_t, # items to allocate
    * @return  std::vector< std::reference_wrapper< T > >
    */
   template < class T > 
      autorelease_obj allocate_range( const std::size_t n )
```
```cpp
void deallocate()
```


```cpp
   /**
    * push - function which takes an object of type T and a 
    * signal, makes a copy of the object using the copy 
    * constructor and passes it to the FIFO along with the
    * signal which is guaranteed to be delivered at the 
    * same time as the object (if of course the receiving 
    * object is responding to signals).
    * @param   item -  T&
    * @param   signal -  raft::signal, default raft::none
    */
   template < class T,
              typename std::enable_if< 
                  std::is_pod< T >::value >::type* = nullptr > 
   void push( const T &item, const raft::signal signal = raft::none )

   /**
    * push - function which takes an object of type T and a 
    * signal, makes a copy of the object using the copy 
    * constructor and passes it to the FIFO along with the
    * signal which is guaranteed to be delivered at the 
    * same time as the object (if of course the receiving 
    * object is responding to signals).
    * @param   item -  T&&
    * @param   signal -  raft::signal, default raft::none
    */
   template < class T,
              class ... Args,
              typename std::enable_if< 
               std::is_object< T >::value && !
               std::is_fundamental< T >::value >::type* = nullptr > 
   void push( const T &item, const raft::signal signal = raft::none )

   /**
    * push - function which takes an object of type T and a 
    * signal, makes a copy of the object using the copy 
    * constructor and passes it to the FIFO along with the
    * signal which is guaranteed to be delivered at the 
    * same time as the object (if of course the receiving 
    * object is responding to signals).
    * @param   item -  T&&
    * @param   signal -  raft::signal, default raft::none
    */
   template < class T,
              typename std::enable_if< 
                  std::is_pod< T >::value >::type* = nullptr > 
   void push( const T &&item, const raft::signal signal = raft::none )
```


```cpp
   /**
    * insert - inserts the range from begin to end in the FIFO,
    * blocks until space is available.  If the range is greater
    * than the space available it'll simply block and add items
    * as space becomes available.  There is the implicit assumption
    * that another thread is consuming the data, so eventually there 
    * will be room.
    * @param   begin - iterator_type, iterator to begin of range
    * @param   end   - iterator_type, iterator to end of range
    * @param   signal - raft::signal, default raft::none
    */
   template< class iterator_type >
   void insert(   iterator_type begin,
                  iterator_type end,
                  const raft::signal signal = raft::none )
```


```cpp
   /**
    * pop - pops the head of the queue.  If the receiving
    * object wants to watch use the signal, then the signal
    * parameter should not be null.
    * @param   item - T&
    * @param   signal - raft::signal
    */
   template< class T >
   void pop( T &item, raft::signal *signal = nullptr )
```


```cpp
   /**
    * pop_range - pops n_items from the buffer into the 
    * std::vector pointed to by pop_range.  There are 
    * two different ways this function could operate,
    * either with a push_back type symantic which would 
    * mean three copies or dealing with a pre-allocated
    * vector.  This function assumes that the user has
    * allocated a vector withthe correct size (= n_items).
    * @param   items    - std::vector< std::pair< T, raft::signal > >& 
    * @param   n_items  - std::size_t
    */
   template< class T >
   void pop_range( pop_range_t< T >  &items,
                   const std::size_t n_items )
```

```cpp
   /**
    * peek - returns a reference to the head of the
    * queue.  unpeek() must be called after this to 
    * tell the runtime that the reference is no longer
    * being used.  
    * @param   signal - raft::signal, default: nullptr
    * @return T&
    */
   template< class T >
   T& peek( raft::signal *signal = nullptr )
```


```cpp
   /**
    * peek_range - analogous to peek, only the user gets
    * a list of items.  unpeek() must be called after
    * using this function to let the runtime know that
    * the user is done with the references.
    * @ n - const std::size_t, number of items to peek
    * @return - std::vector< std::reference_wrapper< T > >
    */
   template< class T >
   auto  peek_range( const std::size_t n ) -> 
      autorelease< T, peekrange >
```


```cpp
   /**
    * unpeek - call after peek to let the runtime know that 
    * all references to the returned value are no longer in
    * use. Keeps the memory location in a valid state for that
    * input port, i.e., it doesn't release the memory location
    * so that the next call to peek will return the same 
    * exact location. A call to recycle will release the memory,
    * or invalidate it.
    */
   virtual void unpeek() = 0;
```

```cpp
   /** 
    * recycle - so you want to ignore some items from the
    * input stream without ever even looking at them, then
    * this is the function for you. It is also used with the
    * peek call in order to invalidate or free memory to the
    * queue so that the next peek or pop operation will see a
    * a different location. 
    * @param   t - refernce to object or type of object to be 
    * recycled, can be null or invalid since this function will
    * never access it.
    * @param   range - const std::size_t
    */
   template < class T,
              typename std::enable_if< 
                  std::is_pod< T >::value >::type* = nullptr >
   void recycle( const T &t, const std::size_t range = 1 )

   template < class T,
              typename std::enable_if< 
               std::is_object< T >::value && ! 
               std::is_fundamental< T >::value >::type* = nullptr >
   void recycle( const T &t, const std::size_t range = 1 )
```