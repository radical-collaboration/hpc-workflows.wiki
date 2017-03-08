## Status
Support Seisflow workflow:

                   ---------------
                   | Forward     |      <--------- Done (Stages 1,2 in the script)
                   | Simulations |
                   ---------------
                          |
                   ---------------
                   | Pre-        |      <--------- Current 
                   | Processing  |
                   ---------------
                          |
                   ---------------
                   | Adjoint     |
                   | Simulations |
                   ---------------
                          |
                   ---------------
                   | Post-       |
                   | Processing  |
                   ---------------

## Working on
Seisflow workflow:
* Pre-processing stage: Can be broken down to 4-5 substages 
* Currently exists as command line statements. Would be useful to have callable function (API) to the simpy modules. It can then be used in the EnTK script: [Example](https://github.com/radical-cybertools/radical.ensemblemd/blob/usecase/seisflow/examples/usecase_seisflow/regional_Greece_small/runme.py#L40-L59)

## Issues
* Implementation of forward simulations on Titan pending issue [1235](https://github.com/radical-cybertools/radical.pilot/issues/1235) (installation of the specfem binaries is done)

## Resources
Script: [Link](https://github.com/radical-cybertools/radical.ensemblemd/blob/usecase/seisflow/examples/usecase_seisflow/regional_Greece_small/runme.py)

