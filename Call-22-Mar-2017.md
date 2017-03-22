**Attendees**: 
Princeton, Rutgers, Yaakoub, PSU

**Actions**

* [Open](https://github.com/radical-collaboration/hpc-workflows/issues?q=is%3Aopen+is%3Aissue+label%3AAction) 
* [Princeton](https://github.com/radical-collaboration/hpc-workflows/issues?q=is%3Aopen+is%3Aissue+label%3AAction+label%3APrinceton)
* [Penn State](https://github.com/radical-collaboration/hpc-workflows/issues?q=is%3Aopen+is%3Aissue+label%3AAction+label%3A"Penn+State")
* [Rutgers](https://github.com/radical-collaboration/hpc-workflows/issues?q=is%3Aopen+is%3Aissue+label%3AAction+label%3ARutgers)

**Items**:

* Introducing the new wiki
* Paper submission to IEEE International Parallel & Distributed Processing Symposium (IPDPS) Conference in September 2017
* Use case descriptions 

**Activities**:

* [[Princeton|Princeton Activity]]
* [[Penn State|Penn State Activity]]
* [[Rutgers|Rutgers Activity]]

**Any Other Business**:
None

**Minutes**:

* IPDPS 2018 applications paper with 2 science drivers
    * PSU, PU: what science problems can we attempt to solve in this paper?

* Wenjie, Matthieu ok with the "sequence of substages" figure
    * Substages "select time window", "make measurements", "filter window", "calculate adjoint sources" are operations per pair of simulation events (1 observed, 1 synthetic)
    * Substage "calculate window weight" is a global operation and requires "filter window" of all pairs to finish
    * Command line for each substage looks like "pypaw-process_asdf -p param.yml -f path.json". 'path.json' is created from the simpy tool to create default paths from 'path.yml'

* Titan targets
    * solver (forward, adjoint sims) uses gpu each simulation takes 384
    * each simulation takes 384 gpus, 40 simulations at a time (40*384=15360 gpus about 80-90% of titan gpus)
    * gpu only is ok, preferable to even have gpus only 

* Internal action item for RU to test GPU capability for RP