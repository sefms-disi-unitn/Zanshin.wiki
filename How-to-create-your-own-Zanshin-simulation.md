Creating a _Zanshin_ simulation is the first step in showing how the framework works in practice, with real systems. A simulation sends logging information to _Zanshin_ and receives the adaptation instructions in return, but it does not implement the real monitoring and adaptation, that would require application-specific control logic (which, depending on the target system, could be really complex). 

On the other hand, by creating a simulation you actually perform some of the tasks you would have to do anyways if you applied _Zanshin_ directly onto a real system. You do need to provide to the framework a meta-model of your system's requirements (indicating what elements exist in its goal model) and the actual model of the system's requirements (which, based on the meta-model, indicates how the elements relate to one another).

In this tutorial, we go through the steps of creating a simulation in _Zanshin_. We divide this process in 6 parts:

1. [Create a requirements meta-model for your system](Creating a simulation, part 1. The meta model)
2. [Create a requirements model](Creating a simulation, part 2. The model)
3. [Create and run a simple Simulation class](Creating a simulation, part 3. A simple Simulation class)
4. [Implement proper initialization of your simulation](Creating a simulation, part 4. Simulation initialization)
5. [Simulate the monitoring part](Creating a simulation, part 5. Simulate monitoring)
6. [Simulate the adaptation part](Creating a simulation, part 6. Simulate adaptation)


For our example, we will use as target system a Meeting Scheduler application, a classic example in research papers on Requirements Engineering and one that has been used in many publications about the _Zanshin_ approach. The interested reader could refer to the following publications for more details:

* Souza, V.E.S. [Requirements-based Software System Adaptation](http://eprints-phd.biblio.unitn.it/809/). PhD thesis, University of Trento, Italy, 2012 (in particular section 2.1);
* Souza, V.E.S.; Lapouchnian, A.; Angelopoulos, K.; Mylopoulos, J. [Requirements-driven software evolution](http://dx.doi.org/10.1007/s00450-012-0232-2). In: Computer Science – Research and Development, Springer, 2012;
* Souza, V.E.S.; Lapouchnian, A.; Mylopoulos, J. [System Identification for Adaptive Software Systems: A Requirements Engineering Perspective](http://dx.doi.org/10.1007/978-3-642-24606-7_26). In: 30th International Conference on Conceptual Modeling (ER’11), Brussels, Belgium. November, 2011.


*Important note to _Zanshin_ developers:* when following this tutorial to make your own simulations, if you plan on committing them to the repository (and you should), make sure you are using the *develop* branch. On Eclipse, right-click any of the _Zanshin_ projects and select the menu _Team -> Switch To -> develop_ (if _develop_ is grayed out, it means you're already on that branch).
