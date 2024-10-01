## Contents
1.
2.
3.

## FLOMPS
The FLOMPS simulation workflow accepts a TLE file and simulates satellite adjacency, parameter server delegation and runs a mock Federated Learning cycle. _Note: FL does not run in a decentralised server mode to support the FLOMPS algorithm at this stage._ 

### CLI Format
python main.py flomps [TLE file] [options…]

### Available Options
* --start-time [YY:MM:DD HH:MM:SS]:
Specifies the simulation start time.
* -- end-time [YY:MM:DD HH:MM:SS]:
Sets the simulation end time.
* --timestep [int minutes]:
Time interval for satellite updates in minutes.
* --num-rounds [int]:
Number of federated learning training rounds.
* --model-type ["ResNet50", "SimpleCNN"]:
The machine learning model to use for federated learning.
* --data-set ["MNIST"]:
The dataset for training the model.

### Notes
- Further commands available in JSON for manual configuration of Satellite Simulator, Algorithm and Federated Learning modules.
- Note about required options: These options are required to run FLOMPS.  However, due to the program reading the JSON options file, these are likely already specified. Review the JSON options file to define pre-sets. Then, options provided in the command line can be instance specific for running simulations on the fly.

### Example
```shell python main.py flomps satellites.tle --start-time="2024-09-25 12:00:00" --end-time="2024-09-26 12:00:00" --timestep=60```
