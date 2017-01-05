# Notes

## TODO

* Long term: Work towards an example that can use multiple HPCs [TBD] 
* Move current setup to Titan [Due 19 Jan 2017]
* Once setup in running on Titan, add adjoint simulation to the workflow before going towards post-processing. [Due after above step is done]
* Some guidelines for specfem group to make the executables more robust -- support argument based approaches for data locations/names (not sure how to move this forward - comments/suggestions ?)

## Previous work

* ~~VB: Send the RP example (Nt >> Nr)~~ [Done on 12/16/2016]
* ~~VB: Work on extending the current example with different parameters ( details in email thread with Matthieu)
From email (Matthieu):~~ [Done on 12/25/2016][Due on 1/1/2017]

```
For the next step, it would be nice to be able to:

· Launch “mesfem” only once. Its output is used by all instances of “specfem” and it needs to be run only once per iteration
· (Matthieu) Reproduce what you did with the mockup version, that is using the “simultaneous run” feature. That is setting:
  o NUMBER_OF_SIMULTANEOUS_RUNS = 2  (for instance)
  o BROADCAST_SAME_MESH_AND_MODEL = .true.

In https://github.com/radical-cybertools/radical.ensemblemd/blob/usecase/seisflow/examples/usecase_seisflow/regional_Greece_small/input_data/DATA/Par_file#L287
```