# Overview

![](https://github.com/JelleAdan/Images/blob/master/Patrick/RLProcess.png)

IPE figure and high level functionality

# Getting started

There are many reinforcement learning libraries available in Python. To make them work with CSSL, a RL interface is build with Python. This section explains the use of this interface by means of an example: `AccessControllerExample`.

## Building simulation environment



`RLElementBase : SchedulingElementBase`

- Explain state
- Explain GetAction and Act



`    public class RLLayer : RLLayerBase
    {
        public AccessController ac { get; set; }

        public override void BuildTrainingEnvironment()
        {
            Settings.WriteOutput = false;

            Simulation = new RLSimulation("Access_controller_simulation");

            ac = new AccessController(Simulation.MyModel, "Access_controller", this);
        }
    }`

OR: Just explain implement `BuildTrainingEnvironment`

`
namespace AccessControllerExample
{
    class Program
    {
        static void Main(string[] args)
        {
                RLLayer layer = new RLLayer();

                RLController controller = new RLController(layer, cts);

                controller.Run();
        }
    }
}
`


`RLLayer : RLLayerBase`

`RLSimulation : Simulation`

`Response`


# Elements





![](https://github.com/JelleAdan/Images/blob/master/Patrick/PrintscreenAccesControllerMain.PNG)


