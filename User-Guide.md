Welcome to the ca_wizard_mechanical user guide! This guide is intended to make you familiar with the basic workflow of a comm-file generation with ca_wizard_mechanical for code_aster.
The whole process is quite intuitive, so not a lot of explaining should be necessary and I will keep it brief. When setting up ca_wizard_mechanical for a comm-file generation you will just work through all tabs left to right.
# Names
You will start off with the names tab. Here you’ve got to enter all group names of the mesh that you will need and select their type.
  
![name tab](https://github.com/kaktus018/ca_wizard_mechanical/blob/master/wikiImages/names.png)  
  
Click the button “Add name”, enter the name of the group and select its type. Hit return or click the “Apply”-button.
# Analysis
Next comes the analysis tab. Select which type of analysis you want to carry out. The number of time steps specifies how many solutions code_aster will compute. All loads and restraints will be linearly increased with each time step from zero to their max. value. If you check “ramp down as well” they will also be decreased down to zero again. This will allow you to view a neat animation of the behavior of the structure under zero load and up to the max. values. For the non-linear solver of code_aster the right number of time steps is important to obtain convergence.
  
![analysis tab](https://github.com/kaktus018/ca_wizard_mechanical/blob/master/wikiImages/analysis.png)  
  
Specify the remaining solver parameters and head over to the materials tab.
# Materials
ca_wizard_mechanical comes with a material library (matLib.xml). You can change properties of existing materials or add your own material definition to it. Currently all materials are assumed to have an isotropic linear elastic behavior (ELAS).  
Click the “Add”-button to add a material assignment. Select to which mesh group (volume) you want to assign it to and select the material. Finally click “Done”. To edit an assignment simply click on the name of the assignment in the list, modify it and click “Done” again.
  
![materials tab](https://github.com/kaktus018/ca_wizard_mechanical/blob/master/wikiImages/materials.png)  
  
Repeat this process for all assignments you want to make.
# Node joints
3D structures do not have rotational DOFs in code_aster. This means you will not be able to directly apply torques or twist the structure by a restraint. However, you can use a discrete element to work around this limitation. Such a 0D discrete element does indeed have rotational DOFs and thereby torques or twist angles can be assigned to it. code_aster is then able to connect this discrete element to the rest of the mesh with a rigid connection. To do so, you will need the following groups in your mesh:  
* a group containing a single node (the discrete element),  
* a group containing this single node and nodes of the 3D structure (those will be rigidly connected), in ca_wizard_mechanical referred to as a “node joint group”.  

If this is new to you, how about you take a look at this (rather old) tutorial: http://caelinux.org/wiki/index.php/Contrib:Claws/Code_Aster/10_x_cases/torque  
The single node will be connected to the “environment” with a certain stiffness for all DOFs. This allows you to attach springs to the 3D structure.
  
![node joints tab](https://github.com/kaktus018/ca_wizard_mechanical/blob/master/wikiImages/nodeJoints.png)  
  
Again, create all node joints and don’t forget to click “Done” for each one.
# Restraints
Next, assign all your restraints. If you do not want to lock a certain DOF, just leave the corresponding input field blank. code_aster is also able to integrate the reactions at the restraints (forces and moments applied to the structure by this restraint). The moments have to be integrated around a certain point. If you intend to compute the reactions make sure the coordinates are properly set.
  
![restraints tab 1](https://github.com/kaktus018/ca_wizard_mechanical/blob/master/wikiImages/restraints.png)  
  
ca_wizard_mechanical can also apply the rotation matrix to the restraint. To do so, check “Apply rotation matrix via Python function”. What will happen then is that code_aster will use the rotation matrix (implemented by a Python function) to compute the displacement of every single node. The advantage of doing so is obviously that you can apply rotations to the structure without the need to use a discrete element. You can also choose to only apply the rotation to one or two dimensions which means that only one or two DOFs will be locked by the restraint. In the image below you can see a setup with a surface that is twisted around the y-axis and is only restrained in x (y and z DOFs free). However, such a restraint will only be valid for very small rotations. Know what you are doing!
Be aware that EFICAS will delete the python functions from your comm-file. So don’t use this feature if you intent to modify the file with EFICAS.
  
![restraints tab 2](https://github.com/kaktus018/ca_wizard_mechanical/blob/master/wikiImages/restraintsPython.png)  
  
# Loads
By now you should know how the create assignments in ca_wizard_mechanical. Do the same for all your loads. The image below shows a force applied to an edge.
  
![loads tab](https://github.com/kaktus018/ca_wizard_mechanical/blob/master/wikiImages/loads.png)  
  
If you are new to code_aster be aware of the dimensions of the force definitions. “Force on Face” would be force per area, “Force on edge” would be force per length and “Force on node” would be the absolute value for each node.
# Contacts
For a non-linear analysis you can define one or more contacts. To do so, head over to the contacts tab. First you will need to set the global settings. After that, again create all assignments. For more information about contacts and what settings you should use, take a look at the [official user guide for contacts](http://code-aster.org/doc/v12/en/man_u/u2/u2.04.04.pdf) in the code_aster documentation (U2.04.04).
  
![contacts tab](https://github.com/kaktus018/ca_wizard_mechanical/blob/master/wikiImages/contacts.png)  
  
# Thermal
To apply a temperature field to the structure you have two options in ca_wizard_mechanical. You can either set a constant temperature difference or you can use the solution of the temperature field from a previous code_aster thermal simulation. For the latter, use ASTK to add the result file containing the temperature to the export-file and assign it the same UNITE as specified in ca_wizard_mechanical. T0 would be the reference temperature (at which no thermal strains will occur).
  
![thermal tab](https://github.com/kaktus018/ca_wizard_mechanical/blob/master/wikiImages/temperatures.png)  
  
# Results
On the results tab check all quantities you want to compute and for what subdomain (volume) of the mesh you want to do this.
  
![results tab](https://github.com/kaktus018/ca_wizard_mechanical/blob/master/wikiImages/results.png)  
  
# Files
On the last tab you can now generate the comm-file, but you also have some other options. First, set the working directory to the location, where code_aster will create the output files. The study name has to match the one of the output files (the study name you specified in the Aster module of Salome-Meca). Next, it is wise to save the current setup. You might want to modify it later without the need to go through the whole process of setting ca_wizard_mechanical up again for the same study. To do so, click on “Save” and choose location and filename.  
Once you are done with all assignments, you can go ahead and click “Create comm-file”. By doing so, ca_wizard_mechanical will check that all relevant inputs are numeric and assigned to a valid mesh group. After that, the comm-file is generated and you can specify the location and filename to save it.  
Furthermore, you can use the following functions:  
* “Delete Files”: Deletes all code_aster files in the working directory with the specified study name except for the comm-file. This comes in handy when a first code_aster run fails as starting it again from Salome-Meca V2016 is not possible (at least on two different machines of mine).  
* “Open mess-file”: Opens the mess-file with the default text editor.  
* “Open resu-file”: Opens the resu-file with the default text editor.  
* “Export reactions to csv”: Extracts the reactions at restraints from the resu-file and saves them in a CSV-file.  
* “Show errors/alarms”: Extracts all error and alarm messages from the mess-file and shows them chronologically. You will also have the option to open Google Translator in your default web browser and translate the messages to English.
  
![files tab](https://github.com/kaktus018/ca_wizard_mechanical/blob/master/wikiImages/files.png)  
  