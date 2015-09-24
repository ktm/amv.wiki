**State management**

_The plan is to have a single collection of name/value pairs, shared among all of the executing processes._


This is a simple idea and the execution was simple, too.  The name/value pairs are stored in an unsorted vector.  The vector is wrapped by a class and provided as a singleton.  Access to the data is protected by a single mutex.

[The choice of an unsorted vector is supported by the Scott Meyers' blog post.]( * http://scottmeyers.blogspot.com/2015/09/should-you-be-using-something-instead.html)
