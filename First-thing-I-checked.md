Welcome to the PlayingwithChampSim wiki!
## This is what I did first:
Went into the documentation, created a new configuration file called sample.json, and wrote the following:
`"L1I": {
        "sets": 64,
        "ways": 4,
        "rq_size": 64,
        "wq_size": 64,
        "pq_size": 32,
        "mshr_size": 8,
        "latency": 4,
        "max_tag_check": 2,...`
1. Execute the configuration script:
    ```bash
    $ ./config.sh sample.json
    ```

2. Build the project:
    ```bash
    $ make
    ```
3. Run the following instruction:
   ```bash
   $ bin/champsim --warmup_instructions 2000000 --simulation_instructions 5000000 /Users/DHRUVA/Desktop/600.perlbench_s-210B.champsimtrace-1.xz
   ```
(Keeping everything else constant.
## Results Obtained:
For original config:
<img width="913" alt="Screenshot 2024-02-18 at 11 24 17 AM" src="https://github.com/FeynmanLogic/ChampSimExperiments/assets/112418441/89129035-7746-4da5-8557-2b8850236b9b">
6822-40e1-a762-b3cd723e41fd">

### versus
### The given scenario:
<img width="1139" alt="Screenshot 2024-02-18 at 11 39 37 AM" src="https://github.com/FeynmanLogic/ChampSimExperiments/assets/112418441/a515e9a6-115d-4096-95a6-355e9d88b7a5">


There is an additional increase of 5 seconds in simulation time! Probable reasons: This may be due to the additional time needed in translation and replacement.

<img width="1139" alt="Screenshot 2024-02-18 at 11 39 37 AM" src="https://github.com/FeynmanLogic/ChampSimExperiments/assets/112418441/c28c8b1a-e9a3-4ad5-a99c-ca9d90d63fef">
Changed the size of bimodal branch predictor to 4096. 


