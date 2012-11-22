As of version 0.93, the _Zanshin_ repository includes not only a few [simulations](How to run Zanshin simulations) that demonstrate how the framework responds to logging of failures but it also contains a real application managed by _Zanshin_: an Automated Teller Machine (ATM), in project `zanshin-managed-atm`.

This project, however, doesn't contain the code for a real ATM machine (and, quite frankly, it would have been too much to expect that from a research group and industrial partners won't go so far as to share their production-level code with academia). It contains a simulated ATM, with a graphical user interface (written in [Java AWT](http://en.wikipedia.org/wiki/Abstract_Window_Toolkit)), replacing actions such as card insertion or money withdrawal with animations and substituting card readers and [currency counters](http://en.wikipedia.org/wiki/Currency-counting_machine) with plain text input.

The base code for the ATM was developed by prof. Russell C. Bjork of Gordon College, USA was developed to serve as educational material for Software Engineering courses. At the [ATM Simulation webpage](http://www.math-cs.gordon.edu/courses/cs211/ATMExample/), you can find not only the [Java source code](http://www.cs.gordon.edu/local/courses/cs211/atmexample.tar) for the simulated ATM but also documents related to the requirements elicitation and analysis, logical design, detailed design, testing and maintenance. Please notice that all the material is protected by copyright, with permission for non-commercial reproduction for educational use only.

The `zanshin-managed-atm` project builds on the base code of the ATM, modifying existing classes slightly (we have tried to keep such modifications to a minimum, a `<Zanshin Modification>` comment was added whenever the original code was modified) and adding a new, `zanshin` package with the code that is needed to integrate the existing system with the _Zanshin_ framework and run a few adaptation scenarios. In the following sections, we describe how to run these scenarios and see the _Zanshin_ framework in action.


Preparing the environment
-------------------------

If you haven't done so already, follow the instructions at the [[How to download Zanshin]] wiki page, paying close attention to the detail of installing the **AspectJ Development Tools** plug-in, because aspects do most of the instrumentation that was needed in order to avoid making so many changes to the original code.

Moreover, remember that for each scenario described below, the _Zanshin_ framework must be running for the ATM system to work. The page [[How to run Zanshin simulations]] describes how to execute the framework in order to run the simulations, so follow the instructions from the **Running the Zanshin Server** section at that page.

Finally, as described [here](Limitations of the current version), the framework has a series of limitations that we're still working on. Therefore, running several scenarios or repeating the same scenario several times on top of the same execution of the framework might not work. If that happens, close _Zanshin_ and start it over before running the next ATM scenario.


Scenario 01: Printer Malfunction
--------------------------------

Work in progress...

