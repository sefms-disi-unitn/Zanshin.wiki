The _Zanshin_ framework works with two main inputs from the target system: its requirements model (representing the desired behavior of the system) and runtime logging information (representing the actual behavior of the system). The beginning of this tutorial focuses on the requirements model in its two forms: the meta-model (this part of the tutorial) and the model itself (the [next part](Creating a simulation, part 2. The model) of the tutorial).

Our objective here is to create simulations of a Meeting Scheduler adaptive system (our _target system_). After eliciting the requirements for such system and applying the _Zanshin_ approach for the design of adaptive systems, the result is the goal model shown in the figure below. For more details on this process, refer to [Vítor Souza's PhD thesis](http://eprints-phd.biblio.unitn.it/809/), section 2.1 and chapters 3 and 4.

![Requirements model of the Meeting Scheduler system after the Zanshin approach was applied.](https://raw.github.com/wiki/sefms-disi-unitn/Zanshin/images/meeting-scheduler-goal-model.png)

_Zanshin_ uses the [Eclipse Modeling Framework](http://eclipse.org/modeling/emf/) to represent requirements models. Therefore, the meta-model part of the requirements consists of an ECore XML file that indicates which elements exist in the model and which base class they extend (`Goal`, `Task`, `QualityConstraint`, etc.), whereas the requirements model per se is an instantiation of this ECore file, also written in XML, showing how goals are refined and what are the default values for some elements.

In what follows, we will guide you through the steps of creating a meta-model for your system, using the Meeting Scheduler as an example. [Later](Creating a simulation, part 2. The model), we will use this meta-model to create the requirements model.


Importing Zanshin's base models
-------------------------------

As mentioned before, other than listing the existing elements in the requirements model, the ECore meta-model should also indicate the base class they extend: `Goal`, `Task`, etc. These base classes are defined in three separate base ECore meta-models included in _Zanshin's_ `core` bundle, under the [`META-INF`](https://github.com/sefms-disi-unitn/Zanshin/tree/master/it.unitn.disi.zanshin.core/META-INF) directory: 

* `LTL.ecore`: created by [prof. William N. Robinson](http://robinson.gsu.edu/fac_db/displayuser.aspx?ref=name&firstname=William&lastname=Robinson) of Georgia State University, USA, in the context of the [EEAT project](http://eeat.cis.gsu.edu:8080), this model defines base classes for temporal reasoning. It is referred to by the `gore.ecore` model, but should not be referred directly by the target system's meta-model (so feel free to ignore this model exists for now);

* `gore.ecore`: defines classes for the basic elements of Goal-Oriented Requirements Engineering, namely, goals, softgoals, tasks, domain assumptions, quality constraints, etc. It should be referred to by the target system's meta-model in order to define the type of each model element;

* `eca.ecore`: defines classes for the Event-Condition-Action-based implementation of the adaptation service. It should be referred to by the target system's meta-model in order to define its _Awareness Requirements_, if the designer intends to use the ECA-based implementation (at the time of this writing, it is the only one available, so it should be used).

To refer to the classes defined in these base models, there are two options: manually or using Eclipse's tools for editing ECore files. If you decide to do it manually, you just need to prepend each element of the base model with its namespace URI when referring to them. For instance, to define a new goal in the meta-model, you should use the following value for the `eSuperType` attribute: `http://disi.unitn.it/zanshin/1.0/gore#//Goal`.

A more user-friendly way, however, is to use Eclipse's ECore editor, which is explained in the next section, below. However, in order to use it, Eclipse has to be made aware of _Zanshin's_ base meta-models. That is done by installing the framework's `core` bundle into Eclipse itself. This step has to be done only once for each Eclipse installation, so there's no need to repeat it if you've already used your current Eclipse install to follow this tutorial. If it's your first time, however, follow these steps:

1. It's assumed you've already downloaded _Zanshin_ into your workspace. If not, follow [these instructions](How to download Zanshin);
2. Right-click the project `it.unitn.disi.zanshin.core` and select _Export..._;
3. Select the option _Deployable plug-ins and fragments_ in the _Plug-in Development_ category and click _Next >_;
4. Finally, in the _Destination_ tab, select the option _Instal into host_ and click _Finish_. Eclipse should restart after the installation.


Creating the meta-model
-----------------------

We will create the meta-model directly in the `zanshin-simulations` project. Expanding that project's source folder, notice there is a [base package](https://github.com/sefms-disi-unitn/Zanshin/tree/master/zanshin-simulations/src/it/unitn/disi/zanshin/simulation/cases) `it.unitn.disi.zanshin.simulation.cases`, with sub-packages representing the simulations that were already implemented (e.g., `acad` sub-package, for the [A-CAD experiments](http://disi.unitn.it/~vitorsouza/academia/a-cad-experiment/)). Create a new sub-package for your own system --- in our case, the Meeting Scheduler: `it.unitn.disi.zanshin.simulation.cases.scheduler`.

Right-click the package you've just created and select the menu _New -> Other_. Expand the _Eclipse Modeling Framework_ category and select _Ecore Model_, following the wizard and giving it a proper name --- in our case: `scheduler.ecore`. In the last page of the wizard, keep `EPackage` as the model object. Once you finish the wizard, Eclipse should open your new ECore file in the editor area using the ECore editor.

Eclipse's ECore editor consists of a tree-like structure of elements starting with the ECore file itself and having an empty `EPackage` element as its only child. To add new elements to the model, right-click the `EPackage` element and use the _New Child_ menu. To fill in the attributes of each element of the model, you should select the element you want to edit and use Eclipse's _Properties_ view. If not visible in the workbench, click the menu _Window -> Show View -> Other..._ and select _Properties_ from the list. The figure below shows the ECore editor and the _Properties_ view after filling in the basic information for the scheduler package, i.e., its name (`scheduler`), its namespace prefix (same as name) and its namespace URI (`http://disi.unitn.it/zanshin/1.0/scheduler`):

![Setting the basic information for the scheduler EPackage using Eclipse's ECore editor.](https://raw.github.com/wiki/sefms-disi-unitn/Zanshin/images/ecore-editor-scheduler-package.png)

Having set the package's basic information, use the _New Child_ pop-up menu to create `EClass` children of your package. In our case, referring to the goal model shown at the beginning of this page, we should create elements to represent goals like _Schedule meeting_, _Collect timetables_, etc., tasks such as _Characterize meeting_, _Call participants_, etc. and so on. Their names, however, should not contain spaces, so we convert them to mnemonics, prepending a letter that indicates the type of element, i.e., `G_SchedMeet`, `G_CollectTime`, `T_CharactMeet`, `T_CallPartic`, etc. A complete list of goal elements and their corresponding ECore classes can be seen in Table 3.2 (page 72) of [Vítor's thesis](http://eprints-phd.biblio.unitn.it/809/).

`EClass` elements are created empty, so follow the same procedure using the _Properties_ view to set their attributes. Important attributes are _Name_ and _ESuper Types_. The former is self-explanatory, while the latter contains the list of classes extended by the selected item. In our case, you should choose one of the base meta-classes from _Zanshin_. However, to be able to see them when you click the `...` button associated with the _ESuper Types_ property, you should load the appropriate meta-models into your ECore. Follow these steps:

1. Right-click the root element of the ECore editor and click the menu _Load Resource..._;
2. Click the button _Browser Registered Packages..._ to open the _Package Selection_ window;
3. Below the list, select the option _Runtime Version_;
4. Select packages `http://disi.unitn.it/zanshin/1.0/eca` and `http://disi.unitn.it/zanshin/1.0/gore` and click _OK_ until you end up back in the editor.

Now, when you click the `...` button to set the _ESuper Types_ property for an element of your meta-model you will see a dialog similar to the one shown in the image below. Choose the appropriate superclass (in the example, `G_SchedMeet` should extend `Goal` and click _OK_.

![Choosing the base class for a goal of the Meeting Scheduler after base Zanshin models have been registered in the model.](https://raw.github.com/wiki/sefms-disi-unitn/Zanshin/images/ecore-editor-supertype-selection.png)

Continue these steps until you have the full meta-model (tip: you can copy & paste elements in the ECore editor, which might be faster than using the _New Child_  pop-up menu). Obviously, you can also do it iteratively, adding just enough classes for you to implement one simulation and coming back to this step to add more when needed. Below you can see the full meta-model of the Meeting Scheduler in the ECore editor and its XML source code.

![Setting the basic information for the scheduler EPackage using Eclipse's ECore editor.](https://raw.github.com/wiki/sefms-disi-unitn/Zanshin/images/ecore-editor-scheduler-full-model.png)

```XML
<?xml version="1.0" encoding="UTF-8"?>
<ecore:EPackage xmi:version="2.0" xmlns:xmi="http://www.omg.org/XMI" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
    xmlns:ecore="http://www.eclipse.org/emf/2002/Ecore" name="scheduler" nsURI="http://disi.unitn.it/zanshin/1.0/scheduler"
    nsPrefix="scheduler">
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

Next: [create a requirements model](Creating a simulation, part 2. The model)
