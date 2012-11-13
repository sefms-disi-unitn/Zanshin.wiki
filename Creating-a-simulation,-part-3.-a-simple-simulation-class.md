In the previous steps of this tutorial, we have created both a [meta-model](Creating a simulation, part 1. The meta model) and a [model](Creating a simulation, part 2. The model) of the requirements of a system that we would like to simulate as a _target system_ managed by _Zanshin_ (using as an example the Meeting Scheduler). 

In this part, we will understand how simulations in _Zanshin_ work, by writing and running a very simple simulation which does not actually refer to the Meeting Scheduler yet (and, therefore, does not yet use the models produced earlier). In the three final steps of this tutorial, this simulation will be enhanced in order to actually send the models to _Zanshin_ and then simulate logging information about a user attempting to satisfy the system requirements, failures in such requirements and adaptation actions proposed by the framework.


The Simulation Console
----------------------

The _Zanshin_ repository contains a project --- which you probably already know --- called `zanshin-simulations`. This project contains an "executable" class in package `it.unitn.disi.zanshin.simulation` called `Main` which provides a text-based interface for running existing simulations called _Simulation Console_. Instructions on how to execute the console are given in the wiki page [[How to run Zanshin simulations]].

Although simulations for your own system could be implemented from scratch, obtaining somehow the models, sending them to _Zanshin_ along with logging information and waiting for the results, a more interesting way to run these simulations (at least in our point of view) is to extends the `zanshin-simulations` console (preferably contributing to the repository afterwards) to include them, and running them via the Simulation Console.

The `Main` class in the `zanshin-simulations` project provides only a console that interprets simple commands such as `list` and `sim` from the user (for a complete list of commands, run the console and type `help`). The simulations are actually ran by the `SimulationManager` class, which resides in the same package as the `Main` class. Also in this same package, you can find a `simulation.properties` file, listing the existing simulations that should be loaded by the Manager.

To add a new simulation to be executed by the manager through the console, you need to perform two steps: providing a class that implements the `it.unitn.disi.zanshin.simulation.cases.Simulation` interface and adding such class to the list of existing simulations in the `simulation.properties` file. We go through these steps next.


The Simulation interface
------------------------

Simulation classes have to implement the `it.unitn.disi.zanshin.simulation.cases.Simulation` interface, thus providing implementation for a few methods. The Simulation Manager will use these methods to run a specific simulation when asked to do so by the Simulation Console (and therefore by the user). Below, we list the methods that should be implemented, what they are supposed to do and what exactly the Simulation Manager/Console need them for (exceptions were omitted):

* `String getName()`: should return the user-friendly name of the simulation, which is also included in the `simulation.properties` file and is given to the simulation object by the Manager in the initialization method, below. It's also used to print the list of simulations when the user uses the `list` command in the Console;

* `void init(String name, ZanshinRemote zanshin)`: should perform any initialization code that is necessary before actually running the simulation. This method is called when simulations are loaded by the Manager from the `simulations.properties` file (before the Console is even available). The Manager sends to the simulation object the user-friendly name of the simulation (which should be provided through the `getName()` method above) and a reference to the _Zanshin_ server, which would be used by the simulation to contact the framework (more on this in later steps of the tutorial). The initialization method is a good place to register the system with _Zanshin_ by sending the system's models to the framework. This will be covered in the [next step](Creating a simulation, part 4. Simulation initialization) of the tutorial;

* `void runNextPart()`: should run the next part of the simulation. Simulations of adaptation scenarios invariably consist of something wrong happening at the target system, the adaptation framework coming up with a response, the target system doing something with that response which may or may not cause another problem to happen, and so on. Every section of this dialog between target system and _Zanshin_ that concerns the former is considered a simulation part. The Manager will ask the simulation to run its parts one after another, possibly waiting for the frameworks response between parts (see `shouldWait()`, below), until the simulation has ended (see `hasFinished()`, below);

* `boolean hasFinished()`: should indicate with a Boolean return value if there are further parts to be run in this simulation (`false`) or if the simulation has no more parts and has, thus, ended (`true`). The Manager performs a loop, asking the simulation to run its next part (see `runNextPart()`, above) until this method returns `true`;

* `boolean shouldWait()`: indicates, also with a Boolean return value, if the simulation should wait for a response from _Zanshin_ before running the next part. The Manager will use this method **after** every simulation part has been executed and, if the method returns `true`, it puts the current thread on hold (via the `Object.wait()` method from the Java API) in the lock object given by the simulation itself (see `getLock()`, below). This means that the simulation will only continue after it's notified by _Zanshin_;

* `Object getLock()`: returns an object (any object) that will serve as a _monitor_ in which the thread running the simulations will wait if necessary. A _monitor_ is a reference to an object that is used by a thread to call the method `Object.wait()`, which blocks that thread, and is also used by another thread to call the method `Object.notify()` (or `Object.notifyAll()`), which unblocks the first thread. The Manager will use the object returned from this method to make simulations wait for _Zanshin_ to respond. Once that happens, a Simulated Target System (more about this in the next steps of the tutorial) will have to "wake the simulation up" when appropriate;

* `void reset()`: resets the simulation, bringing it back to its initial state, when none of its parts were run. This method is called by the Manager at the beginning of the procedure that runs a simulation, in case the user, through the Console, asks to run a simulation twice. Since only one simulation object (for each simulation class) is created at the Manager's initialization, a reset method is necessary to place this object back at the start of the simulation.

By reading the descriptions above, one can quickly conclude that part of these functionalities (e.g., storing the simulation's name, managing the simulation's parts, etc.) could be implemented once and used by any simulation. This is exactly what the `AbstractSimulation` class does. We go through it next.


The AbstractSimulation class
----------------------------

The `it.unitn.disi.zanshin.simulation.cases.AbstractSimulation` class is, as its name already suggests, an abstract class that implements the `Simulation` interface, providing concrete implementation for some of the required functionality, namely:

* It implements the `init()` method, storing the simulation's name and the reference to the _Zanshin_ remote server in `protected` attributes and declaring an abstract `doInit()` method which should be used by the concrete simulation classes to execute their specific initializations;

* It provides an implementation for `getName()`, simply returning the name that was received in the `init()` method;

* Using a list of simulation parts and an internal index, `AbstractSimulation` implements methods `runNextPart()`, `hasFinished()`, `shouldWait()` and `reset()`, leaving to the concrete classes the obligation to implement only the `getLock()` method (other than the `doInit()` method that it declares itself).

The `AbstractSimulation` class accomplishes `hasFinished()` and `reset()` trivially by manipulating its internal index. The other two method --- `runNextPart()` and `shouldWait()` --- however, are delegated to the simulation part. Therefore, objects in the `AbstractSimulation`'s list should implement the interface `it.unitn.disi.zanshin.simulation.cases.SimulationPart`, which declares methods `run()` --- to run the simulation part --- and `shouldWait()` --- to indicate if the simulation should wait after this specific part is ran.

Therefore, a simulation that extends `AbstractSimulation` only has to implement the two aforementioned methods (`getLock()` and `doInit()`) and, in its initialization method, it should add to the attribute `parts` (the list of simulation parts, which is already instantiated by `AbstractSimulation`) the different parts of the simulation. Let's see that in practice next.


Creating a Simulation for the Meeting Scheduler
-----------------------------------------------

Work in progress...



Next: [implement proper initialization of your simulation](Creating a simulation, part 4. Simulation initialization)