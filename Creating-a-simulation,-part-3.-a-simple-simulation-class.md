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


Creating a Simulation skeleton
------------------------------

We will finally start implementing our simulation class by creating a skeleton implementation that will just print messages in the standard output. In the remainder of the tutorial we will replace this mock implementation with a real simulation that uses _Zanshin_. Let's first remember the two simulations we are going to implement for the Meeting Scheduler in this tutorial, described in the [previous step](Creating a simulation, part 2. The model) of the tutorial:

1. _AR1_ specifies that task _Characterize Meeting_ should never fail. At runtime, this task fails and _AR1's_ adaptation strategies are to retry the task in 5 seconds (applicable at most twice per user session) or, if that fails, abort;

2. _AR4_ is also a "never fail" _AwReq_, but targeting goal _Find a suitable room_. At runtime, one of its descendant leaf elements fails, propagating the failure also to the goal. _AR4's_ adaptation strategy is to use reconfiguration.

In the [first part](Creating a simulation, part 1. The meta model) of this tutorial, we have already created a package in the `zanshin-simulation` project to hold our meta-model (`it.unitn.disi.zanshin.simulation.cases.scheduler` in the case of the Meeting Scheduler). Create new classes for your simulations inside this package. In our case, the classes `SchedulerAR1FailureSimulation` and `SchedulerAR4FailureSimulation` were created. All simulation classes should extend `it.unitn.disi.zanshin.simulation.cases.AbstractSimulation`.

The skeleton code for the AR1 failure simulation of the Meeting Scheduler is shown in the listing below. The skeleton for the AR4 failure simulation is exactly like it, replacing occurrences of `AR1` with `AR4`.

```java
package it.unitn.disi.zanshin.simulation.cases.scheduler;

import it.unitn.disi.zanshin.simulation.cases.AbstractSimulation;
import it.unitn.disi.zanshin.simulation.cases.SimulationPart;

public class SchedulerAR1FailureSimulation extends AbstractSimulation {
	private Object lock = new Object();

	/** @see it.unitn.disi.zanshin.simulation.cases.Simulation#getLock() */
	@Override
	public Object getLock() {
		return lock;
	}
	
	/** @see it.unitn.disi.zanshin.simulation.cases.AbstractSimulation#doInit() */
	@Override
	protected void doInit() throws Exception {
		// Initializes the simulation.
		System.out.println("Initializing Meeting Scheduler simulation of AR1 failing...");
		
		// Adds the first part of the simulation to the list.
		parts.add(new SimulationPart() {
			@Override
			public boolean shouldWait() {
				return false;
			}
			
			@Override
			public void run() throws Exception {
				System.out.println("First part of the Scheduler/AR1 simulation running...");
			}
		});
		
		// Adds the second part of the simulation to the list.
		parts.add(new SimulationPart() {
			@Override
			public boolean shouldWait() {
				return false;
			}
			
			@Override
			public void run() throws Exception {
				System.out.println("Second part of the Scheduler/AR1 simulation running...");
			}
		});
	}
}
```


Registering the simulation
--------------------------

As previously mentioned, for a simulation to be loaded by the Simulation Manager, you have to register it in the `simulation.properties` file. If you open this file, you will see some simulations already registered, for example, the initial A-CAD simulations:

```properties
# Case 01: A-CAD as target system, a failure in AR15 for an instance of goal "Register Call".
cases.1.name = A-CAD Simulation - AR15 Failure - "Register Call", instance
cases.1.simulationClass = it.unitn.disi.zanshin.simulation.cases.acad.AcadAR15FailureSimulation

# Case 02: A-CAD as target system, a failure in AR11 for an instance of quality constraint "Dispatching occurs in 3 min".
cases.2.name = A-CAD Simulation - AR11 Failure - "Dispatching occurs in 3 min", instance
cases.2.simulationClass = it.unitn.disi.zanshin.simulation.cases.acad.AcadAR11FailureSimulation
```

As you can probably guess, to register a new simulation you should provide properties with keys `cases.#.name` and `cases.#.simulationClass`, where `#` should be replaced by a number that hasn't yet been used (preferably, we should increment the last used number and use that). The `name` key should be associated with the user-friendly name of the simulation, whereas the `simulationClass` key should be associated with the fully-qualified name of the a class that implements `Simulation` (or, in our case, extends `AbstractSimulation`, which also works).

So, in the case of the meeting scheduler, the two simulation skeletons were registered in the Manager by adding the following lines to the `simulation.properties` file:

```properties
# Case 03: Meeting Scheduler as target system, a failure of AR1 for an instance of "Characterize Meeting" task.
cases.3.name = Meeting Scheduler Simulation - AR1 Failure - "Characterize meeting", instance
cases.3.simulationClass = it.unitn.disi.zanshin.simulation.cases.scheduler.SchedulerAR1FailureSimulation

# Case 04: Meeting Scheduler as target system, a failure of AR4 for an instance of "Find a suitable room" goal.
cases.4.name = Meeting Scheduler Simulation - AR4 Failure - "Find a suitable room", instance
cases.4.simulationClass = it.unitn.disi.zanshin.simulation.cases.scheduler.SchedulerAR4FailureSimulation
```

After that, if you run the Simulation Console (again, refer to [[How to run Zanshin simulations]]), you should be able to see and run your simulation skeletons, like the example console output below shows:

```
残心へようこそ (Welcome to Zanshin!)

Initializing simulations, please wait...

Initializing Meeting Scheduler simulation of AR1 failing...
Initializing Meeting Scheduler simulation of AR4 failing...
Done. If you need assistance, use the 'help' command.

list
#	Simulation
1	A-CAD Simulation - AR15 Failure - "Register Call", instance
2	A-CAD Simulation - AR11 Failure - "Dispatching occurs in 3 min", instance
3	Meeting Scheduler Simulation - AR1 Failure - "Characterize meeting", instance
4	Meeting Scheduler Simulation - AR4 Failure - "Find a suitable room", instance

sim 3
First part of the Scheduler/AR1 simulation running...
Second part of the Scheduler/AR1 simulation running...

sim 4
First part of the Scheduler/AR4 simulation running...
Second part of the Scheduler/AR4 simulation running...

exit

さようなら (Goodbye!)
```

Remember you have to have the _Zanshin_ framework running otherwise the A-CAD simulations (which are complete simulations) won't be properly loaded, crashing the Simulation Manager and the Console (better handling of errors hasn't been implemented and is also part of future work). As an alternative to running _Zanshin_, you could at this point disable all simulations but the ones we have just created, by placing a `#` character in front of their definitions in the `simulation.properties` file. However, after the [next step](Creating a simulation, part 4. Simulation initialization) of the tutorial, we will need _Zanshin_ also for the simulations we are currently developing so you might as well get used to running it...

Next: [implement proper initialization of your simulation](Creating a simulation, part 4. Simulation initialization)