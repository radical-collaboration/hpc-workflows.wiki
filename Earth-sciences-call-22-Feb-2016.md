# Notes

## New Actions

[TBD]

## Current Actions

* RU: Move the existing forward simulations setup to Titan
* RU: Add pre-processing section to the workflow
* RU: Add adjoint simulations to the workflow - setup is same as forward simulations (to be done after preprocessing)
* PSU: Populate the requirements document - [Link](https://docs.google.com/document/d/1kxX0sucCNJtbjAONr-yP4JtLz7KhOmj9wqATPM8kO3w/edit#)
* RU/Princeton: Create and share requirements document for Princeton as well - [Link](https://docs.google.com/document/d/1EjUKJxsNNISBwZ9IXERyiCAISKb25mEwjhyi1gePCDk/edit#)

## Activity: Seisflow track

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

Script: [Link](https://github.com/radical-cybertools/radical.ensemblemd/blob/usecase/seisflow/examples/usecase_seisflow/regional_Greece_small/runme.py)

* Implementation of forward simulations on Titan pending issue [1235](https://github.com/radical-cybertools/radical.pilot/issues/1235) (installation of the specfem binaries is done)
* Pre-processing stage: Can be broken down to 4-5 substages 

    * Currently exists as command line statements. Would be useful to have callable function (API) to the simpy modules. It can then be used in the EnTK script: [Example](https://github.com/radical-cybertools/radical.ensemblemd/blob/usecase/seisflow/examples/usecase_seisflow/regional_Greece_small/runme.py#L40-L59)

    * Other ideas/suggestions?

## Discussion

* Visits between RU/Princeton
* Visits between RU/PSU
* Other topics/issues?

## Previous work

* ~~VB: Send the RP example (Nt >> Nr)~~ [Done on 12/16/2016]
* ~~VB: Work on extending the current example with different parameters ( details in email thread with Matthieu)
From email (Matthieu):~~ [Done on 12/25/2016][Due on 1/1/2017]
* ~~VB: Create and share requirements document to PSU~~ [Done on 02/08/2017]