The environment allows for features to be accessed directly by the scripter rather than by command.

Usually you would never want to use any of the functions not marked `const`. While they should be safe (they are what the environment uses internally as well), 
there shouldnt be any reason to use them.

## Saving and Loading
The SE Programmable Block allows you to save the state of your program. For more details, see [here](https://github.com/malware-dev/MDK-SE/wiki/The-Storage-String). The Runtime Environment does allow you to save parts of its state as well using this method:
Saving is completely optional, its just a QoL feature for your script users.
If you dont use it, everytime the game is loaded, the state and frequencies of your jobs will be reset to the value you originally declared them with.

First, you need need to setup the saving. To do that , you need to define the `Save()` function.
```c#
void Save()
{
    Storage = Env.GetSaveString();
}
```
Of course you can also save your own additional info in the `Storage` string. Just add it however you like. The environment does guard its data.

To setup the loading, you need to add a single line to your `Program()` constructor:
```c#
Program()
{
    // Stuff
    // Initialize the environment, as in the guide/example
    Env.LoadFromString(Storage);
    // other Stuff
}
```
The environment does filter its information from the string. If you want to check if the load was successfull, check the return value of `bool LoadFromString(string)`.

## Setting activity
```c#
RuntimeEnvironment.TrySetActive(string name = "", int state = -1)
```
This allows you to set whether a job or the entire network is active.

If `name` is empty, it will set the activity of the entire network.

`state` is the target state. `0` means off, `1` means on `-1` toggles the state

## Setting frequency
```c#
RuntimeEnvironment.TrySetInterval(int newinterval, string name = "")
```
Allows you to set the interval of a job via its `name` or of all jobs, if its empty.


## System Informtion as a string

Most of the values displayed here are exposed, so if you want to use them, go that route. If you just want to display something however, there a couple of functions that give you information.
### Getting an activity marker
```c#
RuntimeEnvironment.TickSymbol() const
```
This returns a string that will be different every program execution. Exceptions are single ticks faster than the lowest job interval.

### Getting the enviroments stats
```c#
RuntimeEnvironment.StatsString(int which = -1) const
```
This returns a string containing details about the environment. The sections of this information are made out of multiple sections, accessible via the `which` parameter.
 These strings are cached per run, so getting them multiple times per PB execution does not create additional load. They are only consturcted once per tick and only if requested.

|`which`|return|
|-|-|
|0|The System information|
|1|The Jobs information|
|2|The Events information|
|3|The Runtime information|
|-1|All sections in order|
|-2|A compact view (System and jobs side by side) without runtime info|
|-3|A compact view also containing with runtime info|

An example output of `StatsString(-3)`:
```
Environment: -------|---
           Online
   System    |     Jobs
Freq      10 | name   freq act
Tick    2600 | ---------------
fast     0/5 | target    1   
Elapsed  166 | networ  600  -
 max RT 12.5 | name     60  -
 avg RT  0.4 | env      20  +
last RT  0.1 | cleanu  100  +
-------------------------------
Last Events:
Command:"evaluate network"
Command:"evaluate target"
Command:"toggle env"
-------------------------------
Runtimes [ms]:
job    | N | avg | tot | stages        
target | 2 | 5.3 | 5.3 | 5.3          
networ | 1 | 0.0 | 0.1 | 0.0 0.0 0.1  
name   | 0 |  ?  |  ?  |  ?           
env    | 0 |  ?  |  ?  |  ?           
cleanu | 0 |  ?  |  ?  |  ?           

```
The **System** (`StatsString(0)`) info:

||Meaning|
|-|-|
|`freq`|`UpdateFrequency` the PB currently runs at. If this has a `+ 1` after it the block also has `UpdateFrequency.Once` to do the fast ticks.|
|`Tick`|Tick is the number of server ticks the PB has done this game session. This is not stored between world loads/recompiles.|
|`fast`|number of ticks the Environment ran at Frequency 1 to finish the states of a job. The number in brackets after is the the maximum number of fast ticks the environment did.|
|`Elapsed`|Time in ms since the last BP call|
|`last RT`|last runtime|
|`max RT`|max runtime over the last 1000 ticks|

The **Job** (`StatsString(1)`) info:

||Meaning|
|-|-|
|`name`|The name of the job|
|`int`|The interval the job runs at|
|`Act`|*empty* means it is inactive <br> **+** means it still has states left in its statemachine <br>**-** means it has none|

The **Events** (`StatsString(2)`) info:

This lists up to 3 recent "events". An event currently is either a command that was encountered and actually parsed or jobs causing a runtime increase.

The **Runtime** (`StatsString(3)`) info:

This shows the results of all runtime evaluations.

||Meaning|
|-|-|
|`name`|The name of the job|
|`N`|The number of times the job was evaluated.|
|`avg`|The average, average runtime per state. I.e. averaged over each state and averaged over each evaluation. |
|`tot`|The average, total runtime of the job. I.e. summed over each state and averaged over each evaluation. |
|`states`|The average time a state took..|

Times are in ms, a `?` denotes that no evaluation was done yet.


## Other helpers provided:
The environment also provides other usefull functions:
### Writing to the terminal
```c#
RuntimeEnviroment.Echo( params object[] things) const
```
This function will write every argument you give it to the terminal info section of the running PB. It does also expand lists:
```c#
Env.Echo(1,"+",1.5,"=",new List<string>(){"1.5","+","1"});
```
prints
```bash
1 + 1.5 = 1.5 + 1
```

### Writing to a screen
```c#
RuntimeEnviroment.WriteOut(IMyTextSurface surf = null, List<IMyTextSurface> l_surf = null, bool append = false, bool EchoOnFail = false, bool EndLine = true, params object[] things ) const
```
This works similar to `Echo` it just writes to a text surface and/or a list of text surfaces. If those `EchoOnFail` is set, and no surfaces are provided it will `Echo()`


### Getting and transforming block lists
```c#
List<Treturn> RuntimeEnviroment.FetchAndConstruct<Tfind, Treturn>( Func<Tfind, Treturn> Constructor, Func<Tfind, bool> conditional = null) const
				where Tfind : class, IMyTerminalBlock
				where Treturn : class
```

This will find all blocks of type `Tfind` that match `conditional` and construct a list of `Treturn` using `Constructor` from those.

```c#
var aList = Env.FetchAndConstruct<IMyProgrammableBlock,IMyTextSurface>(
    x => x.GetSurface(0),
    x => x.CustomName == "Tom"
);
```

The above example would create a `List<IMyTextSurface>` containing the main screens of all PBs called `Tom`.