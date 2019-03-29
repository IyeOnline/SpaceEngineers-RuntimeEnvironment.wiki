The environment allows for features to be accessed directly rather than by command.

Usually you would never want to use any of the functions not marked `const`. While they should be safe (they are what the environment uses internally as well), 
there shouldnt be any reason to use them.

### Setting activity
```c#
RuntimeEnvironment.SetActive(string name = "", int state = -1)
````
This allows you to set whether a job or the entire network is active.

If `name` is empty, it will set the activity of the entire network.

`state` is the target state. `0` means off, `1` means on `-1` toggles the state

### Setting frequency
```c#
RuntimeEnvironment.SetInterval(int newinterval, string name = "")
```
Allows you to set the interval of a job via its `name` or of all jobs, if its empty.


### Getting an activity marker
```c#
RuntimeEnvironment.TickSymbol() const
```
This returns a string that will be different every program execution. Exceptions are single ticks faster than the lowest job interval.

### Getting the enviroments stats
```c#
RuntimeEnvironment.StatsString(int which = -1) const
```
This returns a string containing details about the environment. Here is an example.
```
____ System ____
UpdateFrequency:  10
fast tick: 0 (0)
a job every 20 serverticks
last call   : .16s
last runtime: .0001s
max  runtime: .0113s
____ Jobs ____
name     int Act ?
target     1 Off -
network  100 Off -
name      60 Off -
env       20  On +

```
It is made out of (currently two) sections that you can access seperately by using the `which` argument. 
`-1` indicates all sections. They are 0 indexed

You see the `UpdateFrequency` the PB currently runs at.
If this has a `+ 1` after it the block also has `UpdateFrequency.Once` to do the fast ticks.
Fast tick is the number of ticks the Environment ran at Frequency 1 to finish the states of a job. The number in brackets after is the the maximum number of fast ticks the environment did.

The jobs table goes as follows:

|On screen|Meaning|
|-|-|
|`name`|the name of the job|
|`int`|the interval the job runs at|
|`Act`|state of the job|
|`?`|**+** means it still has states left in its statemachine <br>**-** means it has none