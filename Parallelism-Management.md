Parallel execution is a great thing. It enables the employ of multiple workers to get a job done faster. If all the workers perform exactly the same function, then the problem can be divided up evenly amongst the workers. This is the simplest form of parallelism. Picture a room full of typists. 

![](https://upload.wikimedia.org/wikipedia/commons/6/68/People_at_work_in_Wartime,_Britain,_1940_D1031.jpg)

Each one can type. It doesn't matter that each is typing something slightly different, they're all doing part of the larger job (typing all the letters that need typed). There are a few things to consider with this model (each will be considered in turn after we go over non-homogeneous workers):
1. Typing speed, sure they all do the same job..but maybe one typist had a lot of coffee or perhaps has a slightly more oiled machine. They'll go faster than the others.
2. What happens if one typist gets a letter with a single sentence, but others get long letters? If uniformly distributed this wouldn't do too much to our overall throughput, but what happens if we're unlucky and that one typist gets a batch of only short letters? The short letter typist would likely finish early and go home unless we can do a better job of load balancing. Non-homogeneous jobs are common, and must be dealt with.
3) The stacks of papers next to each typists machine take time to move, and coordination to allocate. Communication takes time and energy. 

The most optimal model is a combination of multiple similar workers (like the typists), but arranged with workers that perform other functions. Henry Ford demonstrated an assembly line approach that gave each worker basically one job. 

![](https://upload.wikimedia.org/wikipedia/commons/2/29/Ford_assembly_line_-_1913.jpg)

He put these workers in a line where the cars were passed from one worker to the next as they were built up. This assembly-line or job-shop model is what we want to achieve. It's relatively easy to visualize blocks of "typists" or the same type of worker existing within the job-shop model. This model is one of the best for getting things done quickly, however it has problems of its own. Picture a three worker system:

![](http://www.raftlib.io/images/simpleOrder.png)

Assume for the moment that each worker only has the option of passing jobs to the worker following their station. What would happen if worker **C** is the slowest? Workers **A** and **B** would have to go at the rate of **C**, which isn't good for overall productivity. How about if worker **B** is the fastest overall? Worker **B** couldn't go that fast because **B** can only operate at the rate that **A** can hand jobs to **B** and the rate at which **C** can accept them. This is a problem. Even if we measure each worker and align them to be perfect, it'll likely never actually occur again. Workers, as is the case with a thread/process/context running on a computer, are complex. What happens if **B** is really motivated after breakfast to go fast? They're still limited by **A** and **B**. How bout if **A** and **B** are really on the ball, but **C** just isn't motivated for the moment? **A** and **B** could do a lot of work, if only they could pile up items for **C** to work on. As a good manager, we'd likely want to get more of **C** or a new **C** if there are other **C** type workers out there that can go faster (more on both of these in a bit).


