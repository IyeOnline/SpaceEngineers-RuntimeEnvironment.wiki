There are some things to consider about jobs:

# Load distribution

Currently the environment doesnt do any load distribution. If 10 jobs happen to start/be active at a time, they all will be executed.
There currently is no way to "offset" jobs to only run after another. I plan to add such a feature in the future though.

This is important to note, because it potentially means that you can hit ticks where all your jobs are in their heaviest tick.

# Allocation & local variables

Keep in mind that the job state machine will be `Dispose()`d once its done. As a result of this you should keep the local variables to a minimum. The [Do's and Dont's](https://github.com/malware-dev/MDK-SE/wiki/Do's-and-Don'ts) apply.

# Execution order

Jobs will be executed in the order they were added.
Should you have a job that depends on the completion of another job, there is (currently) no way to ensure it runs after the first one has **completed**, 
unless the first job has only one state, in which case execution order does the job for you.

# Multistate jobs

Since each job is a statemachine it may be spread out over multiple PB calls. This means that it might still be running when the environment tries to requeue it.
This isnt a problem in that it just wont do anything then.

Should the environment leave its "fast tick" mode, i.e. finish your statemachine it will reset its internal tick counter to 0. Your job will be queued again once that reaches its requeu interval.
That may be fine for this job, but it will possibly throw off the frequency of other jobs. Nothing dangerous, just keep this in mind.

# Frequency "guarantee"

Generally the Environment doesnt guarantee anything. First off it cant, because Keen does not gurantee the PB update frequencies, for good reason one would think.