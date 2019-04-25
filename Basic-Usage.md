This is an more in depth explanation of the [Example](https://github.com/IyeOnline/SpaceEngineers-RuntimeEnvironment/blob/master/Example/Program.cs)
I will omit the first part related to MDK-SE.

Note that apart from obvious scoping there is no real need to have these things in a certain order.



# Setup

### Declare your Environment
First your need to declare your runtime environment, just like every other object. This obviously has to be **outside** of any function, aka in the body of your ```Program```.
Check the [Example](https://github.com/IyeOnline/SpaceEngineers-RuntimeEnvironment/blob/master/Example/Program.cs) for that.
```c#
RuntimeEnvironment Env;
```

### Define a job function
```c#
public IEnumerator<bool> MyJobFunction()
{
	Echo("-+-+-");
	yield return true;
	Echo("+-+-+");
}
```
Your job has to be a `Func<IEnumerator<bool>>`, so a function taking no arguments and returning an `Enumerator` of `bool`. This is an implementaion of a state machine.

What this actually does is allow you to space the execution of your script over multiple ticks.

A `yield return true;` is encounterd in your job it will be "paused" until the next tick. 

A `yield break;` will quit your job. Its not neccessary to end your function with this.

The end of the function body will also finish your job.

See [a word on job's](https://github.com/IyeOnline/SpaceEngineers-RuntimeEnvironment/wiki/A-word-on-jobs) for some tips/considerations on jobs.

See [Malware's Guide](https://github.com/malware-dev/MDK-SE/wiki/Coroutines---Run-operations-over-multiple-ticks) for more details on state machines. Note that the actual execution is done by the Environment.

### Define a command function
```c#
public bool MyCommandFunction(MyCommandLine commandline)
{
	Env.Echo("there were", commandline.ArgumentCount, "arguments");
	foreach (var x in commandline.Items)
	{ Env.Echo(x); }
	return true;
}
```
Your command has to be a `Func<MyCommandLine,bool>` so a function taking a `MyCommandLine` object and returning a truth value.

The Environment will hand your command function an object that contains the already parsed arguments and switches. 
See the the [member list of MyCommandLine](https://github.com/malware-dev/MDK-SE/wiki/VRage.Game.ModAPI.Ingame.Utilities.MyCommandLine). The parsing will already have happened in the environment.
Note that the first entry will be the command you registered yourself. See below for how to do that.

The return value of your command determines if any further active jobs should be processed after your command is executed. ```true``` means that further jobs will be processed.
Usually executing further jobs is fine, unless your command has a huge load itself and you want to avoid causing a server warning.

### Initialize your Environment
This has to happen inside the `Program()` constructor. I will split it up for readability. Check the [Example](https://github.com/IyeOnline/SpaceEngineers-RuntimeEnvironment/blob/master/Example/Program.cs) for details


#### create  dictionary of your jobs
```c#
var jobDict = new Dictionary<string, RuntimeEnvironment.Job>()
{ 
    { "jobname1", new RuntimeEnvironment.Job(jobfunction1,10) },
    { "jobname2", new RuntimeEnvironment.Job(jobfunction2,150) },
};
```
This dictionary maps form your jobs name to a `Job` object.
Its name can be any string, as long as it does not contain spaces and is not "*all*". Jobs are referenced by their name

The arguments of the `Job.ctor` are as follows:

| Argument        | Default           | Meaning  |
| ------------- |:-------------:| -----|
| `_Action`                  |  **none** | the function to be called when your job is active. Needs to be "state machine compatible". See above for details. |
| `_RequeueInterval`        | **none**     | after how many ticks function will get executed again. This gets rounded to multiples of 1,10 or 100. <br>Note this only gets checked after your job has finished all its states. Its impossible to have multiple instances of a job running |
| `_active` | `true`  | is your job active from the start? |
| `_lazy` | `true` | if this is true, your job will not switch the environment into a "fast tick" mode. This means the next state of your state machine will only be executed after The PB has reached its regular update frequency.
| `_AllowToggle` | `true`      |is the user allowed to toggle your job off, using the "toggle" command?|
| `_AllowFrequencyChange` | `true`    | is the user allowed to change the frequency of your job using the "frequency" command? <br> Note that if you set this and `_active` to false, your job can only be run manually via command|

###### A few examples of rounding for intervals:

| Given | rounded to |
|:-:|:-:|
|4|4|
|9|10|
|12|10|
|19|20|
|110|100|
|1234|1200|

###### What `lazy` does

This is best explained by examples:

| Job Details | - | - | # Server ticks | - | Comment |
|:-:|:-:|:-:|:-:|:-:|-|
| `RequeueInterval` | `lazy`| #States | between states| from start to next start |  |
| 20 | ture/false | 1 | - | 20 | A very simple job, nothing special here. Since there is only one state, `lazy` has no effect
| 20 | true | 5 | 1 | 20 (+5) | Use this type of configuration for a job that has states depending on being close in time
| 20 | false | 5 | *Interval*| 120 | Lazily executing a job spaces it out over *Interval* ticks. Assuming only one job exists this is equal to your `RequeueInterval`
| 1 | true/false | *N* | 1 | 1+*N* | Since this job runs at the fastest tickrate, there is no effect of lazy. Note that it will still only get "restarted" after it is done.


The numbers in brackets denote the fact that if there is no other job running at a higher frequency, the environment will reset its internal counter once finishing your state machine.
As a result the effective requeue time will be higher by the number of states. Note this throws off other jobs with higher frequencies. There are no guarantees given for timings > 9 in general.

*Interval* is the environments current update interval. This is the fastest requeue time among all active jobs.

#### create a dictionary of your commands
```c#
var commandDict = new Dictionary<string, RuntimeEnvironment.Command>()
{ {
	"command",
	new RuntimeEnvironment.Command(
		_Action : MyCommandFunction,
		_MinumumArguments : 0,
		_UpdateType : UpdateType.Terminal
		)
} };
```
This dictionary maps from a string, that represents the initial part of the command to an function. 
Your command may not contain spaces for obvious reasons. 
It also may not be any of the default commands: *toggle*, *frequency* and *run*

| Argument        | Default           | Meaning  |
| ------------- |:-------------:| -----|
| `_Action`                  |  **none** | the function to be called when your command is encountered. See above for details. |
| `_MinumumArguments`        |   `0`  | the minimum number of arguments (apart from itself) your command expectes. Having a reasonable assumption here saves the call|
| `_UpdateType` | `UpdateType.Terminal`  | the update type your command will be run on. defaults to a user pressing the run button |


#### initialize your Environment
```c#
Env = new RuntimeEnvironment(
				_ThisProgram: this,
				_Jobs: jobDict,
				_Commands: commandDict,
				_EchoState : true,
				_DisplayState: true
			);
```
Finally all your information is handed to the Constructor of your Environment and the object is initialized.

| Argument        | Default           | Meaning  |
| ------------- |:-------------:| -----|
|`_ThisProgram`| **none**| Has to always be `this`. Gives the environemnt a reference to the running Program|
|`_Jobs`| **none**| The dictionary of jobs you declared above.|
|`_Commands`|`null`| OPTIONAL: The dictionary of commands you declared above. You dont need to decelare any commands|
|`_EchoState` | `false` | determines whether the programmable block display its stats in the terminal every execution|
|`_DisplayState` |`false` |determines whether the programmable block display its stats on its screen every execution|
### How to call the environment in the main function
```c#
void Main(string args, UpdateType updateType)
{
	Env.Tick(args, updateType);
}
```
The last thing left to do is to make the Environment actually do anything when the programmable block is run. 
To allow it to parse commands you need to forward the arguments `Main()` got. If you want to interact with the Environment, please do not define or pass it commands. 
There are public member functions to do all of this. See the [Advanced Usage](https://github.com/IyeOnline/SpaceEngineers-RuntimeEnvironment/wiki/Advanced-Usage) wiki page for that


# Remarks

### Default commands
There are some commands from the start, which hence you may not declare yourself:
Insofar they expect text input, it has to be lowercase.

|Command|Arguments|Effect|
|-|-|-|
|toggle||Allows you to toggle the state of a job or the entire environment
||[on\|off]|This will set the entire enviroments state. Emtpy optional argument means switching the state|
||all [on\|off]|This will toggle the activity of all jobs, as far as allowed.Emtpy optional argument means switching the state|
||*jobname* [on\|off]|This will toggle the activity of a given job, as far as allowed. Emtpy optional argument means switching the state|
|frequency||Allow you to change the frequency of a job|
||[all] *Integer*|Sets the frequency of all jobs, as far as allowed. The "*all*" is optional|
||*jobname* *Integer*|Sets the frequency of a given job, as far as allowed|
|run|*jobname*|Runs the given job. If it has multiple states, they will still be spaced over multiple ticks. Works even if the environment is offline|
