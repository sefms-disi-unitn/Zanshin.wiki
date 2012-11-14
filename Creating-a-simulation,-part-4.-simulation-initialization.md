At this point of the tutorial, we have the models to represent our target system (in our case, the Meeting Scheduler) and a skeleton of the simulations we'd like to run, registered in _Zanshin's_ Simulation Console and Manager. Thus, we are now ready to combine them and make the simulations be, in fact, about our target system.

This will be done in three steps, which are the three final parts of this tutorial: in this page, we will register the target system with _Zanshin_ so the framework knows about the system's requirements. [Next](Creating a simulation, part 5. Simulate monitoring), we will simulate the monitoring part of the feedback loop, sending events about the life-cycle of runtime instances of our system's requirements. [Finally](Creating a simulation, part 6. Simulate adaptation), we simulate also the adaptation part of the loop, in which our target system acknowledges the adaptation instructions provided by _Zanshin_.

Before we begin, however, let's briefly review the class `ZanshinRemote`, seen in one of the methods declared by the `Simulation` interface in the [previous part](Creating a simulation, part 3. A simple Simulation class) of the tutorial. An instance of this class, provided to every simulation, is what allows target systems to communicate with the adaptation framework.


_Zanshin's_ Remote API
----------------------

Work in progress...



Next: [simulate the monitoring part](Creating a simulation, part 5. Simulate monitoring)