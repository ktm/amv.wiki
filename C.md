The github repo has been updated. Java gone. We have now a rudimentary engine which can execute a model having a start event, an end event, and a single connector between the two. Here are the design challenges directly ahead:

**State management**

The plan is to have a single collection of name/value pairs, shared among all of the executing processes. We need a container for this and we need the ability to post updates from processes. Need application-wide read access to same. Also need to catch events from within a process.

**Scriptable APIs**

We need the ability to call a C++ method from within a process.

**Scheduling**

We have process behaviors which do things like 'read location and heading every X seconds'.

**DevOps challenges**

**Testing**

Currently using an app with hard-wired test invocations; we're not doing anything xUnit. Working so far; hopefully it will scale up.

**Documentation**

Currently using doxygen. Seems to work but I am a complete noob.

**Build**

I confess. I am using CLion. It generates CMake bits which are currently in working order. I'm in over my head, though.