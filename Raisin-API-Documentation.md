## Base Functions

All of the following documentation refers to code strictly in the `raisin` table.
***

`thread`: Creates a new thread
- **Parameters**
  - _function_: Function to be executed as a coroutine
  - _[number]_: Priority of thread | Default: 0
  - _[group]_: Raisin group for this thread to be placed in | Default: Internal group
- **Returns**
  - _thread_: Raisin thread object with exposed functions, as documented [here](https://github.com/hugeblank/raisin/wiki/Shared-API-Documentation)

`group`: Creates a new group
- **Parameters**
  - _[number]_: Priority of group | Default: 0
- **Returns**
  - _group_: Raisin group object with exposed functions, as documented [here](https://github.com/hugeblank/raisin/wiki/Shared-API-Documentation)

## Manager Functions

All of the following documentation refers to code within the `raisin.manager` table. Currently there are only three (technically 2) functions, however more will be added should there be a need for more.

In all manager functions there is a parameter that returns when a certain amount of threads are dead. This parameter only counts threads that were added before the manager began execution. These threads are classified as 'static threads', meaning that ones that are created during execution are classified as 'dynamic threads'. 

Additionally, before the 'dead' parameter, there is a listener parameter. This parameter is a function that listens for or creates events to be given to the threads. An example of an optimal event listener would be ComputerCraft's [os.pullEvent](http://www.computercraft.info/wiki/Os.pullEvent) function. 
***

`run`: Invokes execution of all threads and groups
- **Parameters**
  - _function_: event listener function
  - _[number]_: amount of static threads to die before execution is halted | default: 0 (ignore dead)
- **Returns**
  - _none_

`runGroup`: Invokes execution of all threads within a single group
- **Parameters**
  - _function_: event listener function
  - _group_: group object
  - _[number]_: amount of static threads to die before execution is halted | default: 0 (ignore dead)
- **Returns**
  - _none_

`halt`: Breaks out of manager
- **Parameters**
  - _none_ 
- **Returns**
  - _none_
***
