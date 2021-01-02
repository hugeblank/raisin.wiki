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

See the "Details on the Manager" section below for more information/explanation on the objects/functions at play.

`thread`: Creates a new thread
- **Parameters**
  - _function_: Function to be executed as a coroutine
  - _[number]_: Priority of thread | Default: 0
  - _[table]_: Event buffer whitelist | Default: empty table
- **Returns**
  - _thread_: Raisin thread object with exposed common functions

`group`: Creates a new group
- **Parameters**
  - _function_: onDeath function (See below)
  - _[number]_: Priority of group | Default: 0
  - _[table]_: Event buffer whitelist | Default: empty table
- **Returns**
  - _group_: Raisin group object with exposed common functions

`run`: Executes the manager
- **Parameters**
  - _function_: onDeath function (See below)
- **Returns**
  - _none_

***
## Details on the Manager

The thread object as provided in the `thread` function features the [common](https://github.com/hugeblank/raisin/wiki/Common-API-Documentation) state and priority functions.

The group object as provided in the `group` function is just a wrapped sub-manager within a thread, meaning that there is no difference in API function names between a group and the main manager, and feature the same [common](https://github.com/hugeblank/raisin/wiki/Common-API-Documentation) state and priority functions as thread objects (hence why they're common).

The event buffer whitelist is a list of events that the manager should exlusively pass onto the thread event buffer while it's disabled. This is especially useful when combined with ComputerCrafts event system. For example, a thread or group that is paused may have been both waiting on a websocket message, as well as updating the screen. The thread you want to pause does both, but you still want it to receive socket events.

Both the `run` and `group` calls request for a `onDeath` function. The `onDeath` function is a simple function that gets called whenever a thread dies during execution.

### The onDeath Function

`onDeath`: Determine whether to stop execution based on the incoming dead thread
- **Parameters**
  - _[thread]_: Raisin thread object that died
  - _[table]_: Table of all remaining living threads
  - _[table]_: Table of all remaining living threads that were defined before the `run` call
- **Returns**
  - _boolean_: Whether or not to stop execution

### onDeath Constructors

In the main manager there are several `onDeath` function constructors to fit several use cases, for ease of use. These functions _return_ the `onDeath` function and are not the function themselves. They can be found by accessing `manager.onDeath.<name>`

Note that the `waitForN` set of functions listed here if passed `1` will wait for any thread to die of the matching criteria (before/after run-time). Use this if you're looking for a `waitForAny` style of constructor.

`waitForAll`: Wait for all threads to die
- **Parameters**
  - _none_
- **Returns**
  - _function_: onDeath function

`waitForN`: Wait for N threads to die
- **Parameters**
  - _number_: Number of threads to wait for before dying
- **Returns**
  - _function_: onDeath function

`waitForAllInit`: Wait for all threads to die that were created before run-time
- **Parameters**
  - _none_
- **Returns**
  - _function_: onDeath function

`waitForNInit`: Wait for N threads to die that were created before run-time
- **Parameters**
  - _number_: Number of threads to wait for before dying
- **Returns**
  - _function_: onDeath function

`waitForAllRuntime`: Wait for all threads to die that were created after run-time
- **Parameters**
  - _none_
- **Returns**
  - _function_: onDeath function

`waitForNRuntime`: Wait for N threads to die that were created after run-time
- **Parameters**
  - _number_: Number of threads to wait for before dying
- **Returns**
  - _function_: onDeath function