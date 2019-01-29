All of the following documentation refers to code within the `raisin.thread` table. 

***

`add`: Creates a new thread using the master group
- **Parameters**
  - _function_: subject to multithread
  - _number_: execution priority
  - _[number]_: group ID | default: 0 (master)
- **Returns**
  - _number_: thread ID

***

`state`: Gets the current state of a thread
- **Parameters**
  - _number_: thread ID
  - _[number]_: group ID | default: 0 (master)
- **Returns**
  - _boolean_: execution state (false if the thread is disabled)

***

`toggle`: Toggle the state of a thread
- **Parameters**
  - _number_: thread ID
  - _[number]_: group ID | default: 0 (master)
- **Returns**
  - _boolean_: execution state

***

`setPriority`: Sets the current priority of the thread (order of execution)
- **Parameters**
  - _number_: thread ID
  - _number_: execution priority
  - _[number]_: group ID | default: 0 (master)
- **Returns**
  - _none_

***

`getPriority`: Gets the current priority of the thread 
- **Parameters**
  - _number_: thread ID
  - _[number]_: group ID | default: 0 (master)
- **Returns**
  - _number_: execution priority

***

`wrap`: Wraps an entire thread so that thread based functions can easily be performed without any arguments (minus setPriority)
- **Parameters**
  - _number_: thread ID
- **Returns**
  - _table_: functions to perform thread actions

***
