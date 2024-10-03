## Contents
1.
2.
3.

## Environment Setup
### Python venv

Run the following in your desired folder:
```shell
python -m venv .venv
```
```shell
pip install -r requirements.txt
```

Note: Due to a currently unresolved pip error, the following packages are required to be installed manually:
* Tensorflow
* Skyfield
* numpy
* flwr
* pandas


## FLOMPS
The FLOMPS simulation workflow accepts a TLE file and simulates satellite adjacency, parameter server delegation and runs a mock Federated Learning cycle. 

_Note: FL does not run in a decentralised server mode to support the FLOMPS algorithm at this stage and Satellite Simulator GUI mode is currently unsupported._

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
The machine learning model to use for federated learning (SimpleCNN recommended for testing).
* --data-set ["MNIST"]:
The dataset for training the model.

**NOTE: Argument options must use dashes e.g. --start-time. Argparse automatically stores the dash input format as the JSON format (--start-time -> start_time).**

### Notes
- Further commands available in JSON for manual configuration of Satellite Simulator, Algorithm and Federated Learning modules.
- Note about required options: These options are required to run FLOMPS.  However, due to the program reading the JSON options file, these are likely already specified. Review the JSON options file to define pre-sets. Then, options provided in the command line can be instance specific for running simulations on the fly.

### Configuration Using options.json
In addition to the CLI options, FLOMPS relies on an options.json file to define more detailed settings. This file allows the user to pre-configure the satellite simulation, algorithm behaviour, and federated learning settings.

#### Structure of options.json
The JSON file is structured into three main sections:

##### Satellite Simulation (sat_sim)

Configures parameters like the simulation's start and end times, time step for updates, and the number and type of satellites.
Example:

    "sat_sim": {
        "start_time": "2024-09-24 12:00:00",
        "end_time": "2024-09-24 14:00:00",
        "timestep": 600,  // in seconds
        "satellite_count": 4,
        "constellation_type": "delta",
        "ground_station": {
            "location": {
                "lat": 35.6895,
                "long": 139.6917
            }
        }
    }

### Example
```shell
python main.py flomps TLEs/SatCount4.tle --start-time "2024-09-25 12:00:00" --end-time "2024-09-26 12:00:00" --timestep 60
```
