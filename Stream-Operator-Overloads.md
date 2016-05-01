This isn't hugely exciting, however it is quite critical if you want 
to modify the current syntax to figure out where the overloads are, 
how they're organized and what each does.

Within the <em>mapbase.hpp</em> there is a link function with multiple
linking options. Each of these takes a source and destination kernel
along with a src or destination port or both. If no ports are given,
then the source is assumed to have a single output and destination 

FINISH ME