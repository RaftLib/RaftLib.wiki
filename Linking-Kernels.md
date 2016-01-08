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

Now lets link them:
```cpp
m += source >> destination;
```