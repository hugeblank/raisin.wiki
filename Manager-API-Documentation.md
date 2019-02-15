All of the following documentation refers to code within the `raisin.manager` table. Currently there is only two functions, however more will be added should there be a need for more.

In all manager functions there is a parameter that returns when a certain amount of threads are dead. This parameter only counts threads that were added before the manager began execution. These threads are classified as 'static threads', meaning that ones that are created during execution are classified as 'dynamic threads'. 
***

`run`: Invokes execution of all threads and groups
- **Parameters**
  - _[number]_: amount of static threads to die before execution is halted | default: 0 (ignore dead)
- **Returns**
  - _none_

`runGroup`: Invokes execution of all threads within a single group
- **Parameters**
  - _[number]_: group ID
  - _[number]_: amount of static threads to die before execution is halted | default: 0 (ignore dead)
- **Returns**
  - _none_
***
