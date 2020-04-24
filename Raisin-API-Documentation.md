## Create A Manager
To access what's fun about Raisin the manager function needs to be called:

`manager`: Creates a new manager
- **Parameters**
  - _function_: Listener function (ex: [os.pullEvent](http://www.computercraft.info/wiki/Os.pullEvent))
- **Returns**
  - _manager_: Manager object


***
## Manager Functions
All of the following documentation is for what is returned by the `manager` function.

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

`run`: Executes the manager
- **Parameters**
  - _[number]_: Amount of static threads to die before execution is halted | default: 0 (ignore dead)
- **Returns**
  - _none_

`halt`: Breaks out of execution, exposed when the manager is running
- **Parameters**
  - _none_ 
- **Returns**
  - _none_

## Notes on the Manager

In addition to the functions shared between groups and threads, groups have an additional `run` function that is identical to the managers `run` function. 

In all runner functions there is a parameter that returns when a certain amount of threads are dead. This parameter only counts threads that were added before the manager began execution. These threads are classified as 'static threads', meaning that ones that are created during execution are classified as 'dynamic threads'. 

***

`run`: Invokes execution of all threads and groups
- **Parameters**
  - _function_: event listener function
  - _[number]_: amount of static threads to die before execution is halted | default: 0 (ignore dead)
- **Returns**
  - _none_
