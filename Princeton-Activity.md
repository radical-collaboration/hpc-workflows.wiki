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

* Requirement elicitation
    * [Notes](https://docs.google.com/document/d/1EjUKJxsNNISBwZ9IXERyiCAISKb25mEwjhyi1gePCDk/edit#heading=h.k670rad7dcz1) from requirements capturing meeting.
* Preparing synthetic and real data to be shared with the group
* Currently simpy functions exists as command line statements. Would be useful to have callable function (API) to the simpy modules. It can then be used in the EnTK script: [Example](https://github.com/radical-cybertools/radical.ensemblemd/blob/usecase/seisflow/examples/usecase_seisflow/regional_Greece_small/runme.py#L40-L59)

## Issues
* Implementation of forward simulations on Titan pending issue [1235](https://github.com/radical-cybertools/radical.pilot/issues/1235) (installation of the specfem binaries is done).
* Data management for consumed, intermediate and produced data within an ETK run.

## Resources
Script: [Link](https://github.com/radical-cybertools/radical.ensemblemd/blob/usecase/seisflow/examples/usecase_seisflow/regional_Greece_small/runme.py)

