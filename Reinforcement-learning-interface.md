There are many reinforcement learning libraries available in Python. To make an RL agent work with CSSL, a RL interface is build with Python. This way, a discrete-event simulation can be build in CSSL and a RL agent trained in Python.

## Getting started

See [CSSL overview](https://github.com/JelleAdan/CSSL/wiki#overview) for the components in CSSL. To use the RL interface, the following steps should be taken.

- Use one or more implementations of `RLElementBase : SchedulingElementBase` in your `Model`. These elements will communicate with your RL agent.
- Use an implementation of `RLLayerBase` to build your training environment. This class contains your `RLSimulation : Simulation`.
- There is no need to set any settings in `Experiment`. The training parameters (such as duration and replications) should be set in the RL agent on the Python side.

This section explains the use of this interface by means of an example: the AccessController.

- [Link to description of the AccessController problem](https://github.com/JelleAdan/Images/blob/master/Patrick/CSSRL.pdf).
- [Link to CSSL Github repository](https://github.com/JelleAdan/CSSL). Run `AccessController.Program` to start it up on the C# side. The different classes used to build this system can be found in `CSSL.Examples.AccessController`
- [Link to GitHub repository containing Python files for the AccessController](https://github.com/JelleAdan/PyCSSLRL). Change the path in `access_controller_cssl.py` as explained [Python](#python) section, and run it to start it up on the Python side.
- Make sure the the allocated memory for the response, the `responseLength`, is aligned on both the C# and Python side.

## Overview

On a high level the communication will pass through the following components.

![](https://github.com/JelleAdan/Images/blob/master/Patrick/RLProcess.png)


### `RLElementBase : SchedulingElementBase`

See the `Dispatcher` class in `namespace CSSL.Examples.AccessController`.

The user should implement at least one class derived from `RLElementBase` and include it in the `Model`. This element communicates with the RL agent. 

- `GetAction(state, reward)` seeks an action from the RL agent by sending its current `state` and `reward` for the previous action taken. If this method is called, the CSSL simulation pauses, until it receives the action from the RL agent in following method. Make sure to call the `GetAction(state, reward)` **not more than once per CSSLEvent**.
- `Act(action)` receives the `action`, which is an `int`. Now the simulation is resumed within CSSL, until the next `GetAction` is called.
- Both the `state` and `reward` should be implemented by the user and can either be a `double[]` or `double[][]` and `int` or `double`, respectively.
- `SendFinalResponse(state, reward)` stops the simulation from the C# side. If this method is called, it sets the `isDone` flag to true and sends the final response to the RL agent. Make sure to implement a correct handling (either reset the environment or stop the complete simulation) in the RL agent if the `isDone` is true.

### `RLLayerBase`

See the `RLLayer` class in `namespace CSSL.Examples.AccessController`.

The user should implement one class derived from the `RLLayerBase` and pass this to the constructor of the `RLController`.

- Implement the method `BuildTrainingEnvironment` in which the user should create the `RLSimulation : Simulation` and attach a `Model` to it.

### `RLController`

Finally the `RLController` wraps everything up and with `Run()` the simulation is started from the C# side.

```
namespace AccessControllerExample
{
    class Program
    {
        static void Main(string[] args)
        {
            int responseLength = 1000;

            RLLayer layer = new RLLayer();

            RLController controller = new RLController(layer, responseLength);

            controller.Run();
        }
    }
}
```

`int responseLength = 1000` sets the allocated bytes for the memory(-mapped file) for the response. The response is the state, rewards, isDone and info combined. In applications where the response gets bigger, for instance with large state spaces, make sure to sufficiently increase the allocated memory. This should be aligned with the set value of `response_length` on the Python side.

### Python

In the [PyCSSLRL repository](https://github.com/JelleAdan/PyCSSLRL) the file `csslrl.py` can be found. The user should import the `rl_layer`

`from csslrl import rl_layer`

as is done in `access_controller_cssl.py` for the example.

The path to where the CSSL.dll is located should be passed to the rl_layer to build the environment. The environment can be used as follows:

```
response_length = 1000
env = rl_layer(r'C:\...\CSSL\AccessControllerExample\bin\Release\netcoreapp3.1', response_length)

reps = 10

for i in range(0, reps):

    state, isdone, info = env.reset()
    for i in range(0,6000):
        action = get_random_action(state)
        state, reward, isdone = env.act(action)
        
        if isdone:
            break
```
