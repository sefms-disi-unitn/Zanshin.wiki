As of version 0.93, the _Zanshin_ repository includes not only a few [simulations](How to run Zanshin simulations) that demonstrate how the framework responds to logging of failures but it also contains a real application managed by _Zanshin_: an Automated Teller Machine (ATM), in project `zanshin-managed-atm`.

This project, however, doesn't contain the code for a real ATM machine (and, quite frankly, it would have been too much to expect that from a research group and industrial partners won't go so far as to share their production-level code with academia). It contains a simulated ATM, with a graphical user interface (written in [Java AWT](http://en.wikipedia.org/wiki/Abstract_Window_Toolkit)), replacing actions such as card insertion or money withdrawal with animations and substituting card readers and [currency counters](http://en.wikipedia.org/wiki/Currency-counting_machine) with plain text input.

The base code for the ATM was developed by prof. Russell C. Bjork of Gordon College, USA was developed to serve as educational material for Software Engineering courses. At the [ATM Simulation webpage](http://www.math-cs.gordon.edu/courses/cs211/ATMExample/), you can find not only the [Java source code](http://www.cs.gordon.edu/local/courses/cs211/atmexample.tar) for the simulated ATM but also documents related to the requirements elicitation and analysis, logical design, detailed design, testing and maintenance. Please notice that all the material is protected by copyright, with permission for non-commercial reproduction for educational use only.

The `zanshin-managed-atm` project builds on the base code of the ATM, modifying existing classes slightly (we have tried to keep such modifications to a minimum, a `<Zanshin Modification>` comment was added whenever the original code was modified) and adding a new, `zanshin` package with the code that is needed to integrate the existing system with the _Zanshin_ framework and run a few adaptation scenarios. In the following sections, we describe how to run these scenarios and see the _Zanshin_ framework in action.


Preparing the environment
-------------------------

If you haven't done so already, follow the instructions at the [[How to download Zanshin]] wiki page, paying close attention to the detail of installing the **AspectJ Development Tools** plug-in, because aspects do most of the instrumentation that was needed in order to avoid making so many changes to the original code.

Moreover, remember that for each scenario described below, the _Zanshin_ framework must be running for the ATM system to work. The page [[How to run Zanshin simulations]] describes how to execute the framework in order to run the simulations, so follow the instructions from the **Running the Zanshin Server** section at that page.

Finally, as described [here](Limitations of the current version), the framework has a series of limitations that we're still working on. Therefore, running several scenarios or repeating the same scenario several times on top of the same execution of the framework might not work. If that happens, close _Zanshin_ and start it over before running the next ATM scenario.


ATM Simulation model
-------------------------

The ATM Simulation requirements model is built as a goal-oriented requirements model, in terms of `goals`, `task`, `softgoals`, `quality constraints`(QCs) and `domain assumptions`(DAs). The main goal of the system is `Provide ATM`, which is AND-decomposed 
in **g2** `Operator Start ATM`, **g4** `Serve Customer` and **g25** `Operator Shutdown ATM`. All of the sub-goals have to be executed in order for the main goal to be fulfilled. And further on with the other goal decomposition, softgoals contribution and domain assumptions association. The requirements model has been enriched with the **AwReqs** and the **parameters** identified during the System Identification process (see the paper [System Identification for Adaptive Software Systems: A Requirements Engineering Perspective](http://link.springer.com/chapter/10.1007%2F978-3-642-24606-7_26?LI=true)). Also AwReqs and goal-model parameters are introduced by extending respectively `EcaAwReqs` and `Parameter` class.
 
![ATM simulation GORE-model+AwReqs.](https://raw.github.com/wiki/sefms-disi-unitn/Zanshin/images/ATMsim - AwReqs.png)

As mentioned in the previous sections, the farmework exploits two main inputs, the ATM simulation _meta-model_ and the ATM Simulation _model_.
In the meta-model requirements part an XML Ecore file shows the elements of the model and the base class that each element extends. 

```xml
<?xml version="1.0" encoding="UTF-8"?>
<ecore:EPackage xmi:version="2.0"
    xmlns:xmi="http://www.omg.org/XMI" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
    xmlns:ecore="http://www.eclipse.org/emf/2002/Ecore" name="atm"
    nsURI="http://disi.unitn.it/zanshin/1.0/atm" nsPrefix="atm">
  <eClassifiers xsi:type="ecore:EClass" name="AtmGoalModel" eSuperTypes="http://disi.unitn.it/zanshin/1.0/gore#//GoalModel"/>
  <eClassifiers xsi:type="ecore:EClass" name="GProvideATM" eSuperTypes="http://disi.unitn.it/zanshin/1.0/gore#//Goal"/>
  <eClassifiers xsi:type="ecore:EClass" name="GOperStartATM" eSuperTypes="http://disi.unitn.it/zanshin/1.0/gore#//Goal"/>
  <eClassifiers xsi:type="ecore:EClass" name="GDetectCashAm" eSuperTypes="http://disi.unitn.it/zanshin/1.0/gore#//Goal"/>
  <eClassifiers xsi:type="ecore:EClass" name="GServeCust" eSuperTypes="http://disi.unitn.it/zanshin/1.0/gore#//Goal"/>
  <eClassifiers xsi:type="ecore:EClass" name="GAuthentCust" eSuperTypes="http://disi.unitn.it/zanshin/1.0/gore#//Goal"/>
  <eClassifiers xsi:type="ecore:EClass" name="GGetCardInfo" eSuperTypes="http://disi.unitn.it/zanshin/1.0/gore#//Goal"/>
  <eClassifiers xsi:type="ecore:EClass" name="GAuthentWPin" eSuperTypes="http://disi.unitn.it/zanshin/1.0/gore#//Goal"/>
  <eClassifiers xsi:type="ecore:EClass" name="GGetCardNumber" eSuperTypes="http://disi.unitn.it/zanshin/1.0/gore#//Goal"/>
  <eClassifiers xsi:type="ecore:EClass" name="GGetPin" eSuperTypes="http://disi.unitn.it/zanshin/1.0/gore#//Goal"/>
  <eClassifiers xsi:type="ecore:EClass" name="GCustEntCardN" eSuperTypes="http://disi.unitn.it/zanshin/1.0/gore#//Goal"/>
  <eClassifiers xsi:type="ecore:EClass" name="GConductSess" eSuperTypes="http://disi.unitn.it/zanshin/1.0/gore#//Goal"/>
  <eClassifiers xsi:type="ecore:EClass" name="GConductTrans" eSuperTypes="http://disi.unitn.it/zanshin/1.0/gore#//Goal"/>
  <eClassifiers xsi:type="ecore:EClass" name="GOperShutAtm" eSuperTypes="http://disi.unitn.it/zanshin/1.0/gore#//Goal"/>
  <eClassifiers xsi:type="ecore:EClass" name="GPrintRec" eSuperTypes="http://disi.unitn.it/zanshin/1.0/gore#//Goal"/>
  <eClassifiers xsi:type="ecore:EClass" name="GPerfTrans" eSuperTypes="http://disi.unitn.it/zanshin/1.0/gore#//Goal"/>
  <eClassifiers xsi:type="ecore:EClass" name="GWithdraw" eSuperTypes="http://disi.unitn.it/zanshin/1.0/gore#//Goal"/>
  <eClassifiers xsi:type="ecore:EClass" name="GDeposit" eSuperTypes="http://disi.unitn.it/zanshin/1.0/gore#//Goal"/>
  <eClassifiers xsi:type="ecore:EClass" name="GTransfer" eSuperTypes="http://disi.unitn.it/zanshin/1.0/gore#//Goal"/>
  <eClassifiers xsi:type="ecore:EClass" name="GInquiry" eSuperTypes="http://disi.unitn.it/zanshin/1.0/gore#//Goal"/>
  <eClassifiers xsi:type="ecore:EClass" name="GGetCustWithdSpecs" eSuperTypes="http://disi.unitn.it/zanshin/1.0/gore#//Goal"/>
  <eClassifiers xsi:type="ecore:EClass" name="GProcWithdaw" eSuperTypes="http://disi.unitn.it/zanshin/1.0/gore#//Goal"/>
  <eClassifiers xsi:type="ecore:EClass" name="GDispCash" eSuperTypes="http://disi.unitn.it/zanshin/1.0/gore#//Goal"/>
  <eClassifiers xsi:type="ecore:EClass" name="GGetCustDepSpecs" eSuperTypes="http://disi.unitn.it/zanshin/1.0/gore#//Goal"/>
  <eClassifiers xsi:type="ecore:EClass" name="GProcDep" eSuperTypes="http://disi.unitn.it/zanshin/1.0/gore#//Goal"/>
  <eClassifiers xsi:type="ecore:EClass" name="GGetCustTransSpecs" eSuperTypes="http://disi.unitn.it/zanshin/1.0/gore#//Goal"/>
  <eClassifiers xsi:type="ecore:EClass" name="TTurnOnATM" eSuperTypes="http://disi.unitn.it/zanshin/1.0/gore#//Task"/>
  <eClassifiers xsi:type="ecore:EClass" name="TSetUpConnect" eSuperTypes="http://disi.unitn.it/zanshin/1.0/gore#//Task"/>
  <eClassifiers xsi:type="ecore:EClass" name="TMakeATMAvail" eSuperTypes="http://disi.unitn.it/zanshin/1.0/gore#//Task"/>
  <eClassifiers xsi:type="ecore:EClass" name="TUseCashSens" eSuperTypes="http://disi.unitn.it/zanshin/1.0/gore#//Task"/>
  <eClassifiers xsi:type="ecore:EClass" name="TUseOperEntry" eSuperTypes="http://disi.unitn.it/zanshin/1.0/gore#//Task"/>
  <eClassifiers xsi:type="ecore:EClass" name="TCheckValidCard" eSuperTypes="http://disi.unitn.it/zanshin/1.0/gore#//Task"/>
  <eClassifiers xsi:type="ecore:EClass" name="TValidatePin" eSuperTypes="http://disi.unitn.it/zanshin/1.0/gore#//Task"/>
  <eClassifiers xsi:type="ecore:EClass" name="TCustInsCard" eSuperTypes="http://disi.unitn.it/zanshin/1.0/gore#//Task"/>
  <eClassifiers xsi:type="ecore:EClass" name="TEnterPinFromK" eSuperTypes="http://disi.unitn.it/zanshin/1.0/gore#//Task"/>
  <eClassifiers xsi:type="ecore:EClass" name="TEnterPinFrom2K" eSuperTypes="http://disi.unitn.it/zanshin/1.0/gore#//Task"/>
  <eClassifiers xsi:type="ecore:EClass" name="TEnterCNUmFromK" eSuperTypes="http://disi.unitn.it/zanshin/1.0/gore#//Task"/>
  <eClassifiers xsi:type="ecore:EClass" name="TEnterCNUmFrom2K" eSuperTypes="http://disi.unitn.it/zanshin/1.0/gore#//Task"/>
  <eClassifiers xsi:type="ecore:EClass" name="TMakeATMUnavail" eSuperTypes="http://disi.unitn.it/zanshin/1.0/gore#//Task"/>
  <eClassifiers xsi:type="ecore:EClass" name="TCloseConnect" eSuperTypes="http://disi.unitn.it/zanshin/1.0/gore#//Task"/>
  <eClassifiers xsi:type="ecore:EClass" name="TTurnOffATM" eSuperTypes="http://disi.unitn.it/zanshin/1.0/gore#//Task"/>
  <eClassifiers xsi:type="ecore:EClass" name="TSelectTrans" eSuperTypes="http://disi.unitn.it/zanshin/1.0/gore#//Task"/>
  <eClassifiers xsi:type="ecore:EClass" name="TEjectCard" eSuperTypes="http://disi.unitn.it/zanshin/1.0/gore#//Task"/>
  <eClassifiers xsi:type="ecore:EClass" name="TPrintReceipt" eSuperTypes="http://disi.unitn.it/zanshin/1.0/gore#//Task"/>
  <eClassifiers xsi:type="ecore:EClass" name="TDisplay" eSuperTypes="http://disi.unitn.it/zanshin/1.0/gore#//Task"/>
  <eClassifiers xsi:type="ecore:EClass" name="TGetWithdrAcc" eSuperTypes="http://disi.unitn.it/zanshin/1.0/gore#//Task"/>
  <eClassifiers xsi:type="ecore:EClass" name="TGetWithdrAmm" eSuperTypes="http://disi.unitn.it/zanshin/1.0/gore#//Task"/>
  <eClassifiers xsi:type="ecore:EClass" name="TCheckAtmFunds" eSuperTypes="http://disi.unitn.it/zanshin/1.0/gore#//Task"/>
  <eClassifiers xsi:type="ecore:EClass" name="TPerfWithdTrans" eSuperTypes="http://disi.unitn.it/zanshin/1.0/gore#//Task"/>
  <eClassifiers xsi:type="ecore:EClass" name="TSuccDispCAsh" eSuperTypes="http://disi.unitn.it/zanshin/1.0/gore#//Task"/>
  <eClassifiers xsi:type="ecore:EClass" name="TPrintCompTok" eSuperTypes="http://disi.unitn.it/zanshin/1.0/gore#//Task"/>
  <eClassifiers xsi:type="ecore:EClass" name="TGetDepAcc" eSuperTypes="http://disi.unitn.it/zanshin/1.0/gore#//Task"/>
  <eClassifiers xsi:type="ecore:EClass" name="TGetDepAmm" eSuperTypes="http://disi.unitn.it/zanshin/1.0/gore#//Task"/>
  <eClassifiers xsi:type="ecore:EClass" name="TCheckAccExist" eSuperTypes="http://disi.unitn.it/zanshin/1.0/gore#//Task"/>
  <eClassifiers xsi:type="ecore:EClass" name="TAcceptEnv" eSuperTypes="http://disi.unitn.it/zanshin/1.0/gore#//Task"/>
  <eClassifiers xsi:type="ecore:EClass" name="TPerfDepTrans" eSuperTypes="http://disi.unitn.it/zanshin/1.0/gore#//Task"/>
  <eClassifiers xsi:type="ecore:EClass" name="TGetFromAcc" eSuperTypes="http://disi.unitn.it/zanshin/1.0/gore#//Task"/>
  <eClassifiers xsi:type="ecore:EClass" name="TGetToAcc" eSuperTypes="http://disi.unitn.it/zanshin/1.0/gore#//Task"/>
  <eClassifiers xsi:type="ecore:EClass" name="TGetTransAmm" eSuperTypes="http://disi.unitn.it/zanshin/1.0/gore#//Task"/>
  <eClassifiers xsi:type="ecore:EClass" name="TPerfTransTrans" eSuperTypes="http://disi.unitn.it/zanshin/1.0/gore#//Task"/>
  <eClassifiers xsi:type="ecore:EClass" name="TGetInqAcc" eSuperTypes="http://disi.unitn.it/zanshin/1.0/gore#//Task"/>
  <eClassifiers xsi:type="ecore:EClass" name="TPerfInqTrans" eSuperTypes="http://disi.unitn.it/zanshin/1.0/gore#//Task"/>
  <eClassifiers xsi:type="ecore:EClass" name="DConnBankNet" eSuperTypes="http://disi.unitn.it/zanshin/1.0/gore#//DomainAssumption"/>
  <eClassifiers xsi:type="ecore:EClass" name="DCashDispens" eSuperTypes="http://disi.unitn.it/zanshin/1.0/gore#//DomainAssumption"/>
  <eClassifiers xsi:type="ecore:EClass" name="QCustPerfTrans3min" eSuperTypes="http://disi.unitn.it/zanshin/1.0/gore#//QualityConstraint"/>
  <eClassifiers xsi:type="ecore:EClass" name="QCustPerfTrans6min" eSuperTypes="http://disi.unitn.it/zanshin/1.0/gore#//QualityConstraint"/>
  <eClassifiers xsi:type="ecore:EClass" name="QNumReqPrint" eSuperTypes="http://disi.unitn.it/zanshin/1.0/gore#//QualityConstraint"/>
  <eClassifiers xsi:type="ecore:EClass" name="SSecurity" eSuperTypes="http://disi.unitn.it/zanshin/1.0/gore#//Softgoal"/>
  <eClassifiers xsi:type="ecore:EClass" name="SReduceOperWork" eSuperTypes="http://disi.unitn.it/zanshin/1.0/gore#//Softgoal"/>
  <eClassifiers xsi:type="ecore:EClass" name="SReduceCustWork" eSuperTypes="http://disi.unitn.it/zanshin/1.0/gore#//Softgoal"/>
  <eClassifiers xsi:type="ecore:EClass" name="SEfficiency" eSuperTypes="http://disi.unitn.it/zanshin/1.0/gore#//Softgoal"/>
  <eClassifiers xsi:type="ecore:EClass" name="SUsability" eSuperTypes="http://disi.unitn.it/zanshin/1.0/gore#//Softgoal"/>
  <eClassifiers xsi:type="ecore:EClass" name="SMainPhysRec" eSuperTypes="http://disi.unitn.it/zanshin/1.0/gore#//Softgoal"/>
  <eClassifiers xsi:type="ecore:EClass" name="AwReqCustWork" eSuperTypes="http://disi.unitn.it/zanshin/1.0/gore#//AwReq"/>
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
  <eClassifiers xsi:type="ecore:EClass" name="AR15" eSuperTypes="http://disi.unitn.it/zanshin/1.0/eca#//EcaAwReq"/>
  <eClassifiers xsi:type="ecore:EClass" name="AR16" eSuperTypes="http://disi.unitn.it/zanshin/1.0/eca#//EcaAwReq"/>
  <eClassifiers xsi:type="ecore:EClass" name="AR17" eSuperTypes="http://disi.unitn.it/zanshin/1.0/eca#//EcaAwReq"/>
  <eClassifiers xsi:type="ecore:EClass" name="AR18" eSuperTypes="http://disi.unitn.it/zanshin/1.0/eca#//EcaAwReq"/>
  <eClassifiers xsi:type="ecore:EClass" name="VP1" eSuperTypes="http://disi.unitn.it/zanshin/1.0/gore#//Parameter"/>
  <eClassifiers xsi:type="ecore:EClass" name="VP2" eSuperTypes="http://disi.unitn.it/zanshin/1.0/gore#//Parameter"/>
  <eClassifiers xsi:type="ecore:EClass" name="VP3" eSuperTypes="http://disi.unitn.it/zanshin/1.0/gore#//Parameter"/>
  <eClassifiers xsi:type="ecore:EClass" name="VP4" eSuperTypes="http://disi.unitn.it/zanshin/1.0/gore#//Parameter"/>
  <eClassifiers xsi:type="ecore:EClass" name="VP5" eSuperTypes="http://disi.unitn.it/zanshin/1.0/gore#//Parameter"/>
  <eClassifiers xsi:type="ecore:EClass" name="AAM" eSuperTypes="http://disi.unitn.it/zanshin/1.0/gore#//Parameter"/>
  <eClassifiers xsi:type="ecore:EClass" name="NNIR" eSuperTypes="http://disi.unitn.it/zanshin/1.0/gore#//Parameter"/>
  <eClassifiers xsi:type="ecore:EClass" name="NOA" eSuperTypes="http://disi.unitn.it/zanshin/1.0/gore#//Parameter"/>
  <eClassifiers xsi:type="ecore:EClass" name="VDL" eSuperTypes="http://disi.unitn.it/zanshin/1.0/gore#//Parameter"/>
  <eClassifiers xsi:type="ecore:EClass" name="CF" eSuperTypes="http://disi.unitn.it/zanshin/1.0/gore#//Parameter"/>
</ecore:EPackage>
```

The XML model file instead describes the ATM Simulation goal graph, describing the refinement of each goal, contribution links to the sofgoals, quality constraints associated to each sofgoal and also domain assumptions related to some goal/task. But also provides important information on the adaptation process by describing the requirements that the AwReqs refer to, along with the `AdaptationStrategy`, `ResolutionCondition`, `ApplicabilityCondition`, but also `parameters` and their default values and the differential `relations`.

```xml
<?xml version="1.0" encoding="UTF-8"?>
<atm:AtmGoalModel xmi:version="2.0" xmlns:xmi="http://www.omg.org/XMI" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:atm="http://disi.unitn.it/zanshin/1.0/atm" xmlns:it.unitn.disi.zanshin.model="http://disi.unitn.it/zanshin/1.0/eca">
  <rootGoal xsi:type="atm:GProvideATM">
    <children xsi:type="atm:GOperStartATM">
      <children xsi:type="atm:GDetectCashAm">
        <children xsi:type="atm:TUseCashSens" refinementType="or"/>
        <children xsi:type="atm:TUseOperEntry" refinementType="or"/>
      </children>
      <children xsi:type="atm:DConnBankNet"/>
      <children xsi:type="atm:TTurnOnATM"/>
      <children xsi:type="atm:TSetUpConnect"/>
      <children xsi:type="atm:TMakeATMAvail"/>
    </children>
    <children xsi:type="atm:GServeCust">
      <children xsi:type="atm:GAuthentCust">
        <children xsi:type="atm:GGetCardInfo">
          <children xsi:type="atm:GGetCardNumber">
            <children xsi:type="atm:GCustEntCardN" refinementType="or">
              <children xsi:type="atm:TEnterCNUmFromK" refinementType="or"/>
              <children xsi:type="atm:TEnterCNUmFrom2K" refinementType="or"/>
            </children>
            <children xsi:type="atm:TCustInsCard" refinementType="or"/>
          </children>
          <children xsi:type="atm:TCheckValidCard"/>
        </children>
        <children xsi:type="atm:GAuthentWPin">
          <children xsi:type="atm:GGetPin">
            <children xsi:type="atm:TEnterPinFromK" refinementType="or"/>
            <children xsi:type="atm:TEnterPinFrom2K" refinementType="or"/>
          </children>
          <children xsi:type="atm:TValidatePin"/>
        </children>
      </children>
      <children xsi:type="atm:GConductSess">
        <children xsi:type="atm:GConductTrans">
          <children xsi:type="atm:GPerfTrans">
            <children xsi:type="atm:GWithdraw">
              <children xsi:type="atm:DCashDispens"/>
              <children xsi:type="atm:GGetCustWithdSpecs">
                <children xsi:type="atm:TGetWithdrAcc"/>
                <children xsi:type="atm:TGetWithdrAmm"/>
              </children>
              <children xsi:type="atm:GProcWithdaw">
                <children xsi:type="atm:TCheckAtmFunds"/>
                <children xsi:type="atm:TPerfWithdTrans"/>
              </children>
              <children xsi:type="atm:GDispCash">
                <children xsi:type="atm:TSuccDispCAsh"/>
                <children xsi:type="atm:TPrintCompTok"/>
              </children>
            </children>
            <children xsi:type="atm:GDeposit">
              <children xsi:type="atm:GGetCustDepSpecs">
                <children xsi:type="atm:TGetDepAcc"/>
                <children xsi:type="atm:TGetDepAmm"/>
              </children>
              <children xsi:type="atm:GProcDep">
                <children xsi:type="atm:TCheckAccExist"/>
                <children xsi:type="atm:TAcceptEnv"/>
                <children xsi:type="atm:TPerfDepTrans"/>
              </children>
            </children>
            <children xsi:type="atm:GTransfer">
              <children xsi:type="atm:GGetCustTransSpecs">
                <children xsi:type="atm:TGetFromAcc"/>
                <children xsi:type="atm:TGetToAcc"/>
                <children xsi:type="atm:TGetTransAmm"/>
              </children>
              <children xsi:type="atm:TPerfTransTrans"/>
            </children>
            <children xsi:type="atm:GInquiry">
              <children xsi:type="atm:TGetInqAcc"/>
              <children xsi:type="atm:TPerfInqTrans"/>
            </children>
          </children>
          <children xsi:type="atm:GPrintRec">
            <children xsi:type="atm:TPrintReceipt"/>
            <children xsi:type="atm:TDisplay"/>
          </children>
          <children xsi:type="atm:TSelectTrans"/>
        </children>
        <children xsi:type="atm:TEjectCard"/>
      </children>
    </children>
    <children xsi:type="atm:GOperShutAtm">
      <children xsi:type="atm:TMakeATMAvail"/>
      <children xsi:type="atm:TCloseConnect"/>
      <children xsi:type="atm:TTurnOffATM"/>
    </children>
    <children xsi:type="atm:SSecurity"/>
    <children xsi:type="atm:SReduceOperWork"/>
    <children xsi:type="atm:SReduceCustWork" constraints="//@rootGoal/@children.9 //@rootGoal/@children.10"/>
    <children xsi:type="atm:SEfficiency"/>
    <children xsi:type="atm:SUsability"/>
    <children xsi:type="atm:SMainPhysRec" constraints="//@rootGoal/@children.11"/>
    <children xsi:type="atm:QCustPerfTrans3min" softgoal="//@rootGoal/@children.5"/>
    <children xsi:type="atm:QCustPerfTrans6min" softgoal="//@rootGoal/@children.5"/>
    <children xsi:type="atm:QNumReqPrint" softgoal="//@rootGoal/@children.8"/>
    <children xsi:type="atm:AR2" target="//@rootGoal/@children.0/@children.0">
      <condition xsi:type="it.unitn.disi.zanshin.model:ReconfigurationResolutionCondition"/>
      <strategies xsi:type="it.unitn.disi.zanshin.model:ReconfigurationStrategy" algorithmId="qualia">
        <condition xsi:type="it.unitn.disi.zanshin.model:ReconfigurationApplicabilityCondition"/>
      </strategies>
    </children>
    <children xsi:type="atm:AR1" target="//@rootGoal/@children.0/@children.3">
      <condition xsi:type="it.unitn.disi.zanshin.model:SimpleResolutionCondition"/>
      <strategies xsi:type="it.unitn.disi.zanshin.model:RetryStrategy" time="5000">
        <condition xsi:type="it.unitn.disi.zanshin.model:MaxExecutionsPerSessionApplicabilityCondition" maxExecutions="2"/>
      </strategies>
    </children>
    <children xsi:type="atm:AR3" target="//@rootGoal/@children.1/@children.1/@children.0/@children.1/@children.0">
      <condition xsi:type="it.unitn.disi.zanshin.model:SimpleResolutionCondition"/>
      <strategies xsi:type="it.unitn.disi.zanshin.model:AbortStrategy">
        <condition xsi:type="it.unitn.disi.zanshin.model:MaxExecutionsPerSessionApplicabilityCondition" maxExecutions="1"/>
      </strategies>
    </children>
    <children xsi:type="atm:AR4" target="//@rootGoal/@children.0/@children.1"/>
    <children xsi:type="atm:AR5"/>
  </rootGoal>
  <configuration>
    <parameters xsi:type="atm:NOA" type="ncv" unit="1" value="1" metric="integer"/>
  </configuration>
  <relations indicator="//@rootGoal/@children.12" parameter="//@configuration/@parameters.0" lowerBound="0" upperBound="5"/>
</atm:AtmGoalModel>
```

The ATM Simulation needs to be executed after running the _Zanshin_ framework. Before the ATM Simulation run, the `meta-model` and the `model` will be loaded along with the corrisponding class interfaces and class implementations. 

```
[zanshin.controller       ] DEBUG: Extracted target system id from the system requirements: atm
[zanshin.core             ] DEBUG: Creating a Zanshin project in the workspace: atm
[zanshin.core             ] INFO: Created Zanshin project atm in location: /home/genci/eclipse/workspace/atm
[zanshin.core             ] DEBUG: Creating a new meta-model file in project atm with name: atm.ecore
[zanshin.core             ] INFO: Created meta-model file in project atm in location: /home/genci/eclipse/workspace/atm/model/atm.ecore
[zanshin.core             ] DEBUG: Creating a new model file in project atm with name: model.atm
[zanshin.core             ] DEBUG: Initializing Zanshin Model Management Service
[zanshin.core             ] INFO: Created model file in project atm in location: /home/genci/eclipse/workspace/atm/model/model.atm
[zanshin.core             ] DEBUG: Creating a generator model for atm.ecore with base package: it.unitn.disi.zanshin.model
[zanshin.core             ] INFO: Generator model created in location: /home/genci/eclipse/workspace/atm/model/atm.genmodel
[zanshin.core             ] INFO: Generator model should generate files in the following location: /home/genci/eclipse/workspace/atm/src
[zanshin.controller       ] DEBUG: Target system model generator file created: file:/home/genci/eclipse/workspace/atm/model/atm.genmodel.
[zanshin.core             ] DEBUG: Generating classes from generator model...
[zanshin.core             ] INFO: Source files for model classes generated in the location specified in the generator model.
[zanshin.controller       ] DEBUG: Target system model classes generated at project folder: /home/genci/eclipse/workspace/atm.
[zanshin.core             ] DEBUG: Compiling classes that were generated in project atm...
[zanshin.controller       ] DEBUG: Classes generated for target system atm were compiled successfully.
[zanshin.core             ] DEBUG: Reading a (meta-)model file from location: file:/home/genci/eclipse/workspace/atm/model/atm.ecore
[zanshin.core             ] INFO: Removed namespace http://disi.unitn.it/zanshin/1.0/atm from the package registry: org.eclipse.emf.ecore.impl.EPackageImpl@3c13a762 (name: atm) (nsURI: http://disi.unitn.it/zanshin/1.0/atm, nsPrefix: atm)
[zanshin.controller       ] DEBUG: Loading the interfaces of the classes defined in the model: atm
[zanshin.controller       ] DEBUG: Loading: AtmGoalModel
[zanshin.controller       ] DEBUG: Loading: GProvideATM
[zanshin.controller       ] DEBUG: Loading: GOperStartATM
[zanshin.controller       ] DEBUG: Loading: GDetectCashAm
[zanshin.controller       ] DEBUG: Loading: GServeCust
[zanshin.controller       ] DEBUG: Loading: GAuthentCust
[zanshin.controller       ] DEBUG: Loading: GGetCardInfo
[zanshin.controller       ] DEBUG: Loading: GAuthentWPin
[zanshin.controller       ] DEBUG: Loading: GGetCardNumber
[zanshin.controller       ] DEBUG: Loading: GGetPin
[zanshin.controller       ] DEBUG: Loading: GCustEntCardN
[zanshin.controller       ] DEBUG: Loading: GConductSess
[zanshin.controller       ] DEBUG: Loading: GConductTrans
[zanshin.controller       ] DEBUG: Loading: GOperShutAtm
[zanshin.controller       ] DEBUG: Loading: GPrintRec
[zanshin.controller       ] DEBUG: Loading: GPerfTrans
[zanshin.controller       ] DEBUG: Loading: GWithdraw
[zanshin.controller       ] DEBUG: Loading: GDeposit
[zanshin.controller       ] DEBUG: Loading: GTransfer
[zanshin.controller       ] DEBUG: Loading: GInquiry
[zanshin.controller       ] DEBUG: Loading: GGetCustWithdSpecs
[zanshin.controller       ] DEBUG: Loading: GProcWithdaw
[zanshin.controller       ] DEBUG: Loading: GDispCash
[zanshin.controller       ] DEBUG: Loading: GGetCustDepSpecs
[zanshin.controller       ] DEBUG: Loading: GProcDep
[zanshin.controller       ] DEBUG: Loading: GGetCustTransSpecs
[zanshin.controller       ] DEBUG: Loading: TTurnOnATM
[zanshin.controller       ] DEBUG: Loading: TSetUpConnect
[zanshin.controller       ] DEBUG: Loading: TMakeATMAvail
[zanshin.controller       ] DEBUG: Loading: TUseCashSens
[zanshin.controller       ] DEBUG: Loading: TUseOperEntry
[zanshin.controller       ] DEBUG: Loading: TCheckValidCard
[zanshin.controller       ] DEBUG: Loading: TValidatePin
[zanshin.controller       ] DEBUG: Loading: TCustInsCard
[zanshin.controller       ] DEBUG: Loading: TEnterPinFromK
[zanshin.controller       ] DEBUG: Loading: TEnterPinFrom2K
[zanshin.controller       ] DEBUG: Loading: TEnterCNUmFromK
[zanshin.controller       ] DEBUG: Loading: TEnterCNUmFrom2K
[zanshin.controller       ] DEBUG: Loading: TMakeATMUnavail
[zanshin.controller       ] DEBUG: Loading: TCloseConnect
[zanshin.controller       ] DEBUG: Loading: TTurnOffATM
[zanshin.controller       ] DEBUG: Loading: TSelectTrans
[zanshin.controller       ] DEBUG: Loading: TEjectCard
[zanshin.controller       ] DEBUG: Loading: TPrintReceipt
[zanshin.controller       ] DEBUG: Loading: TDisplay
[zanshin.controller       ] DEBUG: Loading: TGetWithdrAcc
[zanshin.controller       ] DEBUG: Loading: TGetWithdrAmm
[zanshin.controller       ] DEBUG: Loading: TCheckAtmFunds
[zanshin.controller       ] DEBUG: Loading: TPerfWithdTrans
[zanshin.controller       ] DEBUG: Loading: TSuccDispCAsh
[zanshin.controller       ] DEBUG: Loading: TPrintCompTok
[zanshin.controller       ] DEBUG: Loading: TGetDepAcc
[zanshin.controller       ] DEBUG: Loading: TGetDepAmm
[zanshin.controller       ] DEBUG: Loading: TCheckAccExist
[zanshin.controller       ] DEBUG: Loading: TAcceptEnv
[zanshin.controller       ] DEBUG: Loading: TPerfDepTrans
[zanshin.controller       ] DEBUG: Loading: TGetFromAcc
[zanshin.controller       ] DEBUG: Loading: TGetToAcc
[zanshin.controller       ] DEBUG: Loading: TGetTransAmm
[zanshin.controller       ] DEBUG: Loading: TPerfTransTrans
[zanshin.controller       ] DEBUG: Loading: TGetInqAcc
[zanshin.controller       ] DEBUG: Loading: TPerfInqTrans
[zanshin.controller       ] DEBUG: Loading: DConnBankNet
[zanshin.controller       ] DEBUG: Loading: DCashDispens
[zanshin.controller       ] DEBUG: Loading: QCustPerfTrans3min
[zanshin.controller       ] DEBUG: Loading: QCustPerfTrans6min
[zanshin.controller       ] DEBUG: Loading: QNumReqPrint
[zanshin.controller       ] DEBUG: Loading: SSecurity
[zanshin.controller       ] DEBUG: Loading: SReduceOperWork
[zanshin.controller       ] DEBUG: Loading: SReduceCustWork
[zanshin.controller       ] DEBUG: Loading: SEfficiency
[zanshin.controller       ] DEBUG: Loading: SUsability
[zanshin.controller       ] DEBUG: Loading: SMainPhysRec
[zanshin.controller       ] DEBUG: Loading: AwReqCustWork
[zanshin.controller       ] DEBUG: Loading: AR1
[zanshin.controller       ] DEBUG: Loading: AR2
[zanshin.controller       ] DEBUG: Loading: AR3
[zanshin.controller       ] DEBUG: Loading: AR4
[zanshin.controller       ] DEBUG: Loading: AR5
[zanshin.controller       ] DEBUG: Loading: AR6
[zanshin.controller       ] DEBUG: Loading: AR7
[zanshin.controller       ] DEBUG: Loading: AR8
[zanshin.controller       ] DEBUG: Loading: AR9
[zanshin.controller       ] DEBUG: Loading: AR10
[zanshin.controller       ] DEBUG: Loading: AR11
[zanshin.controller       ] DEBUG: Loading: AR12
[zanshin.controller       ] DEBUG: Loading: AR13
[zanshin.controller       ] DEBUG: Loading: AR14
[zanshin.controller       ] DEBUG: Loading: AR15
[zanshin.controller       ] DEBUG: Loading: AR16
[zanshin.controller       ] DEBUG: Loading: AR17
[zanshin.controller       ] DEBUG: Loading: AR18
[zanshin.controller       ] DEBUG: Loading: VP1
[zanshin.controller       ] DEBUG: Loading: VP2
[zanshin.controller       ] DEBUG: Loading: VP3
[zanshin.controller       ] DEBUG: Loading: VP4
[zanshin.controller       ] DEBUG: Loading: VP5
[zanshin.controller       ] DEBUG: Loading: AAM
[zanshin.controller       ] DEBUG: Loading: NNIR
[zanshin.controller       ] DEBUG: Loading: NOA
[zanshin.controller       ] DEBUG: Loading: VDL
[zanshin.controller       ] DEBUG: Loading: CF
[zanshin.controller       ] DEBUG: Loading the interfaces of utility classes (factory, package, etc.) created for the model: atm
[zanshin.controller       ] DEBUG: Loading the implementations of the classes defined in the model: atm
[zanshin.controller       ] DEBUG: Loading: AtmGoalModel
[zanshin.controller       ] DEBUG: Loading: GProvideATM
[zanshin.controller       ] DEBUG: Loading: GOperStartATM
[zanshin.controller       ] DEBUG: Loading: GDetectCashAm
[zanshin.controller       ] DEBUG: Loading: GServeCust
[zanshin.controller       ] DEBUG: Loading: GAuthentCust
[zanshin.controller       ] DEBUG: Loading: GGetCardInfo
[zanshin.controller       ] DEBUG: Loading: GAuthentWPin
[zanshin.controller       ] DEBUG: Loading: GGetCardNumber
[zanshin.controller       ] DEBUG: Loading: GGetPin
[zanshin.controller       ] DEBUG: Loading: GCustEntCardN
[zanshin.controller       ] DEBUG: Loading: GConductSess
[zanshin.controller       ] DEBUG: Loading: GConductTrans
[zanshin.controller       ] DEBUG: Loading: GOperShutAtm
[zanshin.controller       ] DEBUG: Loading: GPrintRec
[zanshin.controller       ] DEBUG: Loading: GPerfTrans
[zanshin.controller       ] DEBUG: Loading: GWithdraw
[zanshin.controller       ] DEBUG: Loading: GDeposit
[zanshin.controller       ] DEBUG: Loading: GTransfer
[zanshin.controller       ] DEBUG: Loading: GInquiry
[zanshin.controller       ] DEBUG: Loading: GGetCustWithdSpecs
[zanshin.controller       ] DEBUG: Loading: GProcWithdaw
[zanshin.controller       ] DEBUG: Loading: GDispCash
[zanshin.controller       ] DEBUG: Loading: GGetCustDepSpecs
[zanshin.controller       ] DEBUG: Loading: GProcDep
[zanshin.controller       ] DEBUG: Loading: GGetCustTransSpecs
[zanshin.controller       ] DEBUG: Loading: TTurnOnATM
[zanshin.controller       ] DEBUG: Loading: TSetUpConnect
[zanshin.controller       ] DEBUG: Loading: TMakeATMAvail
[zanshin.controller       ] DEBUG: Loading: TUseCashSens
[zanshin.controller       ] DEBUG: Loading: TUseOperEntry
[zanshin.controller       ] DEBUG: Loading: TCheckValidCard
[zanshin.controller       ] DEBUG: Loading: TValidatePin
[zanshin.controller       ] DEBUG: Loading: TCustInsCard
[zanshin.controller       ] DEBUG: Loading: TEnterPinFromK
[zanshin.controller       ] DEBUG: Loading: TEnterPinFrom2K
[zanshin.controller       ] DEBUG: Loading: TEnterCNUmFromK
[zanshin.controller       ] DEBUG: Loading: TEnterCNUmFrom2K
[zanshin.controller       ] DEBUG: Loading: TMakeATMUnavail
[zanshin.controller       ] DEBUG: Loading: TCloseConnect
[zanshin.controller       ] DEBUG: Loading: TTurnOffATM
[zanshin.controller       ] DEBUG: Loading: TSelectTrans
[zanshin.controller       ] DEBUG: Loading: TEjectCard
[zanshin.controller       ] DEBUG: Loading: TPrintReceipt
[zanshin.controller       ] DEBUG: Loading: TDisplay
[zanshin.controller       ] DEBUG: Loading: TGetWithdrAcc
[zanshin.controller       ] DEBUG: Loading: TGetWithdrAmm
[zanshin.controller       ] DEBUG: Loading: TCheckAtmFunds
[zanshin.controller       ] DEBUG: Loading: TPerfWithdTrans
[zanshin.controller       ] DEBUG: Loading: TSuccDispCAsh
[zanshin.controller       ] DEBUG: Loading: TPrintCompTok
[zanshin.controller       ] DEBUG: Loading: TGetDepAcc
[zanshin.controller       ] DEBUG: Loading: TGetDepAmm
[zanshin.controller       ] DEBUG: Loading: TCheckAccExist
[zanshin.controller       ] DEBUG: Loading: TAcceptEnv
[zanshin.controller       ] DEBUG: Loading: TPerfDepTrans
[zanshin.controller       ] DEBUG: Loading: TGetFromAcc
[zanshin.controller       ] DEBUG: Loading: TGetToAcc
[zanshin.controller       ] DEBUG: Loading: TGetTransAmm
[zanshin.controller       ] DEBUG: Loading: TPerfTransTrans
[zanshin.controller       ] DEBUG: Loading: TGetInqAcc
[zanshin.controller       ] DEBUG: Loading: TPerfInqTrans
[zanshin.controller       ] DEBUG: Loading: DConnBankNet
[zanshin.controller       ] DEBUG: Loading: DCashDispens
[zanshin.controller       ] DEBUG: Loading: QCustPerfTrans3min
[zanshin.controller       ] DEBUG: Loading: QCustPerfTrans6min
[zanshin.controller       ] DEBUG: Loading: QNumReqPrint
[zanshin.controller       ] DEBUG: Loading: SSecurity
[zanshin.controller       ] DEBUG: Loading: SReduceOperWork
[zanshin.controller       ] DEBUG: Loading: SReduceCustWork
[zanshin.controller       ] DEBUG: Loading: SEfficiency
[zanshin.controller       ] DEBUG: Loading: SUsability
[zanshin.controller       ] DEBUG: Loading: SMainPhysRec
[zanshin.controller       ] DEBUG: Loading: AwReqCustWork
[zanshin.controller       ] DEBUG: Loading: AR1
[zanshin.controller       ] DEBUG: Loading: AR2
[zanshin.controller       ] DEBUG: Loading: AR3
[zanshin.controller       ] DEBUG: Loading: AR4
[zanshin.controller       ] DEBUG: Loading: AR5
[zanshin.controller       ] DEBUG: Loading: AR6
[zanshin.controller       ] DEBUG: Loading: AR7
[zanshin.controller       ] DEBUG: Loading: AR8
[zanshin.controller       ] DEBUG: Loading: AR9
[zanshin.controller       ] DEBUG: Loading: AR10
[zanshin.controller       ] DEBUG: Loading: AR11
[zanshin.controller       ] DEBUG: Loading: AR12
[zanshin.controller       ] DEBUG: Loading: AR13
[zanshin.controller       ] DEBUG: Loading: AR14
[zanshin.controller       ] DEBUG: Loading: AR15
[zanshin.controller       ] DEBUG: Loading: AR16
[zanshin.controller       ] DEBUG: Loading: AR17
[zanshin.controller       ] DEBUG: Loading: AR18
[zanshin.controller       ] DEBUG: Loading: VP1
[zanshin.controller       ] DEBUG: Loading: VP2
[zanshin.controller       ] DEBUG: Loading: VP3
[zanshin.controller       ] DEBUG: Loading: VP4
[zanshin.controller       ] DEBUG: Loading: VP5
[zanshin.controller       ] DEBUG: Loading: AAM
[zanshin.controller       ] DEBUG: Loading: NNIR
[zanshin.controller       ] DEBUG: Loading: NOA
[zanshin.controller       ] DEBUG: Loading: VDL
[zanshin.controller       ] DEBUG: Loading: CF
[zanshin.controller       ] DEBUG: Loading the implementations of utility classes (factory, package, etc.) created for the model: atm
[zanshin.controller       ] INFO: Successfully registered a new target system: atm
```



Scenario 01: Printer Malfunction
--------------------------------

Actually, in the ATM simulation used for this experiment, the classes `ReceiptPrinter.java` and `SimReceiptPrinter.java` simulate what would manage physical devices in a real ATM. The ATM Simulation simulates another physical device, `Customer Console`, that manages message exchange with the customer.

![Initial view of the ATM simulation.](https://raw.github.com/wiki/sefms-disi-unitn/Zanshin/images/ATM-simulation-initial-view.png)

One of the AwReqs identified in the ATM model ( **AR3** ) refers to the task `a31` **print**. As we can see from the model, once a transaction will be performed, the customer will be asked if he/she desires the printed receipt of such a transaction. 
After executing any transaction the ATM will produce a receipt for the completed transaction. In this case, it will be displayed at the simulated **ReceiptPrinter** panel, including all the informations of such transaction(such as `Bank name`, `Account`, `Amount`, and so on).

![Printed receipt.](https://raw.github.com/wiki/sefms-disi-unitn/Zanshin/images/Receipt-example.png)

In this scenario, when the ATM is not able to produce a receipt (simulation of printer malfunction) the controller will detect the AR3 (`TPrintReceipt should never fail`) and trigger some adaptation action. As it was declared in the ATM Simulation XML model file, the strategy choosed is a Retry Strategy, with a waiting time set to 5 seconds and the maximal execution per session is set to 2. After the second retry failure, we are accepting the failure, comunication to the customer that the printer malfunction is definitive and no receipt can be printed.

In order to simulate a failure in the ATM Simulation, a new checkbox is added below the customer keyboard. If it is the case that the checkbox is selected, it will represent a defective ATM indicating an ATM printer malfunction.

```java
		// <Zanshin Modification>
		// Adding a checkbox that simulates a defective ATM.
		final JCheckBox defectiveCheckBox = new JCheckBox("Defective ATM");
		defectiveCheckBox.setBackground(Color.yellow);
		defectiveCheckBox.setForeground(Color.black);
		add(defectiveCheckBox);
		defectiveCheckBox.addActionListener(new ActionListener() {
			public void actionPerformed(ActionEvent e) {
				TargetSystemController controller = TargetSystemController.getInstance();
				controller.setDefectiveATM(defectiveCheckBox.isSelected());
			}
		})
```

The class `SimulatedATMDefect` **extends** the `RuntimeException` class. By using this custom exception class we will capture the fictitious failure of the task `Print`.

```java
	package zanshin;

	public class SimulatedATMDefect extends RuntimeException {}
```

Once the ATM is set in a defective ATM, the `TargetSystemController` will throw a SimulatedATMDefect exception.

```java
	public void simulateErrorIfDefective() {
		if (defectiveATM) throw new SimulatedATMDefect();
	}
```

In order to avoid excessive changes of the original code of the ATM Simulation, we are using aspects for code instrumenting.
In the `Print.aj` aspect we are defining a pointcut `printReceipt()` in order to capture every execution of the `printing receipt` method execution of the class `ReceiptPrinter`. After that different advices are declared in order for the controller (represented by an instance of the `TargetSystemController`) to log the **Start**, **Failure** and if no failure occurs, the **Success** of the requirement. The constructs used for loogging the different states of the requirement are: `before()` - in the case of the `Start` log, `after throwing()` - in the case of a `Failure` log and `after returning()` for the `Success` log.

```java
	import zanshin.AtmRequirement;
	import zanshin.TargetSystemController;
	import zanshin.ZanshinUtil;
	import atm.physical.ReceiptPrinter;
	import banking.Receipt;
	
	public aspect Print {
		pointcut printReceipt(): 
				execution (void ReceiptPrinter.printReceipt(Receipt));
	
		before(): printReceipt() {
			ZanshinUtil.logAspect(getClass(), "before", thisJoinPoint);
	
			// Logs the task has started.
			TargetSystemController controller = TargetSystemController.getInstance();
			controller.logRequirementStart(AtmRequirement.T_PRINT_RECEIPT);
		}
		
		after() throwing(): printReceipt() {
			ZanshinUtil.logAspect(getClass(), "after throwing", thisJoinPoint);
	
			// In case of errors, logs that the task has failed.
			TargetSystemController controller = TargetSystemController.getInstance();
			controller.logRequirementFailure(AtmRequirement.T_PRINT_RECEIPT);
		}
		
		after() returning(): printReceipt() {
			ZanshinUtil.logAspect(getClass(), "after returning", thisJoinPoint);
	
			// If no errors happened, logs that the task was successful.
			TargetSystemController controller = TargetSystemController.getInstance();
			controller.logRequirementSuccess(AtmRequirement.T_PRINT_RECEIPT);
		}
	}
```

So, when a customer perform a transaction, the ATM will be in a **PRINTING_RECEIPT_STATE** in order to inform the Receipt Printer that a transaction-receipt should be printed. In this portion of the code we performed some changes, by adding a 
try/catch block in which the simulated defect will be ignored and wait for the fix.

```java
	/* ... */

	case PRINTING_RECEIPT_STATE:
		// <Zanshin Modification>
		// Added the try-catch block around the printReceipt() call to ignore simulated defects and wait for the fix.
		try {
			atm.getReceiptPrinter().printReceipt(receipt);
			state = ASKING_DO_ANOTHER_STATE;
		}
		catch (SimulatedATMDefect e) {
			Logger.defaultLogger.info("Ignoring (swallowing) a simulated ATM defect exception...");
			TargetSystemController controller = TargetSystemController.getInstance();
			try {
				synchronized (controller) {
					controller.wait();
				}
			}
		catch (InterruptedException ie) {
			Logger.defaultLogger.info("Thread interrupted while waiting for Zanshin: {0}", ie.getMessage());
				ie.printStackTrace();
				}
				if (controller.isInAbortState()) {
					state = ASKING_DO_ANOTHER_STATE;
					controller.setInAbortState(false);
				}
			}
			break;

	/* ... */
```

In this state the `simulated defect` has been already captured by the controller and the next important step is the adaptation action for fixing the failure. 

Firstly, all the requirements that are considered need to be declared. In the class `Atmrequirement` the requirement `TPrintReceipt` will be declared and also the awareness requirement **AR3** which it refers to also. These object will be transformed in string, by using a `toString()` method. Further on we will declare the getter for requirement name and a match `boolean matches(String reqName)`  method in order to identify the requirement to which the adaptation action refers.

```java
package zanshin;

public enum AtmRequirement {
	/* ... */

	T_PRINT_RECEIPT("TPrintReceipt"),

	/* ... */
	
	AR3("AR3"),

	/* ... */
	
	public String getName() {
		return name;
	}
	
	/* ... */
	
	public boolean matches(String reqName) {
		return name.toLowerCase().equals(reqName.toLowerCase());
	}
	
	/* ... */
	
	@Override
	public String toString() {
		return name;
	}
}
```

All the possible EvoReq command that the framework will use to perform an adaptation are listed in the `AdaptationInstruction` class (see the [SEAMS 2012 paper](http://dx.doi.org/10.1109/SEAMS.2012.6224402)).

```java
	package zanshin;
	
	public enum AdaptationInstruction {
		ABORT,
		APPLY_CONFIG,
		CHANGE_PARAMETER,
		COPY_DATA,
		DISABLE,
		ENABLE,
		INITIATE,
		RESUME,
		ROLLBACK,
		SEND_WARNING,
		SUSPEND,
		TERMINATE,
		WAIT,
		WAIT_FOR_FIX;
	}
```

In this case, the adaptation instruction considered for the **Retry** Strategy is **INITIATE** and **ABORT** instruction. 
In the `AdaptationThrad` class, the instrutions used in this scenario are implemented. in the INITIATE case, after retreiving the name of the requirement, a matching is perfomed in order to check if the AwReq failed is the `T_PRINT_RECEIPT`. In the WAIT case the `displayWaitDialog(waitTime)` will be executed and in the ABORT case, `failGracefully()` to notify the Awreq failure.

```java
	private void processAdaptationAction(AdaptationAction action) {
		log.info("Adaptation Thread processing action: {0}", action);
	
		switch (action.getInstruction()) {
		case INITIATE:
			String reqName = action.getParams()[1].toString();
			if (AtmRequirement.T_PRINT_RECEIPT.matches(reqName))
				retryPrintReceipt();
			break;
		
		/* ... */
	
		case WAIT:
			long waitTime = Long.parseLong(action.getParams()[1].toString());
			displayWaitDialog(waitTime);
			break;
										
		case ABORT:
			failGracefully();
			break;
		}
	}
```

When the checkbox **Defective ATM** is selected, so the printing malfunction is simulated, the controller will capture the failure. Than a `WaitPanel` will show up to the customer,

```java
	package zanshin;
	
	import java.awt.Font;
	import java.awt.GridLayout;
	import java.awt.Label;
	import java.awt.Panel;
	
	class WaitPanel extends Panel {
		WaitPanel(long waitTime) {
			setLayout(new GridLayout(0, 1, 0, 0));
			setFont(new Font("Monospaced", Font.PLAIN, 14));
	
			add(new Label("", Label.CENTER));
			add(new Label("We are very sorry...", Label.CENTER));
			add(new Label("There has been a malfunction in the ATM.", Label.CENTER));
			add(new Label("In case this is a temporary glitch,", Label.CENTER));
			add(new Label("we ask you to please try the operation", Label.CENTER));
			add(new Label("again in " + (waitTime / 1000) + " seconds...", Label.CENTER));
			add(new Label("(This message will close automatically)", Label.CENTER));
		}
	}
```

informing about the malfunction and to please retry again. Also the second time the customer will get the same `WaitPanel`, because of the maximal execution per session set up to 2.

![Wait panel.](https://raw.github.com/wiki/sefms-disi-unitn/Zanshin/images/WaitPanel.png)

After each failure the customer will be asked to proceed, by a **Ready to proceed** message displayed in the console.
If retrying for the second time and the Defective ATM is checked, the customer will be notified with a `AbortPanel`,

```java
	package zanshin;
	
	import java.awt.Font;
	import java.awt.GridLayout;
	import java.awt.Label;
	import java.awt.Panel;
	
	class AbortPanel extends Panel {
		AbortPanel(long waitTime) {
			setLayout(new GridLayout(0, 1, 0, 0));
			setFont(new Font("Monospaced", Font.PLAIN, 14));
	
			add(new Label("", Label.CENTER));
			add(new Label("We are very sorry...", Label.CENTER));
			add(new Label("It does not seem to be a temporary glitch.", Label.CENTER));
			add(new Label("Please contact our customer service.", Label.CENTER));
			add(new Label("(This message will close automatically)", Label.CENTER));
		}
	}
```

notifying that the malfunction hasn´t been fixed and the awareness requirement AR3 will fail

![Abort panel.](https://raw.github.com/wiki/sefms-disi-unitn/Zanshin/images/AbortPanel.png)

But, if after retrying for the second time, we uncheck the Defective ATM box, it will simulate an error fixing of the system and the transaction receipt will be displayed, meaning that the awareness requirement succeded.





Scenario 2: Insufficient amount of money to perform a withdraw
--------------------------------------------------------------

After being authenticated, by means of card and PIN number, the customer shiuld be able to perform different kind of transaction: _withdraw_, _deposit_, _transfer_ and _balance inquiry_. For all these transactions, an important step is to get the transaction specifics, in term of _account_, _amount_, _check account existenxe_, _check funds_ and so on. 

In this scenario we are referring to the **withdrawal transaction** case, in which the customer is requested wheather the withdrawal could be performed _fromm_ the _Checking_ , the _Savings_ or the _Money Market_ and after that to digit the desirable amount of money, because the other data are associated to the card number previously digited. Choosing **Checking** or **Savings** does not make any change for the our goal, so we will not consider this stap during the transaction.
The class responsible for the **withdrawal** operation is ```Withdrawal```. This class **extends** the _abstract_```Transaction``` class, which refers to all the possible kind of transactions. To perform a withdrawal, it implements the method `getSpecificsFromCustomer()`, in order to get the account and the amount of money to withdraw and concludes with a message sent to the bank with the specifics of such transaction. Also it implements the `completeTransaction()` method for the creation of the receipt related to the withdrawal operation.
```java
/*...*/
protected Message getSpecificsFromCustomer() throws CustomerConsole.Cancelled {

	from = atm.getCustomerConsole().readMenuChoice("Account to withdraw from", AccountInformation.ACCOUNT_NAMES);
	String[] amountOptions = { "$20", "$40", "$60", "$100", "$200" };
	Money[] amountValues = { new Money(20), new Money(40), new Money(60), new Money(100), new Money(200) };

	String amountMessage = "";
	boolean validAmount = false;
	while (!validAmount) {
	amount = amountValues[atm.getCustomerConsole().readMenuChoice(amountMessage + "Amount of cash to withdraw", amountOptions)];

	validAmount = atm.getCashDispenser().checkCashOnHand(amount);
	// <Zanshin Modification>
	// Passing to the controller the withdrawal amount that is supposed to raise the exception 
	if (!validAmount){
	TargetSystemController controller = TargetSystemController.getInstance();
	    controller.simulateNoCashError(amount);
		}
			
	}
	return new Message(Message.WITHDRAWAL, card, pin, serialNumber, from, -1, amount);
	}
/* ... */
protected Receipt completeTransaction() {

	atm.getCashDispenser().dispenseCash(amount);
	return new Receipt(this.atm, this.card, this, this.balances) {
		{
	detailsPortion = new String[2];
	detailsPortion[0] = "WITHDRAWAL FROM: " + AccountInformation.ACCOUNT_ABBREVIATIONS[from];
	detailsPortion[1] = "AMOUNT: " + amount.toString();
		}
	};
}
```
	
The customer is asked to digit the amount of cash to withdraw, with a menu choice (from 20 up to 200 euros).
![Amount to withdraw.]((https://raw.github.com/wiki/sefms-disi-unitn/Zanshin/images/amount.png) 

In the ATM Simulation, if the amount selected is less or equal than the cash available in the cash dispenser, the cash will be successfully dispensed otherwise in the ordiginal ATM SImulation version the customer will be re-asked to insert a `correct` amount in order to proceed.

![Amount not available.]((https://raw.github.com/wiki/sefms-disi-unitn/Zanshin/images/amountNA.png) 

For this scenario, the class `NoCashException` is defined as a custom RuntimeException, representing the exception in which the amount of cash doesn´t fulfill the customers withdrawal request.

```java
	package zanshin;

	/*... */

	public class NoCashException extends RuntimeException {}
``` 

When the amount of cash is less or equal than the request, the `TargetSystemController` will throw the  **NoCashException** exception and also it will get the amount digited by the customer.

```java

/*...*/
	private Money lastAmount;
/*...*/
	public Money getLastAmount() {
		return lastAmount;
	}
/*...*/

	public void simulateNoCashError(Money amount) {
		lastAmount = amount;
		throw new NoCashException();
	}
/*...*/

```

As for the previous scenario, aspects are used for code instrumenting. In order to capture the execution of the method `getSpecificsFromCustomer()` in which the is performed a check between the amount of cash existing in the cash dispenser and the required amount. The `before()`, `after throwing()` and `after returning()` constructs are have been used to capture the **Start**, **Failure** and the **Success** (meaning that, if no _failure_ occurs between the _start_ and the _end_ than it represents the success).

```java
import zanshin.AtmRequirement;
import zanshin.TargetSystemController;
import zanshin.ZanshinUtil;
import banking.*;

public aspect CashDisp {
	pointcut DetectCash() : 
	execution (Message getSpecificsFromCustomer());

	before(): DetectCash() {
		ZanshinUtil.logAspect(getClass(), "before", thisJoinPoint);
		
	// Logs the task has started.
		TargetSystemController controller = TargetSystemController.getInstance();
		controller.logRequirementStart(AtmRequirement.G_DETECT_CASH_AM);

	}
	
	after() throwing(): DetectCash() {
		ZanshinUtil.logAspect(getClass(), "after throwing", thisJoinPoint);

		// In case of errors, logs that the task has failed.
		TargetSystemController controller = TargetSystemController.getInstance();
		controller.logRequirementFailure(AtmRequirement.G_DETECT_CASH_AM);
		
	}
	
	
	after() returning(): DetectCash() {
		ZanshinUtil.logAspect(getClass(), "after returning", thisJoinPoint);
		// If no errors happened, logs that the task was successful.
		TargetSystemController controller = TargetSystemController.getInstance();
		controller.logRequirementSuccess(AtmRequirement.G_DETECT_CASH_AM);
	}
}
```
In the case, the amount is a **valid** one, than the withdrawal transaction will continue by printing the receipt and so on. 
If the amount cannot be dispensed from the cash dispenser, than the controller will capture the exception and trigger the specific adaptation action.
In this case, the adaptation startegy considered is handled by the **apply_config** instruction. This instruction will be applied to the requirement that contains the _NOA_ as key for the new reconfiguration.

```java

case APPLY_CONFIG:
	Map<String, String> newConfig = (Map<String, String>)action.getParams()[0];
	if (newConfig.containsKey(AtmRequirement.NOA.getName())) {
	displayNoCashPanel(5000);
	retryWithdrawal();
	}
	break;

```

The ```applyConfig()``` will be the method that _Zanshin_ farmework will use to communicate with the ATM Simulation.

```java

public void applyConfig(Long sessionId, Map<String, String> newConfig) {
	log.info("ATM Zanshin Controller received EvoReq operation from Zanshin: apply-config({0}) [session: {1}]", newConfig, sessionId);
	enqueueAdaptationAction(new AdaptationAction(AdaptationInstruction.APPLY_CONFIG, sessionId, newConfig));
}

```

In the model, the AR2, refers tho the goal `Detect cash amount`. This is a **Neverfail** AwReq and the adaptation strategy choosen is the _Reconfiguration Srategy_ and the algorithm applied _Qualia_. It has been identified a _Control Variable_, which is **NOA** (number of operators available). We assumed that the bank offers the possibility to assist its customers in case of help or support during their transactions. By default the **NOA** is set up to 1. Depending on the customer number the bank decides to increase the number of the operators, by affecting possitively the goal **g4** _Serve Customers_.
The upper bound of this CV is set up to 5, meaning that more than 5 operators will not affect any more the parent goal.
This relation is also defined in the ATM model along with the control variable definition.

```xml
<children xsi:type="atm:AR2" target="//@rootGoal/@children.0/@children.0">
      <condition xsi:type="it.unitn.disi.zanshin.model:ReconfigurationResolutionCondition"/>
      <strategies xsi:type="it.unitn.disi.zanshin.model:ReconfigurationStrategy" algorithmId="qualia">
        <condition xsi:type="it.unitn.disi.zanshin.model:ReconfigurationApplicabilityCondition"/>
      </strategies>
    </children>
  </rootGoal>
  <configuration>
    <parameters xsi:type="atm:NOA" type="ncv" unit="1" value="1" metric="integer"/>
  </configuration>
  <relations indicator="//@rootGoal/@children.12" parameter="//@configuration/@parameters.0" lowerBound="0" upperBound="5"/> 
```

So, when the customer is trying to withdraw an amount bigger than what can be dispensed, a new panel will show up,

![No cash panel.]((https://raw.github.com/wiki/sefms-disi-unitn/Zanshin/images/nocashpanel.png)
 
informing the customer that the cash dispenser is not charged properly and after that will ask if he/she wants to wait for an operator in order to successfully conclude the transaction (also informing him that it will happen within 3 minutes, as the workload for the customer could not be more than 3 minutes in the case of a withdraw operation).

![Wait for operator.]((https://raw.github.com/wiki/sefms-disi-unitn/Zanshin/images/waitforoperator.png)

If the customer should not wait, it can be possible to continue  with any other transaction. 

![Not wait for operator.]((https://raw.github.com/wiki/sefms-disi-unitn/Zanshin/images/notwaitforoperator.png)

In the case the customer decides to wait fot the operator, the cash will be successfully dispensed.
It is supposed that when the withdrawal fails for such reason, the bank sends a message to an operator. Than the operator will charge the dispenser manually and after that the customer retries the transaction and takes the receipt of the completed transaction. 

![Printed receipt.](https://raw.github.com/wiki/sefms-disi-unitn/Zanshin/images/Receipt-example.png)

























