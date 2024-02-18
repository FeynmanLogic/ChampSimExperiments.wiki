Welcome to the ChampSimExperiments wiki!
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
   $ bin/champsim --warmup_instructions 2000000 --simulation_instructions 5000000 600.perlbench_s-210B.champsimtrace.x
   ```
(Keeping everything else constant.
## Results Obtained:
For original config:
<img width="1090" alt="Screenshot 2024-02-16 at 5 56 07 PM" src="https://github.com/FeynmanLogic/PlayingwithChampSim/assets/112418441/66b6d938-dcc6-4e77-ba7d-46030717d1be">
<img width="719" alt="Screenshot 2024-02-16 at 5 55 24 PM" src="https://github.com/FeynmanLogic/PlayingwithChampSim/assets/112418441/03d00e3c-857a-49bf-91f7-66cb657ffc91">
<br>
### versus
### The given scenario:
<img width="1123" alt="Screenshot 2024-02-16 at 9 04 22 PM" src="https://github.com/FeynmanLogic/PlayingwithChampSim/assets/112418441/2dcbe592-6822-40e1-a762-b3cd723e41fd">

There is an additional increase of 5 seconds in simulation time! Probable reasons: This may be due to the additional time needed in translation and replacement.
