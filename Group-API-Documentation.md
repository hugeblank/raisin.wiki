All of the following documentation refers to code within the `raisin.group` table.

***

`add`: Creates a new thread grouping container
- **Parameters**
  - _number_: execution priority
- **Returns**
  - _number_: group ID
  
***

`toggle`: Toggle the state of an entire group
- **Parameters**
  - _number_: group ID
- **Returns**
  - _boolean_: execution state

***

`state`: Gets the current state of a group
- **Parameters**
  - _number_: group ID
- **Returns**
  - _boolean_: execution state
  
`setPriority`: Sets the current priority of a group
- **Parameters**
  - _number_: execution priority
  - _number_: group ID
- **Returns**
  - _none_
  
***

`getPriority`: Gets the current priority of a group
- **Parameters**
  - _number_: group ID
- **Returns**
  - _number_: execution priority

***

`wrap`: Wraps an entire group so that thread based functions can easily be performed
- **Parameters**
  - _number_: group ID
- **Returns**
  - _table_: functions to perform per thread actions

***
