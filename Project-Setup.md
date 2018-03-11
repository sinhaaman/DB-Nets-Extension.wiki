There are two branches in the repository
1.  [master](https://gitlab.inf.unibz.it/Aman.Sinha/CPN_Aman/tree/master) branch - contains the project for modelling, execution and simulation of DB-nets.
2.  [spate_space](https://gitlab.inf.unibz.it/Aman.Sinha/CPN_Aman/tree/state_space) branch - contains a rough idea for generating state space (JAVA code for DFS) using CPN Tools.

In this wiki page, we follow the set-up steps for the [master](https://gitlab.inf.unibz.it/Aman.Sinha/CPN_Aman/tree/master) branch. The same set-up procedure can be applied to the [spate_space](https://gitlab.inf.unibz.it/Aman.Sinha/CPN_Aman/tree/state_space) branch.

To set up the project, you can use any IDE, however, we use [eclipse](https://www.eclipse.org/downloads/) IDE.

In order to build the project, download the required submodules from http://cpntools.org/download . At the bottom of the [mentioned page](http://cpntools.org/download), one can download the source code written in ML. However, if one wants to use the JAVA APIs, please refer [Access/CPN](http://cpntools.org/accesscpn).
 
The code is in the [CPN_Tools_Code](https://gitlab.inf.unibz.it/Aman.Sinha/CPN_Aman/tree/master/CPN_Tools_Code) directory. Download the code from the directory and place it in parallel with the required submodules.

**Steps to set up the project:**

1. Create a workspace from your IDE.
2. Download the code from the [CPN_Tools_Code](https://gitlab.inf.unibz.it/Aman.Sinha/CPN_Aman/tree/master/CPN_Tools_Code) directory. If you have downloaded as a zip then import it as a zip.
3. Go to [Access/CPN](http://cpntools.org/accesscpn), and follow the steps to download the other submodule.
4. We encourage developers to download all the modules of [Access/CPN](http://cpntools.org/accesscpn), and for the simulator, the minimum required modules are:
   1. org.cpntools.simulator.extensions
   2. org.cpntools.simulator.extensions.launcher
   3. org.cpntools.accesscpn.model.tests ( optional but **highly** recommended to understand the unit test and modules)
   4. Include all the projects mentioned in the class paths of the above projects.
5. In the build path of the org.cpntools.simulator.extensions.launcher project, add [extension.dbnets](https://gitlab.inf.unibz.it/Aman.Sinha/CPN_Aman/tree/master/CPN_Tools_Code/extension.dbnets) project as a project dependency.
6. After setting up the extension on your IDE, in the build path of the project [extension.dbnets](https://gitlab.inf.unibz.it/Aman.Sinha/CPN_Aman/tree/master/CPN_Tools_Code/extension.dbnets), add the paths to the external jar files, i.e., JAR files which are mentioned in the [CPN_Tools/extension.dbnets/external_jars](https://gitlab.inf.unibz.it/Aman.Sinha/CPN_Aman/tree/master/CPN_Tools_Code/extension.dbnets/external_jars) folder.
7. Clean all the projects.
8. Close CPN Tools (if already opened).
9. Run Launcher in the run configuration. This will run the CPN Tools extension server.
10. Make sure that the desired extension is running in the extension server (sometimes hidden at the bottom right side in the windows taskbar).

In order to know the extension development with CPN Tools please follow the tutorials on https://westergaard.eu/category/tutorials/

In order to know how to model and execute DB-nets in CPN Tools, click [here](Using extension).