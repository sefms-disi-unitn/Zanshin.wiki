In the [first part](Creating a simulation, part 1. The meta model) of this tutorial, we created a meta-model file using the Eclipse Modeling Framework, thus we have represented it as an Ecore file. This file is based on meta-models provided by _Zanshin_, which represent the basic elements of GORE and of the ECA-based adaptation algorithm. 

The meta-model declares classes that represent elements of the Meeting Scheduler model, shown once again in the figure below: goals, tasks, domain assumptions, softgoals, quality constraints, Awareness Requirements ( _AwReqs_ ) and system parameters.

![Requirements model of the Meeting Scheduler system after the Zanshin approach was applied.](https://raw.github.com/wiki/sefms-disi-unitn/Zanshin/images/meeting-scheduler-goal-model.png)

However, the meta-model does not indicate the relation between these elements. Information such as which is the root goal of the model, how is it decomposed, how are softgoals refined, which requirements are targeted by which _AwReq_, among others have not yet been represented.

The base meta-models of _Zanshin_ already include the necessary attributes for this information to be represented once the meta-model is instantiated into an actual requirements model. In this part of the tutorial, we will show how to perform this instantiation using the tools provided by Eclipse. If you prefer doing things "by hand", you may want to skip to the end of this page.


Generating a customized editor for your system's model
------------------------------------------------------

In the [previous step](Creating a simulation, part 1. The meta model) of this tutorial, we have seen that Eclipse provides an Ecore editor that allows you to edit your meta-models using a tree-like dynamic structure and the IDE's _Properties_ view. Once you have a meta-model, though, you can also ask Eclipse to generate a customized editor for models that comply to your meta-model. Such editors are similar to the Ecore editor, displaying your model's structure in a tree-like fashion and allowing you to edit it.

To do this, you have to create a new project for model generation, have Eclipse automatically generate plug-ins that provide an editor for your models and finally tell it to run another instance of itself with these plug-ins included. Being a somewhat complicated process, we have divided the instructions in parts:

**(I) Creating the EMF project:**

1. Click the menu _File -> New -> Project_ and select _EMF Project_ from the _Eclipse Modeling Framework_ category. In the next step of the wizard, give any name you'd like to your project (e.g., `SchedulerEMF`);

2. At the _Select a Model Importer_ step of the wizard, select _Ecore model_ and, in the next step ( _Ecore Import_ ), click the _Browse Workspace_ button, choosing the Ecore file you have created for you system. The figure below shows the meta-model of the Meeting Scheduler being chosen from inside the `zansin-simulations` project;

3. At the last page ( _Package Selection_ ), make sure the package related to your system is checked and click _Finish_;

> At this point, you might get an error from Eclipse getting "resource not found" (404) errors. I think it might be trying to connect to the URIs specified as namespace of the Ecore packages, but they don't exist. If this happens, you can click _OK_, then _Cancel_ the wizard, but the project should have been created and you should find it in your workspace.

![Creating an EMF project based on the meta-model of the Meeting Scheduler system.](https://raw.github.com/wiki/sefms-disi-unitn/Zanshin/images/emf-project-select-ecore.png)


**(II) Generating the editor plug-ins:**

1. Open the generator model file (the one with the `.genmodel` extension) that is inside the `model` folder in the newly created project;

2. Expand the root element of the generator model and set the base package of each `EPackage` included in the model. Use `org.eeat.model` for the _LTL_ package and `it.unitn.disi.zanshin.model` for the _Gore_ and _Eca_ packages. You can use whatever package name you want for your own system (it will define the package in which classes will be generated in the next step). If you don't know what to use, use the same as the _Gore_ and _Eca_ packages;

3. Right-click the root element of the generator and choose the menu _Generate All_. Wait for Eclipse to finish the process and notice three new projects in your workspace, having the same name as your original EMF project, but with suffixes `.edit`, `.editor` and `.tests`. The `src` folder of your original EMF project should also now contain the generated classes;

4. Right-click the project with the `.editor` suffix (`SchedulerEMF.editor` in this example) and select the menu _Run As -> Eclipse Application_. Wait for Eclipse to launch a new instance of itself. This new instance will contain a customized editor for your models, based on the supplied meta-model;

> At this point there is a problem. Although it looks like Eclipse launched the editor properly, there is a conflict between the meta-models included in the EMF project and the original ones included in _Zanshin's_ `core` bundle. Moreover, since we have included the `core` bundle in Eclipse itself in the [first part](Creating a simulation, part 1. The meta model) of the tutorial, Eclipse loads it, together with its dependencies, and attempts to put _Zanshin_ in operations, which at this point doesn't work. The solution is to customize the launch configuration, removing _Zanshin_ from it, which will be done next.


**(III) Fixing the editor's launch configuration:**

1. Click on the menu _Run -> Run Configurations_;

2. At the left-hand side of the dialog, locate the item named _Eclipse Application_, under a category with the same name. Click on it to select it;

3. At the right-hand side of the dialog, switch the the _Plug-ins_ tab and change the value of the _Launch with_ drop-down menu to _plug-ins selected below only_;

4. In the list of plug-ins that shows up below, make sure all plug-ins from _Target platform_ are checked and that **only** plug-ins related to the EMF project (in our case, `SchedulerEMF`, `SchedulerEMF.edit`, `SchedulerEMF.editor`, `SchedulerEMF.tests`) are checked under _Workspace_. If any _Zanshin_ bundle is checked, uncheck them;

5. Click _Apply_, then _Run_. The new Eclipse instance with the customized editor should now run without problems.


**(IV) Create the model in the customized editor:**

1. In the new instance, create a new generic project by clicking the menu _File -> New -> Project..._ and selecting the _Project_ item inside the _General_ category. Follow the wizard and give your generic project any name you want (e.g., `SchedulerModel`). Notice (and memorize) the location of this Eclipse instance's workspace. It should be something like `<your-original-workspace/runtime-EclipseApplication`. After you're done editing your model, you should copy it from your generic project inside this instance's workspace into the `zanshin-simulations` project in the original Eclipse's workspace;

2. Right-click your new project and choose _New -> Other..._. Expand the _Example EMF Model Creation Wizards_ to find different types of models inside: _Eca Model_, _Gore Model_, _LTL Model_ and your system's model. In the case of the Meeting Scheduler, there's a _Scheduler Model_ option there. Choose the option related to your system and click _Next >_;

3. In the next page of the wizard, give your model a name, preserving the original extension, which relates to your target system (in our example, this extension is `.scheduler`). By default, we name the models in our simulations `model` (so, again, in our example, we have `model.scheduler`). Click _Next >_;

4. In the _Model Object_ field, select the item _Goal Model_. This item represents the class in your meta-model that extends the `GoalModel` class in the `gore` package (no matter the name you gave to it, the _Model Object_ field will display _Goal Model_). Click _Finish_.

The image below shows the new Eclipse instance with a customized editor for requirement models of the Meeting Scheduler. The current model in the editor area, as you can see, is empty. Its source code is displayed next, showing that its root element is a `SchedulerGoalModel`, defined in the Meeting Scheduler's meta-model.

![Customized model editor for the Meeting Scheduler with an empty model.](https://raw.github.com/wiki/sefms-disi-unitn/Zanshin/images/custom-model-editor-scheduler.png)

```XML
<?xml version="1.0" encoding="UTF-8"?>
<scheduler:SchedulerGoalModel xmi:version="2.0" xmlns:xmi="http://www.omg.org/XMI" xmlns:scheduler="http://disi.unitn.it/zanshin/1.0/scheduler"/>
```


Defining the goal graph:
------------------------

The first step in creating a requirements model is representing the goal graph, i.e., the root goal and its refinements towards leaf-level tasks. For the Meeting Scheduler, the root goal is _Schedule meetings_, which was represented in the meta-model as the class `G_SchedMeet`. To set it as the root goal of the model we've just created, right-click the _Goal Model_ element and choose the menu _New Child -> GSched Meet_ (in your case, replace _GSched Meet_ with the class that corresponds to your root goal). The figure below shows this selection.

![Adding the root goal to the Meeting Scheduler's model using the customized model editor.](https://raw.github.com/wiki/sefms-disi-unitn/Zanshin/images/custom-model-editor-scheduler-rootgoal.png)

Refining goals follows the same process of right-clicking the element and choosing the appropriate child from the _New Child_ menu. This menu will show not only your system's specific elements (defined in the meta-model that you created) but also _Zanshin_ generic elements (defined in the base meta-models). However, you should not use the base elements, only your own.

Goals are by default AND-refined. The refinement type is shown in the customized editor next to the goal's name and can be changed by selecting the goal, going to Eclipse's _Properties_ view (if not showing, use the _Windows -> Show View_ menu) and changing the value of the _Refinement Type_ property. The figure below shows the change being made for the _Collect timetables_ goal of the Meeting Scheduler.

![Changing the refinement type of a goal from AND to OR in the customized model editor for the Meeting Scheduler.](https://raw.github.com/wiki/sefms-disi-unitn/Zanshin/images/custom-model-editor-scheduler-refinement.png)

Continue adding children and changing the refinement type until you have your system's basic goal tree. The figure below shows the result for the Meeting Scheduler and its source code can be seen below the figure. Next, we complete the base model with softgoals and quality constraints.

![Changing the refinement type of a goal from AND to OR in the customized model editor for the Meeting Scheduler.](https://raw.github.com/wiki/sefms-disi-unitn/Zanshin/images/custom-model-editor-scheduler-basegoaltree.png)

```XML
<?xml version="1.0" encoding="UTF-8"?>
<scheduler:SchedulerGoalModel xmi:version="2.0" xmlns:xmi="http://www.omg.org/XMI" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:scheduler="http://disi.unitn.it/zanshin/1.0/scheduler">
  <rootGoal xsi:type="scheduler:G_SchedMeet">
    <children xsi:type="scheduler:T_CharactMeet"/>
    <children xsi:type="scheduler:G_CollectTime" refinementType="or">
      <children xsi:type="scheduler:T_CallPartic"/>
      <children xsi:type="scheduler:T_EmailPartic"/>
      <children xsi:type="scheduler:G_CollectAuto">
        <children xsi:type="scheduler:D_ParticUseCal"/>
        <children xsi:type="scheduler:T_CollectCal"/>
      </children>
    </children>
    <children xsi:type="scheduler:G_FindRoom" refinementType="or">
      <children xsi:type="scheduler:G_UseLocal">
        <children xsi:type="scheduler:G_FindLocal" refinementType="or">
          <children xsi:type="scheduler:T_GetSuggest"/>
          <children xsi:type="scheduler:T_ListAvail"/>
        </children>
        <children xsi:type="scheduler:D_LocalAvail"/>
        <children xsi:type="scheduler:G_BookRoom" refinementType="or">
          <children xsi:type="scheduler:T_UseAvail"/>
          <children xsi:type="scheduler:T_CancelLess"/>
        </children>
      </children>
      <children xsi:type="scheduler:T_CallPartner"/>
      <children xsi:type="scheduler:T_CallHotel"/>
    </children>
    <children xsi:type="scheduler:G_ChooseSched" refinementType="or">
      <children xsi:type="scheduler:T_SchedManual"/>
      <children xsi:type="scheduler:T_SchedSystem"/>
    </children>
    <children xsi:type="scheduler:G_ManageMeet" refinementType="or">
      <children xsi:type="scheduler:T_CancelMeet"/>
      <children xsi:type="scheduler:T_CancelMeet"/>
    </children>
  </rootGoal>
</scheduler:SchedulerGoalModel>
```



Next: [create and run a simple Simulation class](Creating a simulation, part 3. A simple Simulation class)