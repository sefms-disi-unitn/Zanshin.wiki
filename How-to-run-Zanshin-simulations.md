To run _Zanshin_ simulations there are two things to do: execute _Zanshin_ inside Equinox, the OSGi container that comes with Eclipse, and executing the Simulation Console, an external application that allows you to run the simulations.

To do so, you need to have *Eclipse* installed and running, with _Zanshin's_ projects downloaded and opened in the workspace. If you haven't done so already, follow the instructions at the [[How to download Zanshin]] wiki page.


Running the _Zanshin_ Server
----------------------------

_Zanshin_ can be run as a server that accepts connections from external applications which would like to take implement adaptivity based on the framework's feedback loop architecture. To do so, follow the steps below:

1. Click the menu _Run -> Run Configurations...;

2. At the left-hand side of the _Run Configurations_ window, select the _OSGi Framework_ item and click the _New launch configuration_ button at the top of the list (first button on the left). A new configuration is created and opened at the right-hand side of the window;

3. Fill in the _Name_ field with a name for your run configuration (e.g., _Zanshin_);

4. At the _Bundles_ tab, click the _Deselect All_ button at the right of the list and then mark all `it.unitn.disi.zanshin` bundles shown in the list under the _Workspace_ category;

5. _Zanshin_ bundles should be loaded at a specific order to make sure that dependencies are ready to be injected when needed. Therefore, set the following start levels for the bundles by clicking on the word _default_ next to their names and changing it to a number: `adaptation` = 4, `adaptation.qualia` = 4, `controller` = 4, `core` = 3, `logging` = 2 and `monitoring` = 5;

6. Locate and mark the bundles `org.apache.felix.gogo.shell`, `org.eclipse.equinox.console` and `org.eclipse.equinox.ds`. You can use the filter bar at the top of the list to search for it more quickly;

7. In order to add all other required dependencies, click the _Add Required Bundles_ button many times, until no more bundles are selected by Eclipse (straight below this button there is a count of selected bundles that you can monitor -- e.g., _49 out of 1062 selected_);

8. Change to the _Arguments_ tab and add two extra switches to the end of the _VM arguments_ field: ` -Dosgi.framework.extensions=org.eclipse.equinox.weaving.hook -XX:-UseSplitVerifier` (note: don't delete what's already there and make sure you separate the existing switches from these new ones with a blank space);

9. Change to the _Settings_ tab to make sure you select a Java 7 runtime environment. Marking _Clear the configuration area before launching_ is also recommended as it may help if you experience strange problems during the execution;

10. Click _Apply_, then _Run_.

You should see many logging messages in Eclipse's _Console_ view. Just to give an idea, these are the informational messages printed by _Zanshin_ v0.91 when started (other messages were deleted on purpose, this is just to give you a reference):

```
[zanshin.logging          ] INFO: BundleEvent STARTED
[zanshin.core             ] INFO: Zanshin Core Component starting...
[zanshin.core             ] INFO: ServiceEvent REGISTERED
[zanshin.core             ] INFO: ServiceEvent REGISTERED
[zanshin.core             ] INFO: BundleEvent STARTED
[zanshin.controller       ] INFO: Zanshin Controller Component starting...
[zanshin.controller       ] INFO: ServiceEvent REGISTERED
[zanshin.controller       ] INFO: Model Management Service injected in the RMI server
[zanshin.controller       ] INFO: Repository Service injected in the RMI server
[zanshin.controller       ] INFO: Zanshin Server injected in this bundle
[zanshin.controller       ] INFO: Zanshin Controller Component has started its server.
[zanshin.controller       ] INFO: ServiceEvent REGISTERED
[zanshin.controller       ] INFO: Repository Service injected in the RMI Target System Controller Service
[zanshin.controller       ] INFO: Zanshin Server injected in the RMI Target System Controller Service
[zanshin.core             ] INFO: Target System Controller Service injected in this bundle
[zanshin.core             ] INFO: Repository Service injected in the activator
[zanshin.controller       ] INFO: BundleEvent STARTED
[zanshin.adaptation       ] INFO: Zanshin Adaptation Component starting...
[zanshin.adaptation       ] INFO: ServiceEvent REGISTERED
[zanshin.adaptation       ] INFO: BundleEvent STARTED
[zanshin.adaptation.qualia] INFO: Zanshin Adaptation Sub-component "Qualia" starting...
[zanshin.adaptation.qualia] INFO: ServiceEvent REGISTERED
[zanshin.core             ] INFO: Reconfiguration Service added to this bundle: qualia
[zanshin.adaptation.qualia] INFO: BundleEvent STARTED
[zanshin.monitoring       ] INFO: Zanshin Monitoring Component starting...
[zanshin.monitoring       ] INFO: ServiceEvent REGISTERED
[zanshin.monitoring       ] INFO: Monitoring thread started...
[zanshin.monitoring       ] INFO: Adaptation Service injected in the monitoring thread.
[zanshin.monitoring       ] INFO: Repository Service injected in the monitoring thread.
[zanshin.monitoring       ] INFO: Monitoring Service injected in this bundle
[zanshin.monitoring       ] INFO: BundleEvent STARTED
```

To exit _Zanshin_, click the _Console_ view, type `exit` and press Enter or click on the red square (stop) button to force Equinox to quit. To run _Zanshin_ again, just click the menu _Run -> Run History -> Zanshin_ (replace _Zanshin_ with whatever name you gave to the run configuration).


Running the Simulation Console
------------------------------

Once the server is running, you can execute also the simulation console, which loads the simulations configured in the `/zanshin-simulations/src/it/unitn/disi/zanshin/simulation/simulation.properties` file and allows you to execute them.

To run it, locate the class `it.unitn.disi.zanshin.simulation.Main` in the `zanshin-simulations` project, right-click on it and select _Run As -> Java Application_. This will run the simulations console also inside Eclipse, sharing the _Console_ view with _Zanshin_ (one of the buttons in this view switches from one running application to another). 

When ran, the Simulation Console should display the following messages (which may be intertwined with logging messages):

```
残心へようこそ (Welcome to Zanshin!)
Initializing simulations, please wait...
Done. If you need assistance, use the 'help' command.
```

Type `help` (and press Enter) to view the available commands and learn how to run simulations.


A better set-up for following the simulations
---------------------------------------------

Having _Zanshin_ and the Simulation Console dividing the same view of Eclipse can be confusing or annoying. The following explains how to divide them in three views: _Zanshin's_ log, Simulation Console and Simulation Console's log.

Separating the console from _Zanshin_ is easy: open a terminal (command prompt on Windows), navigate to the directory of the `zanshin-simulations` project (if you don't know where it is, right-click the project in Eclipse, ask for _Properties_ and look for the _Location_ information in the _Resource_ page) and use the following command:

`java -Djava.util.logging.config.file=logging.properties -cp lib/zanshin-remote.jar:bin/ it.unitn.disi.zanshin.simulation.Main`

(Windows users might have to separate the classpath using semicolons instead of colons: `lib/zanshin-remote.jar;bin/`)

The `-Djava.util.logging.config.file=logging.properties` option tells Java's logging framework to use the configurations supplied in this file, which is at the root of the `zanshin-simulations` project. This file instructs the logging framework to send logging information to a file called `zanshin0.log` in your system's temporary directory. The location of this directory changes from system to system. Check out [this blog post](http://rationalpi.wordpress.com/2007/01/26/javaiotmpdir-inconsitency/) for a simple way of finding out where the temporary directory is in your operating system.

Now Eclipse's console will show only _Zanshin_'s log (where you can see what happens in the adaptation framework), the terminal you opened will serve only to issue commands to the Simulations Console, without any logging message getting in the way. Finally, by monitoring the `zanshin0.log` file you can see what happens in the _managed system's_ side (or _target system_ as I call it in [my research](http://disi.unitn.it/~vitorsouza/academia/)). To monitor the log file in real time, use the `tail` utility in Linux/Mac or [Tail for Win32](http://tailforwin32.sourceforge.net) if you use the Microsoft OS:

`tail -f zanshin0.log`