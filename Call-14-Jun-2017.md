**Attendees**: 

**Actions Review**

* [Open](https://github.com/radical-collaboration/hpc-workflows/issues?q=is%3Aopen) 
* [PU](https://github.com/radical-collaboration/hpc-workflows/issues?q=is%3Aopen+label%3APrinceton)
* [PSU](https://github.com/radical-collaboration/hpc-workflows/issues?q=is%3Aopen+label%3A"Penn+State")
* [Rutgers](https://github.com/radical-collaboration/hpc-workflows/issues?q=is%3Aopen+label%3ARutgers)

**Discussion Items**:

* Report about supported stages of the Princeton workflow
* Report about ongoing effort to support Rhea
* Report about  ongoing effort to support GPU on Titan
* Princeton SRS sign-off
* Discuss PSU and Princeton science problems for the IPDPS paper
* Discuss whether GPU support is within the scope of the IPDPS paper for Princeton science problem

**Activity Reports**:

* [[Princeton|Princeton Activity]]
* [[Penn State|Penn State Activity]]
* [[Rutgers|Rutgers Activity]]

**AOB**: None

**Minutes**:

* PSU: discussing changes to their usecase, use case document is under edit mode. SRS is on hold.
* PU usecase:
    * Initially useful to start with four scripts/components - forward simulations, analysis, adjoint simulations, post-analysis. It will be helpful to look into individual results. Integrating all of that into one script for automation can be one of the end goals.
    * Using the CPU version instead of the GPU version for the simulations might be possible but the experiments need to be downscaled. PU to internally discuss.
* PU: to look at the SRS document to make sure everything is as expected so that we can sign-off
* RU: 
    * send initial EnTK script for forward simulations on Titan using CPU.
    * working towards Rhea support and GPU support
    * working on documentation
* Discussion of experiments for the paper pending. To be picked up in the next meeting with more participants.

Please note: Added 'paper-critical' label to relevant tickets
