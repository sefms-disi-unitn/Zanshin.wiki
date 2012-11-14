At this point of the tutorial, we have the models to represent our target system (in our case, the Meeting Scheduler) and a skeleton of the simulations we'd like to run, registered in _Zanshin's_ Simulation Console and Manager. Thus, we are now ready to combine them and make the simulations be, in fact, about our target system.

This will be done in three steps, which are the three final parts of this tutorial: in this page, we will register the target system with _Zanshin_ so the framework knows about the system's requirements. [Next](Creating a simulation, part 5. Simulate monitoring), we will simulate the monitoring part of the feedback loop, sending events about the life-cycle of runtime instances of our system's requirements. [Finally](Creating a simulation, part 6. Simulate adaptation), we simulate also the adaptation part of the loop, in which our target system acknowledges the adaptation instructions provided by _Zanshin_.

Before we begin, however, let's briefly review the class `ZanshinRemote`, seen in one of the methods declared by the `Simulation` interface in the [previous part](Creating a simulation, part 3. A simple Simulation class) of the tutorial. An instance of this class, provided to every simulation, is what allows target systems to communicate with the adaptation framework.


_Zanshin's_ Remote API
----------------------

If you read any of the [publications](http://disi.unitn.it/~vitorsouza/academia/publications/) about _Zanshin_, you probably know that the framework is implemented as a set of [OSGi](http://www.osgi.org) bundles, which mean they run in an OSGi container. To be able to manage target systems that run outside this container, we have recently implemented a Remote API for _Zanshin_, using [Java RMI](http://www.oracle.com/technetwork/java/javase/tech/index-jsp-136424.html) (Remote Method Invocation), allowing the framework to communicate with any Java application. Other, more general, means of communication ([SOAP](http://en.wikipedia.org/wiki/SOAP), [REST](http://en.wikipedia.org/wiki/REST), etc.) could also be implemented.

An external Java application talks to _Zanshin_ using the class `it.unitn.disi.zanshin.remote.ZanshinRemote`, provided by the `zanshin-remote` project. Notice, for example, that the `zanshin-simulations` project contains the library `lib/zanshin-remote.jar`, which was built by exporting the `zanshin-remote` project as a JAR file. In the [[How to run Zanshin simulations]] wiki page, you can see that this library is added to the _classpath_ when running the Simulation Console.

`ZanshinRemote` implements `IZanshinServer`, an interface that defines methods the _Zanshin_ framework should provide in its Remote API. Another class, internal to the framework (more specifically, `it.unitn.disi.zanshin.controller.internal.server.ZanshinRMIServer` in project `it.unitn.disi.zanshin.controller`) also implements this interface. These two classes are responsible for the communication between target system and framework: the former at the client side, the latter at the server side.

`ZanshinRemote`, which is used at the client side, basically just redirects all requests to `ZanshinRMIServer` via RMI. The requests available for clients to make are the methods defined in the `IZanshinServer` interface, namely (exceptions omitted):

* `String registerTargetSystem(ITargetSystem targetSystem, String metaModel, String model)`: before a target system can be managed by _Zanshin_, it should inform the framework about itself. _Zanshin_ needs three things from each target system, respectively the three arguments for this method: a reference to a controller at the target system's side so the framework can send callbacks to inform the system of adaptation instructions, the contents of the target system's requirements meta-model (produced in [part 1](Creating a simulation, part 1. The meta model) of this tutorial) and the contents of the target system's requirements model (produced in [part 2](Creating a simulation, part 2. The model) of this tutorial). This method will return a target system ID, which should be used in future calls to the framework. The target system ID is the `name` you gave to the `EPackage` of your target system's meta-model when you created it;

* `Boolean isTargetSystemRegistered(String targetSystemId)`: convenience method to ask _Zanshin_ if a specific target system has already been registered so you don't attempt to do it again. Given the ID of the target system we're interested in (again, the ID is the name of the meta-model package), the framework returns `Boolean.TRUE` if it already knows about the system, `Boolean.FALSE` otherwise;

* `Boolean unregisterTargetSystem(String targetSystemId)`: removes from _Zanshin_ any knowledge about the target system whose ID is specified as argument, freeing resources at the server side and allowing a client, for example, to register a new version of it, if desired;

* `Long createUserSession(String targetSystemId)`: a target system may have many users and one user session should not interfere with other users. Therefore, before sending logging information to _Zanshin_, it's necessary to create a new user session and receive a user session ID (which, differently from the target system's ID, is not a string, but a number). The framework will maintain different instances of the system's requirements in memory for every user session that has been created. The client should inform the ID of the target system for which a new user session should be created;

* `Boolean disposeUserSession(String targetSystemId, Long userSessionId)`: similarly to unregistering a target system, disposing a user session frees resources at the server side and should be used when the user is done operating the system. Better session handling with timeouts to clean up stale sessions is still in our to-do list for _Zanshin_;

* `void logRequirementStart(String targetSystemId, Long userSessionId, String requirementsName)` and other life-cycle monitoring methods (`Success`, `Failure`, `Cancellation`): these methods should be used by the target system to send _Zanshin_ logging information about its requirements changing state. When an user starts executing a task, the system should log a start for that task in a particular user session, if the user finishes executing the task successfully, the system should log the task's success, and so forth. As arguments, the target system should specify its ID, the user session in question and the name of the meta-model class that represents the requirement instance that has changed state.

Taking the Meeting Scheduler's first simulation as an example, what we have to do is to send the Scheduler's model and meta-model using `registerTargetSystem()`, then create a user session with `createUserSession()` to simulate someone trying to organize a meeting, then use methods `logRequirementStart()` and `logRequirementFailure()` referring to meta-class `T_CharactMeet` to represent the fact that the meeting organizer tried to characterize the meeting, but the system failed. At the end of the simulation, we would use `disposeUserSession()` to release resources. Let's focus on system registration next.



Registering your system in _Zanshin_
------------------------------------

If 



Next: [simulate the monitoring part](Creating a simulation, part 5. Simulate monitoring)