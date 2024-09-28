# Contents
1. [System Architecture](#System-Architecture)
2. [Deep-Dive into the System Design](#Deep-Dive-into-the-System-Design)\
   i. [Control Block and Satellite Simulator Block](#Control-Block-and-Satellite-Simulator-Block) \
   ii. [Algorithm Block](#Algorithm-Block)\
   iii. [Federated Learning Block](#Federated-Learning-Block)
3.

# System Architecture
> [brief overview of the system architecture]

<div align="center">
<img src="https://github.com/Connor-bett-swin/i54SatelliteSwarms/blob/Wiki-Images/System%20architecture.PNG" alt="Alt text" width="1000"/>
</div>

> [explain that this is focused on component based architecture]


# Deep-Dive into the System Design
> [explanation of architecture - how the system works and how its broken down (pls mention its meant to be modular for standalone use)]\
> [add system architecture diagram in here]

<div align="center">
<img src="https://github.com/Connor-bett-swin/i54SatelliteSwarms/blob/Wiki-Images/Sat%20FL%20Sim%20UML%20class%20-%20Copy%20(4).jpeg" alt="Alt text" width="700"/>
</div>

## Module Factory
The Module Factory is responsible for creating modules according to the structure defined for configuration, input handling and output formatting. A module is designed to have compartments that encapsulate communication functionality and act as a facade, concealing internal simulation logic, making them simple to construct and utilise (see Module). Config, Handler and Output module compartments are pieced together and packaged for easy access. The Module Factory also defines module identifiers to support standalone execution and seamless mapping between command line input and configuration. 

### Module Creation
Once the relevant classes for a Module have been developed, putting them together is a two-step process. 

**1. Module Tuple** - 
This allows for combining the Config, Handler and Output into a wrapper, a single access point. Using the NamedTuple from Python typing, the classes are specified and containerised. This ensures that all aspects of the module remain “typed” in external files, meaning that the IDE can present its available properties and methods.

**2. Create Module** - 
This function instantiates the Core, Config and Handler and combines the Config, Handler and Output as the previously specified NamedTuple. Note that the Output is instantiated within the Module Core. 

```python
# Step 1: Module Tuple
class SatSimModule(NamedTuple):
    config: SatSimConfig
    handler: SatSimHandler
    output: SatSimOutput

# Step 2: Create Module
def create_sat_sim_module() -> SatSimModule:
    sat_sim = SatSim()
    sat_sim_config = SatSimConfig(sat_sim)
    sat_sim_handler = SatSimHandler(sat_sim)

    return SatSimModule(sat_sim_config, sat_sim_handler, sat_sim.output)
```

### Module Keys
These keys, stored in an Enum, are intended to match the parent JSON objects within the JSON configuration file for Modules. This streamlines calling a specific create module function by only needing to provide a key and makes command-line argument parsing to update Module configuration possible. All that is required is to provide an appropriate uppercase name representation of the existing JSON module options object.

```python
class ModuleKey(Enum):
    SAT_SIM = "sat_sim"
    ALGORITHM = "algorithm"
    FL = "federated_learning"
    
# (Excerpt from options.json) SAT_SIM string matches JSON
"sat_sim": {
    "start_time": "2024-09-24 11:00:00",
    "end_time": "2024-09-24 12:00:00",
```

## Argument Parser
The <system name> Argument Parser is a hierarchy of commands and options for the CLI to configure modules, run a simulation workflow and update global system settings. 
1. **Commands** - The first hierarchy level consists of commands of which there are two types: Workflow Commands and System Commands. All arguments pertaining to a particular workflow are embedded in its command. 
2. **Subparsers** - The next level introduces subparsers for each workflow. These are generally per module, but a workflow can also have subparsers for unique configurations, such as standalone module execution. 
    * To promote modularity, module subparsers are defined irrespective of workflow commands, such that they can be plugged into any. For example, the Satellite Simulator functionality may be applicable to both FLOMPS and another workflow. In this case, a singular defined Satellite Simulator subparser can be provided to both FLOMPS and other commands. 
3. **Arguments** - Finally, within subparsers, arguments are specified which correspond with the JSON configuration file properties designed to be user-facing.

## Control Block and Satellite Simulator Block

> What does it do?

***
<div align="center">
<img src="https://github.com/Connor-bett-swin/i54SatelliteSwarms/blob/Wiki-Images/Sat%20FL%20Sim%20UML%20class%20-%20Copy%20(3).jpeg" alt="Alt text" width="700"/>
</div>

## Algorithm Block

> What does it do?

***

<div align="center">
<img src="https://github.com/Connor-bett-swin/i54SatelliteSwarms/blob/Wiki-Images/Sat%20FL%20Sim%20UML%20class%20-%20Copy%20(2).jpeg" alt="Alt text" width="700"/>
</div>

## Federated Learning Block

> What does it do?