
# Default commands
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
|evaluate| *jobname* \| all | Evaluates the runtime of the given job. It will be availible for output via `StatsString(+-3)`.