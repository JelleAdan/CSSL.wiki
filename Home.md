# C# Simulation Library (CSSL)

## Discrete Event Simulation (DES)

The C# simulation library (CSSL) is a class library for discrete event simulation (abbreviated DES). Discrete event simulation is a technique to simulate the behavior and performance of systems. DES models a system as a series separate, discrete, events. This makes DES a highly efficient simulation technique when compared to alternatives such as, for example, discrete time interval simulation. 

![](https://github.com/JelleAdan/Images/blob/master/Jelle/DES.png)

## Overview
CSSL is a C# class library for .NET Core 2.1. On a high level, CSSL comprises the following elements.

![](https://github.com/JelleAdan/Images/blob/master/Jelle/CSSL.png)

The starting point for any simulation is always the "Simulation" component, which by default contains instances of the "Experiment", "Executive", "Model" and "Observers" classes. Separately, CSSL contains the settings and utilities classes. The functionality of each of these elements is described in the respective sections. Furthermore, a walk-through example is provided to illustrate the capabilities of CSSL. 

Jump to:
* [Experiment](#experiment)
* [Executive](#executive)
* [Model](#model)
* [Observers](#observers)
* [Settings](#settings)
* [Utilities](#utilities)

# Experiment

In the `Experiment` class the user can design a simulation experiment by specifying the following properties:
* `LengthOfExperimentWallClock` Sets a limit on the wall clock time for the complete experiment
* `LengthOfReplication` Sets a limit on the simulated time for a single replication, includes `LengthOfWarmUp`
* `LengthOfReplicationWallClock` Sets a limit on the wall clock time for a single replication, includes `LengthOfWarmUp`
* `LengthOfWarmUp` Specifies the warm-up time for a simulation replication
* `NumberOfReplications` Specifies the number of replications

# Executive

Within DES the ability to schedule and execute events is a necessity. In CSSL the executive is responsible for the execution of events. The executive holds a data structure that implements the `ICalendar` interface that stores all scheduled events. In DES, this is sometimes also called the future event set (FES). By default, this is calendar based on a `List<CSSLEvent>`. The user can implement a custom calendar and provide an instance to the executive via the `Executive.SetCalendar(ICalendar)` method.

# Model

The `Model` serves as a container for all instances that implement the `ModelElementBase` class. 

# Observers

# Settings

In the `Settings` class the following properties can be specified:
* `FixSeed` ensures the same seed for all `ExtendedRandom` instances used in classes derived from `Distribution`
* `Verbose` enables verbose output to the console

# Utilities


