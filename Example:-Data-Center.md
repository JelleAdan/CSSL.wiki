In this section, an example of a data center is implemented in CSSL. Modern high-traffic websites must be capable to handle hundreds of thousands, possibly even millions, concurrent data requests from users and return the correct text, images, video or any other form of data in a reliable and fast manner. In order to meet these high volume requirements, it is common that data centers have multiple back-end server pools (a.k.a. server farms) that are each capable of handling multiple data requests, to which from now on will be referred to as jobs. A load balancer or dispatcher sits in front of these server pools and acts as a `traffic cop' routing all incoming jobs to server pools according to a certain policy.

# Description of the model

The serving process in a data center consists of the arrival, dispatching, execution and departure of jobs. In the figure below, a schematic overview of this process is shown.

![](https://github.com/JelleAdan/Images/blob/master/Patrick/DataCenterOverview.svg)

On the left-hand side the arrival of jobs is shown. It is assumed that jobs arrive according to a Poisson process with rate _lambda_. After arrival jobs are first sent to the dispatcher where they are assigned to a certain server pool. The job of the dispatcher is to ensure that the workload is equally distributed over all N server pools by using a certain load balancing policy which will be discussed below. The system contains a single dispatcher and it is assumed that the time it takes to dispatch a task is deterministic and equal to _epsilon_ time units per task. The dispatcher can only handle one task at a time. Due to this it is possible that an arriving task is not dispatched immediately but has to wait in a queue. When a task is eventually routed to one of the server pools it is assumed that it is always able to start execution immediately, i.e. each pool has an infinite amount of servers and therefore no queues ever exist. This assumption is justified when the number of servers per server pool is sufficiently large. The time required for execution of a task is assumed to be exponentially distributed with mean _1/mu_, and does not depend on the number of jobs contending for service. After the task has been completed it leaves the data center.

Returning to the aforementioned load balancing policy; the dispatcher assigns a server pool to a task according to either Join-the-Shortest-Queue (JSQ) or _Power-of-d_. In the _Power-of-d_ scheme, an arriving task is assigned to the server pool with the minimum number of active jobs among _d(N)_ randomly selected server pools, with _1 <= d(N) <= N_. When _d(N)=N_, we obtain the JSQ policy which is actually a special case of the _Power-of-d_ scheme. Here, it is assumed that the the value of _d_ does not affect the dispatching time required to assign a task to a server pool, so the dispatcher works equally fast under all circumstances. In addition, it was mentioned that the splitting of larger jobs into smaller ones will be examined. At the dispatcher the service time _B_ of the task at any server pool is known. If _B_ is greater than a certain threshold value, the task will be split into two jobs such that _B1_ uniform distributed in _[0,B]_ and _B = B1 + B2_. This policy requires the dispatcher to access the size of the task before dispatching them. Of course, again this comes with an expense in dispatching time, which is neglected in this work.

In order to examine the performance of the system for different load balancing policies as well as the effect of task splitting, three performance measures will be examined: 

1. The total number of jobs in the complete system.
2. The number of jobs in the queue of the dispatcher.
3. The number of jobs at the serverpools.

# Description of the simulation

## Model Elements

![](https://github.com/JelleAdan/Images/blob/master/Patrick/DataCenter_ModelElements.svg)

* `DataCenter : ModelElementBase`
* `JobGenerator : EventGeneratorBase`
* `Dispatcher : SchedulingElementBase`
* `ServerPool : SChedulingElementBase`

## Queue and queue objects

* `CSSLQueue<Job>`
* `Job : CSSLQueueObject<Job>`

## Observers

* `DataCenterObserver : ModelElementObserverBase`
* `DispatcherObserver : ModelElementObserverBase`
* `ServerPoolObserver : ModelElementObserverBase`

## Building the solution

Instantiate the simulation.

`Simulation sim = new Simulation("DataCenterSimulation", @"C:\CSSL")`

