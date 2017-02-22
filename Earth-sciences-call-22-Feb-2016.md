# Notes

## Action items

* RU: Move the existing forward simulations setup to Titan
* RU: Add pre-processing section to the workflow
* RU: Add adjoint simulations to the workflow - setup is same as forward simulations
* PSU: Populate the requirements document - [Link](https://docs.google.com/document/d/1kxX0sucCNJtbjAONr-yP4JtLz7KhOmj9wqATPM8kO3w/edit#)
* RU/Princeton: Create and share requirements document for Princeton as well - [Link](https://docs.google.com/document/d/1EjUKJxsNNISBwZ9IXERyiCAISKb25mEwjhyi1gePCDk/edit#)

## Activity

* Implementation of forward simulations on Titan pending issue [1235](https://github.com/radical-cybertools/radical.pilot/issues/1235) (installation of the specfem binaries is done)
* Pre-processing section: Can possibly be broken down to 5 stages 

    1) Create sqlite db instance (with required table fields)

    2) Create json files for configuration of the various stages and paths (on remote) to synthetic and simulation data.

    3) Parse json file to populate the DB.

    4) Launch pre-processing tasks: (i) Determine work directory (ii) Fetch new events from DB (iii) Create required directory structure for the tasks (iv) Create and launch tasks ([8 tasks](https://bitbucket.org/mpbl/simpy/src/188c41219caa1a5566b3d81580bd2c5dbcafcfa6/examples/titan_global_inv/config.yml?at=master&fileviewer=file-view-default#config.yml-7:9) in sequence) (v) Update DB upon task completion

    5) Check results: (i) check return code of task (ii) correctness of result

* Need to make function calls to simpy modules. This can then be used in the EnTK script.

```
simpy.create_processing_tables(config)
simpy.generate_default_paths(config,paths)
```

## Discussion

## Previous work

* ~~VB: Send the RP example (Nt >> Nr)~~ [Done on 12/16/2016]
* ~~VB: Work on extending the current example with different parameters ( details in email thread with Matthieu)
From email (Matthieu):~~ [Done on 12/25/2016][Due on 1/1/2017]
* ~~VB: Create and share requirements document to PSU~~ [Done on 02/08/2017]