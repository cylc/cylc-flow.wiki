# Cylc Re-factor Proposal (2014)

This document discusses the areas in Cylc that require re-factoring and what we want to achieve in 2014.

## Quick Bullet Points

Improve efficiency of the scheduler. Reduce CPU usage. Reduce memory footprint. E.g.:
* Scheduler currently becomes inefficient when a suite has 1500+ tasks.
* Reload of a large suite can take a long time, and can use up a lot of memory.
* Scheduler is still using up a significant amount of CPU on idle.
* See also #107, #108, #184, #788.

Improve data model and persistent layer. E.g.:
* Current persistent layer added as an after thought. Hence it does not store everything.
  * Configuration (history).
  * Runtime history.
  * User interactions.
  * Everything required for restart.
* Current data model is difficult to serialise, because it mixes everything together:
  * Site/user configuration.
  * Runtime options.
  * Suite configuration.
  * Runtime states.
  * Functional logic.
* Runtime files are not in one place.
  * It is not obvious to users what they can housekeep and archive.
* See also #372, #421, #423, #705. #846, #864, 

Improve communication layer. Improve API for job message, user query and command. E.g.:
* Current use of Pyro limits what we can do with authentication and authorisation.
* Moving to a RESTful API via HTTP will allow use of mainstream web technology.
* See also #72, #124, #126, #537

Improve integration with Rose and other 3rd party tool-kits and frameworks. E.g.:
* Absorb functionalities in `rose suite-run`, `rose suite-hook`, `rose suite-clean`, `rose suite-scan`, etc.
* Rose Bush in Cylc?
* Plugins for Rose functionalities in `cylc gui`.
* Pluggable automatic Rose environment in job scripts. See also #511.