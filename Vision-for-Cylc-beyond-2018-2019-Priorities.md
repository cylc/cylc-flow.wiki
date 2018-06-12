# Vision for Cylc beyond 2018-2019 Priorities

The top priorities in 2018 to 2019 are to:
* Migrate GUIs away from PyGTK to a suitable framework. E.g. one based on web technology.
* Migrate from Python 2 to Python 3.
* Migrate `rose suite-run` and `rose bush` functionalities to Cylc.

This page raises some issues we should attempt to solve beyond the current top priorities.
Where do we want to take Cylc beyond 2020? Amongst a sea of other work flow tools?

## Key Issues

### Dynamic work flow

There is a requirement to write complex dynamic work flow that may require changes during its life time.

It is currently very hard to do this, as the configuration file is really a static data structure.
Users rely on wrappers or Jinja2 templates to generate the suite configuration.
The resulting logic can be very difficult to read or maintain.

Programmatic changes during run time is also quite awkward to control,
as it is currently done by editing the static configuration file and then running a reload/restart.

### Modular work flow

There is a requirement to improve modularity of the work flow, as for any application beyond a certain size.
For example, we need the ability to:
* Separate a large work flow in smaller logical modules, with a clear interface to connect them.
* Cycle/iterate modules in dimensions beyond a single global date-time/integer.
* Cycle/iterate tasks in a scope local to a module.
* Import different modules based on upstream or external events.

### Small tasks in parallel

In the current system, an ideal task is normally defined as units that require a substantial amount of computing resource on a cluster. Each task is implemented as a job submitted to a batch scheduler (or workload manager).

It is natural for users to define their tasks as logical units,
even though each unit may require little computing resources.
Therefore, it should be possible to set up the run time of a logical group of small tasks (a sub-graph or a family of tasks) to submit as a single unit in the batch environment, but still regard them as individual tasks in the work flow.

In addition, users are increasingly comfortable with writing their task logic in Python.
The current system only support configuring task logic as Bash script.
It should be more efficient if it is able to configure and launch task logic written in Python, without having to go through a Bash wrapper.

Other issues:
* How do we avoid flooding the file system with lots of files in a work flow with many small tasks?
* How do we handle communication from lots of small tasks?

### Flow of data

Tasks should be regarded as consumers of inputs and emitters of outputs.
Ideally, the system should calculate dependency by data flow.

If a downstream task is dependent on the outputs of a branched work flow,
the system should allow the task to locate its inputs in a straightforward way.

Is it desirable to support message passing between tasks? (Beyond fixed path I/O to disks.)

### Maintenance of code base - need better architecture.

Separate code base into logical units:
* A kernel to run a work flow.
  The configuration of the work flow in a data structure.
  The state of the work flow is a data structure that can be dumped/loaded.
* A shell for user to configure or define the work flow.
* Client-server logic.
* Job management logic.

## Misc

### Opportunities and challenges

* Cloud platforms.
* Containers.
* Dask and similar environments.
* Other work flow tools.
* Object file system.

### Other improvements

Database support improvement:
* Support other RDBMS?
* No SQL?

Logging improvement.