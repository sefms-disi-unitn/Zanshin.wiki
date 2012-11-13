The _Zanshin_ framework works with two main inputs from the target system: its requirements model (representing the desired behavior of the system) and runtime logging information (representing the actual behavior of the system). The beginning of this tutorial focuses on the requirements model in its two forms: the meta-model (this part of the tutorial) and the model itself (the [next part](Creating a simulation, part 2. The model) of the tutorial).

Our objective here is to create simulations of a Meeting Scheduler adaptive system (our _target system_). After eliciting the requirements for such system and applying the _Zanshin_ approach for the design of adaptive systems, the result is the goal model shown in the figure below. For more details on this process, refer to [Vítor Souza's PhD thesis](http://eprints-phd.biblio.unitn.it/809/), section 2.1 and chapters 3 and 4.

![Requirements model of the Meeting Scheduler system after the Zanshin approach was applied.](https://raw.github.com/wiki/sefms-disi-unitn/Zanshin/images/meeting-scheduler-goal-model.png)

_Zanshin_ uses the [Eclipse Modeling Framework](http://eclipse.org/modeling/emf/) to represent requirements models. Therefore, the meta-model part of the requirements consists of an Ecore XML file that indicates which elements exist in the model and which base class they extend (`Goal`, `Task`, `QualityConstraint`, etc.), whereas the requirements model per se is an instantiation of this Ecore file, also written in XML, showing how goals are refined and what are the default values for some elements.

In what follows, we will guide you through the steps of creating a meta-model for your system, using the Meeting Scheduler as an example. [Later](Creating a simulation, part 2. The model), we will use this meta-model to create the requirements model.


Importing Zanshin's base models
-------------------------------

As mentioned before, other than listing the existing elements in the requirements model, the Ecore meta-model should also indicate the base class they extend: `Goal`, `Task`, etc. These base classes are defined in three separate base Ecore meta-models included in _Zanshin's_ `core` bundle, under the [`META-INF`](https://github.com/sefms-disi-unitn/Zanshin/tree/master/it.unitn.disi.zanshin.core/META-INF) directory: 

* `LTL.ecore`: created by [prof. William N. Robinson](http://robinson.gsu.edu/fac_db/displayuser.aspx?ref=name&firstname=William&lastname=Robinson) of Georgia State University, USA, in the context of the [EEAT project](http://eeat.cis.gsu.edu:8080), this model defines base classes for temporal reasoning. It is referred to by the `gore.ecore` model, but should not be referred directly by the target system's meta-model (so feel free to ignore this model exists for now);

* `gore.ecore`: defines classes for the basic elements of Goal-Oriented Requirements Engineering, namely, goals, softgoals, tasks, domain assumptions, quality constraints, etc. It should be referred to by the target system's meta-model in order to define the type of each model element;

* `eca.ecore`: defines classes for the Event-Condition-Action-based implementation of the adaptation service. It should be referred to by the target system's meta-model in order to define its _Awareness Requirements_, if the designer intends to use the ECA-based implementation (at the time of this writing, it is the only one available, so it should be used).

To refer to the classes defined in these base models, there are two options: manually or using Eclipse's tools for editing Ecore files. If you decide to do it manually, you just need to prepend each element of the base model with its namespace URI when referring to them. For instance, to define a new goal in the meta-model, you should use the following value for the `eSuperType` attribute: `http://disi.unitn.it/zanshin/1.0/gore#//Goal`.

A more user-friendly way, however, is to use Eclipse's Ecore editor, which is explained in the next section, below. However, in order to use it, Eclipse has to be made aware of _Zanshin's_ base meta-models. That is done by installing the framework's `core` bundle into Eclipse itself. This step has to be done only once for each Eclipse installation, so there's no need to repeat it if you've already used your current Eclipse install to follow this tutorial. If it's your first time, however, follow these steps:

1. It's assumed you've already downloaded _Zanshin_ into your workspace. If not, follow [these instructions](How to download Zanshin);
2. Right-click the project `it.unitn.disi.zanshin.core` and select _Export..._;
3. Select the option _Deployable plug-ins and fragments_ in the _Plug-in Development_ category and click _Next >_;
4. Finally, in the _Destination_ tab, select the option _Instal into host_ and click _Finish_. Eclipse should restart after the installation.


Creating the meta-model
-----------------------

We will create the meta-model directly in the `zanshin-simulations` project. Expanding that project's source folder, notice there is a [base package](https://github.com/sefms-disi-unitn/Zanshin/tree/master/zanshin-simulations/src/it/unitn/disi/zanshin/simulation/cases) `it.unitn.disi.zanshin.simulation.cases`, with sub-packages representing the simulations that were already implemented (e.g., `acad` sub-package, for the [A-CAD experiments](http://disi.unitn.it/~vitorsouza/academia/a-cad-experiment/)). Create a new sub-package for your own system --- in our case, the Meeting Scheduler: `it.unitn.disi.zanshin.simulation.cases.scheduler`.

Right-click the package you've just created and select the menu _New -> Other_. Expand the _Eclipse Modeling Framework_ category and select _Ecore Model_, following the wizard and giving it a proper name --- in our case: `scheduler.ecore`. In the last page of the wizard, keep `EPackage` as the model object. Once you finish the wizard, Eclipse should open your new Ecore file in the editor area using the Ecore editor.

Eclipse's Ecore editor consists of a tree-like structure of elements starting with the Ecore file itself and having an empty `EPackage` element as its only child. To add new elements to the model, right-click the `EPackage` element and use the _New Child_ menu. To fill in the attributes of each element of the model, you should select the element you want to edit and use Eclipse's _Properties_ view. If not visible in the workbench, click the menu _Window -> Show View -> Other..._ and select _Properties_ from the list. The figure below shows the Ecore editor and the _Properties_ view after filling in the basic information for the scheduler package, i.e., its name (`scheduler`), its namespace prefix (same as name) and its namespace URI (`http://disi.unitn.it/zanshin/1.0/scheduler`):

![Setting the basic information for the scheduler EPackage using Eclipse's Ecore editor.](https://raw.github.com/wiki/sefms-disi-unitn/Zanshin/images/ecore-editor-scheduler-package.png)


Adding the basic GORE elements
------------------------------

Having set the package's basic information, use the _New Child_ pop-up menu to create `EClass` children of your package. In our case, referring to the goal model shown at the beginning of this page, we should create elements to represent goals like _Schedule meeting_, _Collect timetables_, etc., tasks such as _Characterize meeting_, _Call participants_, etc. and so on. Their names, however, should not contain spaces, so we convert them to mnemonics, prepending a letter that indicates the type of element, i.e., `G_SchedMeet`, `G_CollectTime`, `T_CharactMeet`, `T_CallPartic`, etc. A complete list of goal elements and their corresponding Ecore classes can be seen in Table 3.2 (page 72) of [Vítor's thesis](http://eprints-phd.biblio.unitn.it/809/). It's also important that the meta-model contains a sub-class of the `GoalModel` class. This class will be the root of the requirements model in the [next step](Creating a simulation, part 2. The model) of the tutorial.

`EClass` elements are created empty, so follow the same procedure using the _Properties_ view to set their attributes. Important attributes are _Name_ and _ESuper Types_. The former is self-explanatory, while the latter contains the list of classes extended by the selected item. In our case, you should choose one of the base meta-classes from _Zanshin_. However, to be able to see them when you click the `...` button associated with the _ESuper Types_ property, you should load the appropriate meta-models into your Ecore. Follow these steps:

1. Right-click the root element of the Ecore editor and click the menu _Load Resource..._;
2. Click the button _Browser Registered Packages..._ to open the _Package Selection_ window;
3. Below the list, select the option _Runtime Version_;
4. Select packages `http://disi.unitn.it/zanshin/1.0/eca` and `http://disi.unitn.it/zanshin/1.0/gore` and click _OK_ until you end up back in the editor.

Now, when you click the `...` button to set the _ESuper Types_ property for an element of your meta-model you will see a dialog similar to the one shown in the image below. Choose the appropriate superclass (in the example, `G_SchedMeet` should extend `Goal`) and click _OK_.

![Choosing the base class for a goal of the Meeting Scheduler after base Zanshin models have been registered in the model.](https://raw.github.com/wiki/sefms-disi-unitn/Zanshin/images/ecore-editor-supertype-selection.png)

Continue these steps until you have the full meta-model (tip: you can copy & paste elements in the Ecore editor, which might be faster than using the _New Child_  pop-up menu). Obviously, you can also do it iteratively, adding just enough classes for you to implement one simulation and coming back to this step to add more when needed. Below you can see the full meta-model of the Meeting Scheduler in the Ecore editor and its XML source code. Notice, in the figure, the class `SchedulerGoalModel`, which extends `GoalModel` from the `gore` package. As previously mentioned, this class will be the root of the requirements model in the [next part](Creating a simulation, part 2. The model) of the tutorial.

![Setting the basic information for the scheduler EPackage using Eclipse's Ecore editor.](https://raw.github.com/wiki/sefms-disi-unitn/Zanshin/images/ecore-editor-scheduler-full-model.png)

```XML
<?xml version="1.0" encoding="UTF-8"?>
<ecore:EPackage xmi:version="2.0" xmlns:xmi="http://www.omg.org/XMI" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
    xmlns:ecore="http://www.eclipse.org/emf/2002/Ecore" name="scheduler" nsURI="http://disi.unitn.it/zanshin/1.0/scheduler"
    nsPrefix="scheduler">
  <eClassifiers xsi:type="ecore:EClass" name="SchedulerGoalModel" eSuperTypes="http://disi.unitn.it/zanshin/1.0/gore#//GoalModel"/>
  <eClassifiers xsi:type="ecore:EClass" name="G_SchedMeet" eSuperTypes="http://disi.unitn.it/zanshin/1.0/gore#//Goal"/>
  <eClassifiers xsi:type="ecore:EClass" name="T_CharactMeet" eSuperTypes="http://disi.unitn.it/zanshin/1.0/gore#//Task"/>
  <eClassifiers xsi:type="ecore:EClass" name="G_CollectTime" eSuperTypes="http://disi.unitn.it/zanshin/1.0/gore#//Goal"/>
  <eClassifiers xsi:type="ecore:EClass" name="T_CallPartic" eSuperTypes="http://disi.unitn.it/zanshin/1.0/gore#//Task"/>
  <eClassifiers xsi:type="ecore:EClass" name="T_EmailPartic" eSuperTypes="http://disi.unitn.it/zanshin/1.0/gore#//Task"/>
  <eClassifiers xsi:type="ecore:EClass" name="G_CollectAuto" eSuperTypes="http://disi.unitn.it/zanshin/1.0/gore#//Goal"/>
  <eClassifiers xsi:type="ecore:EClass" name="D_ParticUseCal" eSuperTypes="http://disi.unitn.it/zanshin/1.0/gore#//DomainAssumption"/>
  <eClassifiers xsi:type="ecore:EClass" name="T_CollectCal" eSuperTypes="http://disi.unitn.it/zanshin/1.0/gore#//Task"/>
  <eClassifiers xsi:type="ecore:EClass" name="G_FindRoom" eSuperTypes="http://disi.unitn.it/zanshin/1.0/gore#//Goal"/>
  <eClassifiers xsi:type="ecore:EClass" name="G_UseLocal" eSuperTypes="http://disi.unitn.it/zanshin/1.0/gore#//Goal"/>
  <eClassifiers xsi:type="ecore:EClass" name="G_FindLocal" eSuperTypes="http://disi.unitn.it/zanshin/1.0/gore#//Goal"/>
  <eClassifiers xsi:type="ecore:EClass" name="T_GetSuggest" eSuperTypes="http://disi.unitn.it/zanshin/1.0/gore#//Task"/>
  <eClassifiers xsi:type="ecore:EClass" name="T_ListAvail" eSuperTypes="http://disi.unitn.it/zanshin/1.0/gore#//Task"/>
  <eClassifiers xsi:type="ecore:EClass" name="D_LocalAvail" eSuperTypes="http://disi.unitn.it/zanshin/1.0/gore#//DomainAssumption"/>
  <eClassifiers xsi:type="ecore:EClass" name="G_BookRoom" eSuperTypes="http://disi.unitn.it/zanshin/1.0/gore#//Goal"/>
  <eClassifiers xsi:type="ecore:EClass" name="T_UseAvail" eSuperTypes="http://disi.unitn.it/zanshin/1.0/gore#//Task"/>
  <eClassifiers xsi:type="ecore:EClass" name="T_CancelLess" eSuperTypes="http://disi.unitn.it/zanshin/1.0/gore#//Task"/>
  <eClassifiers xsi:type="ecore:EClass" name="T_CallPartner" eSuperTypes="http://disi.unitn.it/zanshin/1.0/gore#//Task"/>
  <eClassifiers xsi:type="ecore:EClass" name="T_CallHotel" eSuperTypes="http://disi.unitn.it/zanshin/1.0/gore#//Task"/>
  <eClassifiers xsi:type="ecore:EClass" name="G_ChooseSched" eSuperTypes="http://disi.unitn.it/zanshin/1.0/gore#//Goal"/>
  <eClassifiers xsi:type="ecore:EClass" name="T_SchedManual" eSuperTypes="http://disi.unitn.it/zanshin/1.0/gore#//Task"/>
  <eClassifiers xsi:type="ecore:EClass" name="T_SchedSystem" eSuperTypes="http://disi.unitn.it/zanshin/1.0/gore#//Task"/>
  <eClassifiers xsi:type="ecore:EClass" name="G_ManageMeet" eSuperTypes="http://disi.unitn.it/zanshin/1.0/gore#//Goal"/>
  <eClassifiers xsi:type="ecore:EClass" name="T_CancelMeet" eSuperTypes="http://disi.unitn.it/zanshin/1.0/gore#//Task"/>
  <eClassifiers xsi:type="ecore:EClass" name="T_ConfirmOcc" eSuperTypes="http://disi.unitn.it/zanshin/1.0/gore#//Task"/>
  <eClassifiers xsi:type="ecore:EClass" name="S_LowCost" eSuperTypes="http://disi.unitn.it/zanshin/1.0/gore#//Softgoal"/>
  <eClassifiers xsi:type="ecore:EClass" name="Q_CostLess100" eSuperTypes="http://disi.unitn.it/zanshin/1.0/gore#//QualityConstraint"/>
  <eClassifiers xsi:type="ecore:EClass" name="S_GoodPartic" eSuperTypes="http://disi.unitn.it/zanshin/1.0/gore#//Softgoal"/>
  <eClassifiers xsi:type="ecore:EClass" name="Q_Min90pctPart" eSuperTypes="http://disi.unitn.it/zanshin/1.0/gore#//QualityConstraint"/>
  <eClassifiers xsi:type="ecore:EClass" name="S_FastSched" eSuperTypes="http://disi.unitn.it/zanshin/1.0/gore#//Softgoal"/>
  <eClassifiers xsi:type="ecore:EClass" name="Q_Sched1Day" eSuperTypes="http://disi.unitn.it/zanshin/1.0/gore#//QualityConstraint"/>
</ecore:EPackage>
```


Adding the elements responsible for adaptation
----------------------------------------------

Notice that in the previous section we have declared only the basic GORE elements of the model: goals, tasks, domain assumptions, softgoals and quality constraints. A model that results from applying the _Zanshin_ approach, such as the Meeting Scheduler model at the beginning of this page, contains also other elements necessary for runtime adaptation: 

* _Awareness Requirements_ ( _AwReqs_ ): define what should be monitored in order to trigger adaptation actions. In the Meeting Scheduler model, they are represented as circles pointing to the elements they refer to. The complete specification of _AwReqs_ for the Meeting Scheduler example can be seen in Table 4.3 (page 110) of [Vítor's thesis](http://eprints-phd.biblio.unitn.it/809/);

* _System parameters_ ( _Control Variables* and _Variation Points_ ): define parameters of the system that can be changed at runtime in order to try to improve the system's indicators, i.e., the success of the monitored _AwReqs_. _Control Variables_ are denoted in the model as diamonds connected to some GORE element, whereas _Variation Points_ are OR-refinements in the model with a _VP#_ label attached to them. A description of each of these _parameters_ can also be found in [Vítor's thesis](http://eprints-phd.biblio.unitn.it/809/): numeric parameters in Section 4.1.2 (page 94) and enumerated parameters in Section 4.1.3 (page 96);

* _Differential equations_: relate parameters to indicators, explaining how a change in a given parameter should affect a given indicator, in a qualitative way. They are not shown graphically in the Meeting Scheduler model. For a full specification, see Table 4.1 (page 100) of [Vítor's thesis](http://eprints-phd.biblio.unitn.it/809/);

* _Evolution Requirements_ ( _EvoReqs_ ): also not shown explicitly in the model, but listed in Table 4.3 alongside _AwReqs_, _EvoReqs_ specify precisely what to do in case of _AwReq_ failures. Such specification is done by means of adaptation strategies, one of which could be to use an adaptation algorithm based on the aforementioned differential equations. As explained in section 6.3 (page 133) of [Vítor's thesis](http://eprints-phd.biblio.unitn.it/809/), an ECA-based algorithm is responsible for applying the strategies, thus _applicability_ and _resolution conditions_ should also be specified.

As with the basic part of the model, all this information is also broken down in two parts: one of which is represented in the meta-model, the other in the instantiated model. More precisely, _AwReqs_ and _parameters_ should be listed in the meta-model, whereas _differential equations_, _adaptation strategies_ and other details on the relationship of these elements with other elements of the model will be added later, in the requirements model.

```XML
  <eClassifiers xsi:type="ecore:EClass" name="AR1" eSuperTypes="http://disi.unitn.it/zanshin/1.0/eca#//EcaAwReq"/>
  <eClassifiers xsi:type="ecore:EClass" name="AR2" eSuperTypes="http://disi.unitn.it/zanshin/1.0/eca#//EcaAwReq"/>
  <eClassifiers xsi:type="ecore:EClass" name="AR3" eSuperTypes="http://disi.unitn.it/zanshin/1.0/eca#//EcaAwReq"/>
  <eClassifiers xsi:type="ecore:EClass" name="AR4" eSuperTypes="http://disi.unitn.it/zanshin/1.0/eca#//EcaAwReq"/>
  <eClassifiers xsi:type="ecore:EClass" name="AR5" eSuperTypes="http://disi.unitn.it/zanshin/1.0/eca#//EcaAwReq"/>
  <eClassifiers xsi:type="ecore:EClass" name="AR6" eSuperTypes="http://disi.unitn.it/zanshin/1.0/eca#//EcaAwReq"/>
  <eClassifiers xsi:type="ecore:EClass" name="AR7" eSuperTypes="http://disi.unitn.it/zanshin/1.0/eca#//EcaAwReq"/>
  <eClassifiers xsi:type="ecore:EClass" name="AR8" eSuperTypes="http://disi.unitn.it/zanshin/1.0/eca#//EcaAwReq"/>
  <eClassifiers xsi:type="ecore:EClass" name="AR9" eSuperTypes="http://disi.unitn.it/zanshin/1.0/eca#//EcaAwReq"/>
  <eClassifiers xsi:type="ecore:EClass" name="AR10" eSuperTypes="http://disi.unitn.it/zanshin/1.0/eca#//EcaAwReq"/>
  <eClassifiers xsi:type="ecore:EClass" name="AR11" eSuperTypes="http://disi.unitn.it/zanshin/1.0/eca#//EcaAwReq"/>
  <eClassifiers xsi:type="ecore:EClass" name="AR12" eSuperTypes="http://disi.unitn.it/zanshin/1.0/eca#//EcaAwReq"/>
  <eClassifiers xsi:type="ecore:EClass" name="AR13" eSuperTypes="http://disi.unitn.it/zanshin/1.0/eca#//EcaAwReq"/>
  <eClassifiers xsi:type="ecore:EClass" name="AR14" eSuperTypes="http://disi.unitn.it/zanshin/1.0/eca#//EcaAwReq"/>
  <eClassifiers xsi:type="ecore:EClass" name="CV_FhM" eSuperTypes="http://disi.unitn.it/zanshin/1.0/gore#//Parameter"/>
  <eClassifiers xsi:type="ecore:EClass" name="CV_RfM" eSuperTypes="http://disi.unitn.it/zanshin/1.0/gore#//Parameter"/>
  <eClassifiers xsi:type="ecore:EClass" name="CV_MCA" eSuperTypes="http://disi.unitn.it/zanshin/1.0/gore#//Parameter"/>
  <eClassifiers xsi:type="ecore:EClass" name="CV_RF" eSuperTypes="http://disi.unitn.it/zanshin/1.0/gore#//Parameter"/>
  <eClassifiers xsi:type="ecore:EClass" name="CV_VPA" eSuperTypes="http://disi.unitn.it/zanshin/1.0/gore#//Parameter"/>
  <eClassifiers xsi:type="ecore:EClass" name="VP1" eSuperTypes="http://disi.unitn.it/zanshin/1.0/gore#//Parameter"/>
  <eClassifiers xsi:type="ecore:EClass" name="VP2" eSuperTypes="http://disi.unitn.it/zanshin/1.0/gore#//Parameter"/>
  <eClassifiers xsi:type="ecore:EClass" name="VP3" eSuperTypes="http://disi.unitn.it/zanshin/1.0/gore#//Parameter"/>
  <eClassifiers xsi:type="ecore:EClass" name="VP4" eSuperTypes="http://disi.unitn.it/zanshin/1.0/gore#//Parameter"/>
  <eClassifiers xsi:type="ecore:EClass" name="VP5" eSuperTypes="http://disi.unitn.it/zanshin/1.0/gore#//Parameter"/>
```

As before, one can choose to represent only the elements used in the simulations that will be build, coming back to this step of the process when needed. We chose to represent all elements in the meta-model, but in the next step, when details on these elements relations among themselves are specified, we will focus only in the simulations that will be actually built.


Next: [create a requirements model](Creating a simulation, part 2. The model)
