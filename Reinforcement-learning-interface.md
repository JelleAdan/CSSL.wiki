There are many reinforcement learning libraries available in Python. To make them work with CSSL, a RL interface is build with Python. This section explains the use of this interface by means of an example: `AccessControllerExample`.


# Elements

`static void Main(string[] args)
        {
            var cts = new CancellationTokenSource();
            var token = cts.Token;

            Task.Run(() =>
            {
                RLLayer layer = new RLLayer();

                RLController controller = new RLController(layer, cts);

                controller.Run();

            });

            while (true)
            {
                if (Console.ReadKey(true).Key == ConsoleKey.Spacebar)
                {
                    Console.WriteLine("CSSL canceled.");
                    cts.Cancel();
                    break;
                }
            }
}`



![](https://github.com/JelleAdan/Images/blob/master/Patrick/PrintscreenAccesControllerMain.PNG)

## `RLElementBase : SchedulingElementBase`

## `RLLayer : RLLayerBase`

## `RLSimulation : Simulation`

## `Response`

# Example: AccessController

