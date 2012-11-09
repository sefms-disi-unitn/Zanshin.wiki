_Zanshin_ is provided as an Eclipse project containing several OSGi (Equinox) bundles (the ones whose names start with `it.unitn.disi.zanshin`) and two regular Java projects (`zanshin-remote`, which provides the Remote API through which external systems can connect to Zanshin, and `zanshin-simulations`, which provides a console through which some simulations can be ran). Each folder in the root of the repository is a different Eclipse project.

We do not yet provide a binary distribution of _Zanshin_. As such, to download the framework (either to use it or to contribute to the project), you should install *Eclipse Juno for RCP developers* and use its Git support (EGit, installed by default) to clone the repository. Note this project is being developed with Java 7, so a JDK for that version of Java is also required.

The following sections describe the steps to downloading _Zanshin_ into your computer.


Installing the Tools
--------------------

As previously mentioned, you will need the *Eclipse IDE* to run _Zanshin_. Visit the Eclipse project's [download page](http://www.eclipse.org/downloads/) and download *Eclipse for RCP and RAP Developers*. Once the download finishes, unpack the file you just downloaded somewhere in your file system and open the `eclipse` (`Eclipse` on the Mac OS) executable.

Once running, install *EMF - Eclipse Modeling Framework SDK* from the Juno repository. To do that, follow these steps:

1. Click on the menu _Help -> Install New Software_;
2. Select _Juno - http://download.eclipse.org/releases/juno_ from the _Work with:_ field and wait for the list below to load;
3. Expand the _Modeling_ category and select the item _EMF - Eclipse Modeling Framework SDK_;
4. Click _Next >_ and follow the Wizard until EMF is installed, restarting Eclipse at the end.

Once EMF is installed, the final pieces of software required are the *AspectJ Development Tools* and the *Equinox Weaving SDK*. To install these, visit the [AJDT website](http://eclipse.org/ajdt/downloads/) to obtain the Update Site URL and perform a procedure similar to the one used to install EMF, but using the AJDT Update Site URL instead of the Juno repository.

At the [AJDT website](http://eclipse.org/ajdt/downloads/), make sure you use the _Eclipse 3.8 and 4.2 Update Site URL_ that is under the _AJDT 2.2 release builds for Eclipse 4.2 and 3.7_ section of the page. The item _AspectJ Development Tools_ should be inside a category with the same name, whereas _Equinox Weaving SDK_ should be found under the _Other AJDT Tools_ category.

Finally, after everything is installed, you should update your Eclipse installation to make sure everything is compatible with the versions used in _Zanshin_: click on the menu _Help -> Check for Updates_ and follow the wizard to install whatever is proposed by the IDE. Note that part of AJDT is also updated, so it's important you do this after everything is installed.


Downloading _Zanshin_
---------------------

Once all the necessary tools have been installed and Eclipse has been restarted, follow these steps to download _Zanhsin_ to your Eclipse workspace:

1. Click on the menu _File -> Import..._;
2. Under the category _Git_, select the _Projects from Git_ item and click _Next >_;
3. In the _Select Repository Source_ page of the wizard, select _URI_ and click _Next >_;
4. In the _Source Git Repository_ page, fill in the _URI_ field with the address of the _Zanshin_ repository here at Github. Three URIs are provided at the [project's home page](https://github.com/sefms-disi-unitn/Zanshin). If you're not a developer of the [sefms-disi-unitn group](https://github.com/sefms-disi-unitn/), you should use the _Git Read-Only_ version. If you're a member, you should use one of the other two URIs and provide your authentication information (preferably authenticating using a [generated SSH key](https://help.github.com/articles/generating-ssh-keys)). Click _Next >_;
5. In the _Branch Selection_ page, check the branches you'd like to download. If you're a developer, you should download all branches, otherwise just the _master_ branch suffices. Click _Next >_;
6. In the _Local Destination_ page, specify the directory to which _Zanshin_ should be downloaded (the default value might be already good enough) and click _Next >_;
7. In the _Select a wizard to use for importing projects_, select the _Import existing projects_ option and click _Next >_;
8. Finally, in the _Import projects_ page, see that all projects from the _Zanshin_ repository are checked and click _Finish_ so Eclipse will download all the source code and place them in your workspace as plug-in and Java projects.
