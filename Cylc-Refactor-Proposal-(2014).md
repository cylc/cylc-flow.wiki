Areas in Cylc that can do with a re-factoring.

Efficiency of the scheduler. CPU usage. Memory footprint. E.g.:
* Scheduler currently becomes inefficient when a suite has 1500+ tasks.
* Reload of a large suite can take a long time, and can use up a lot of memory.
  (Stop and restart is faster. How come?)
* Scheduler uses a significant amount of CPU, even when it should be idle.
  E.g. When a large suite is stopping, waiting for a single job to complete,
  scheduler appears to continue to consume CPU.
* See also #107, #108, #184, #788.

Data model and persistent layer. E.g.:
* Current persistent layer added as an after thought.
  Hence it does not document the suite throughout its lifetime.
  * Configuration and changes.
  * Runtime state and changes.
  * User interactions.
  * Everything required for restart.
* Current data model is difficult to serialise, because it mixes everything together:
  * Site/user configuration.
  * Runtime options.
  * Suite configuration.
  * Runtime states.
  * Functional logic.
* Task proxies are generated classes.
* Runtime files are not in one place.
  * It is not obvious to users what they can housekeep and/or archive.
* See also #372, #421, #423, #705. #846, #864, 

Communication layer. API for job message, user query and command. E.g.:
* Current use of Pyro limits what we can do:
  * Only single passphrase authentication.
  * Once you are in, you can do everything.
  * Unable to use mainstream web technology.
* See also #72, #124, #126, #537

Job submission. E.g.:
* Inefficiency host selection via `rose host-select`.
* Multiple SSH commands to submit jobs to queueing system.
* Submission output, currently goes to `log/suite/err`, can be lost in the noise.
* Job directives are not portable between sites.

Integration with Rose and other 3rd party tool-kits and frameworks. E.g.:
* Rose provides these functionalities, that should probably be part of Cylc?
  * Suite installation (`rose suite-run`).
  * Job log management and event handling (`rose suite-hook`).
  * Suite clean (`rose suite-clean`).
  * Locate suites on multiple hosts (`rose suite-scan`).
  * Browser of suite log via HTTP (Rose Bush).
* Users are unable to call Rose functionalities via `cylc gui`.
* Users have to hard wire Rose environment in job scripts. See also #511.