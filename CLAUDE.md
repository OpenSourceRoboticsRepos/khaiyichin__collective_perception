# CLAUDE.md

Guidance for working in this repository (IROS 2023, "Minimalistic Collective Perception with Imperfect Sensors", arXiv 2209.12858).

## What it is
Robots with imperfect ground sensors (accuracies b, w) estimate the fraction f of black tiles: local maximum-likelihood
estimate with its Fisher information, social estimate from the neighbours, and the informed estimate that combines both.

- `collective_perception_static/`: Python simulator on fixed graphs (graph-tool); `collective_perception_py/sim_modules.py` holds
  the equations, `viz_modules.py` the metrics (convergence, decision fractions) and plots.
- `collective_perception_dynamic/`: ARGoS 3 + Buzz + Khepera IV; `src/brain.cpp` holds the equations, `buzz/body*.bzz` the robot
  behaviour, `src/collective_perception_loop_functions.cpp` the experiment. Output in protobuf (`proto/`).
- `apptainer/`: the authors' container recipes. `docs/`: parameter files and scripts.

## Docker
```
docker build -t osrr/khaiyichin__collective_perception:demo .
docker run --rm --init osrr/khaiyichin__collective_perception:demo                            # demo
docker run --rm --init osrr/khaiyichin__collective_perception:demo bash docker/run_tests.sh   # pytest and Catch2
docker run --rm --init -v <out>:/out osrr/khaiyichin__collective_perception:demo \
  python3 docker/run_static.py /out scale-free:0.55:10:0.675      # topology:f:R:accuracy (U = heterogeneous), 30 trials
docker run --rm --init -v <out>:/out osrr/khaiyichin__collective_perception:demo \
  python3 docker/run_dynamic.py /out 1:0.55:0.675                 # density:f:accuracy, 30 trials
```
`<out>` must be writable by uid 1001. One static cell takes 25-40 min of CPU with R = 10, one dynamic cell 40-60 min.
`run_static.py --own` uses `docker/own_model.py`, an independent numpy implementation (seconds per cell);
`docker/check_identical.py` compares it with the library on identical observations.

## Notes
- The shipped `param_multi_agent_sim_dynamic.argos` lacks `<assumed_sensor_probability bool="false" value="-1"/>`, which the
  loop functions require (the program exits with code 1 and an empty message); `run_dynamic.py` adds it.
- The convergence threshold of the plotting code defaults to 0.005; the paper uses 0.01.
- graph-tool must stay at 2.45: `price_network()` of 2.57, 2.59 and 2.80 gives graphs with one hub of ~65 of 100 robots, not the
  Barabasi-Albert graphs of the paper (hub of ~19).
