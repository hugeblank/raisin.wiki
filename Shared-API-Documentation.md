All of the following documentation refers to code found within both groups and threads alike. Instead of saying "thread and/or group", the items that use these functions will be called instances.

***

`state`: Gets the current state of the instance
- **Parameters**
  - _none_
- **Returns**
  - _boolean_: execution state (false if the instance is disabled)

***

`toggle`: Toggle the state of an instance
- **Parameters**
  - _[boolean]_: state to toggle the instance to. If left blank, state will invert.
- **Returns**
  - _none_

***

`setPriority`: Sets the current priority of the instance (order of execution)
- **Parameters**
  - _number_: execution priority
- **Returns**
  - _none_

***

`getPriority`: Gets the current priority of the instance 
- **Parameters**
  - _none_
- **Returns**
  - _number_: execution priority

***

`remove`: Wipes instance from memory preventing it from being executed again 
- **Parameters**
  - _none_
- **Returns**
  - _boolean_: whether the operation succeeded or not (should always be true)

***