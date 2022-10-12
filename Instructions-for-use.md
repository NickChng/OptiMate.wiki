# OptiMate – A derivative structure automation script for planning

Version 1.2.0.4  

<i>Instructions for using the script</i>
		
## Table of Contents
1.	Selecting a template
2.	Using the script
3.	Modifying structures and operations
4.	Template administration
	
## Instructions for use
### Selecting a template
* Open the patient, and pull in the structure set you wish to create optimization / derivative structures for.
* Start the script from the script menu, or your key in your selected keyboard shortcut. This will launch the OptiMate interface.  Verify that the current structure set is correct.
* Select a template.  Once one is selected, the list of structures to generate will automatically populate in the main window as shown below:
![OptiMate after loading a template](https://github.com/NickChng/OptiMate/blob/master/wiki/Optimate_main.png)
* Review the structure IDs in the Auto Structure column.  These are the names of the structures that will be created in the structure set when OptiMate runs.  
  * Each structure has a series of operators that are sequentially applied to create the final result.  
  * Some operators have an associated Target structure, which is the Eclipse structure that the operator acts on.  
  * The Target structure is automatically set if the template finds a matching structure in the active structure set. If not, the user will need to identify the correct one (or remove the operation) before the script will run. Removing operations is discussed further on.  
  * Note that a “target” in this context does not necessarily mean a clinical target like a PTV or GTV, it can be any structure.  
    * There are six supported operators, which act cumulatively such that each acts on the result of the previous operation
      * **Copy** : This is always the first operator, and makes a copy of the Target structure.  
      * **And** : This returns the overlap with the Target structure.  
      * **Or** : This returns the union or sum with Target structure.  
      * **Crop** : This crops the result back from the Target structure. This operator has two parameters:  
        * Additional crop margin (mm) : Used to increase the stand-off from the cropped structure.    
        * Internal crop : This crops back into the interior of the Target structure. Typically used where the Target is the external or body structure (e.g. trim PTV back from the skin).  
      * **Margin** : This applies a margin.  This structure has six parameters that allow for asymmetric margins:
        * A blank entry defaults to the value of the Uniform/Right margin! Enter zero if a zero margin is desired.
      * There is no limit to the number of operations, but there must be at least one (the copy instruction)
      * The **High Resolution** box can be clicked to ensure the output is a high resolution structure
        * Note that leaving this box unchecked does not guarantee a standard resolution structure, as the structure will automatically be converted to high resolution if any of its operations target a high resolution structure.

### Starting the script

When you are ready, the Generate Structures button in the bottom right corner will create all structures in the active template. 
* If the button has a flashing green border, you’re ready to go! 
* If the button has a red border, it indicates that there are one or more input errors to correct before the script can run.  These are generally highlighted in orange or red.
* The script may occasionally produce warnings while it runs, typically when Target structures are found to be empty.  In this case the script will complete and give you the opportunity to review the warnings by clicking on the status bar.

### Modifying structures and operations
* It may be necessary or desirable to make ad-hoc changes to the template.  This can be to introduce additional structures, or to adapt the template to the individual patient.
* No changes made in the OptiMate interface are permanent. If you make a mistake, the original template can be recovered by switching between templates or clicking the Reload Templates button.In general, inputs with errors are displayed in orange or red. They are usually due to the absence of template Target structures in the active structure set.
* Changing an operation: 
  * Operators can be changed using a pull-down menu
* Removing an operation: 
  * To remove an operation, click the “X” to the right of the operator selector as shown on the right. This may be necessary if the template calls for an operation where the Target is not defined (like an un-contoured OAR)
* Removing a structure:  
  * To remove a structure entirely, click the  “X” in the to the top left of the structure Id. 
* Adding an operation: 
  * If an additional operation needs to be inserted, this can be done by clicking the “…” button above the instruction where the insertion is desired:
* Adding a structure: 
  * Ad-hoc structures can be added by clicking the “+” button in the "Auto Structure" column header. Operations can then be added as described above.


### Template Administration
* Templates are stored as XML files in the Protocols folder.  You can access this by clicking the Open template folder button in the GUI.
* XML files can be edited with notepad, but a proper XML editor (such as Notepad++ or Visual Studio Code) is recommended

### XML Schema / Description
_Note: An XSD schema file is available in the Schema directory of the repository_
* OptiMateProtocol
  * This is the main element.  There is one of these for each template/protocol
* Editable Attributes
  * ProtocolDisplayName : The name of the protocol that will be displayed in the GUI.
* OptiStructures
  * This is a child of the OptiMateProtocol element
  * This contains an unlimited number of child OptiStructure elements
* OptiStructure
  * This is a child of the OptiStructures element.  There is one of these for each structure created by the script
  * This element contains an unlimited number of child Instruction elements
  * Editable Attributes
    * StructureId: The name of the structure to be created
    * isHighResolution: Whether the final structure should be converted to high resolution.  Note that if any component structure used to create this is high resolution, the final structure will be high resolution as well
    * Type : The DICOM type to use if the structure is being created de novo.  Note that if you want the structure to have a particular colour, it’s best to pre-create this in Eclipse using the structure set templates.  Otherwise the colour is defined by the DICOM type.  See Eclipse for available DICOM types.
    * BaseStructure : This is the structure from which the script starts creating the opti structure.  The script will copy the base structure into the opti structure before applying any of the subsequent operations.
* Instruction
  * Editable Attributes
  * Operator : This is the operation that is performed on the target structure, options are crop, and, or, margin, and subfrom
  * DefaultTarget : This is the target structure of the operation.  The script will attempt to find this structure in the structure set when the script is lauched.  If it is not found, the user will have to find it themselves.
  * OperatorParameter :
    * For margin, OperatorParameter  is the uniform/right  margin in millimeters.  Positive values are external margins, negative values are internal margins.  
      * OperatorParameter2 is the Ant margin
      * OperatorParameter3 is the Inf margin
      * OperatorParameter4 is the Left margin
      * OperatorParameter5 is the Post margin
      * OperatorParameter6 is the Sup margin
      * For crop, OperatorParameter is the distance in millimeters to crop back from the target.  For a simple subtraction of the target, use a value of “0”.  To step back 5 mm, use “5”.  To crop back from the outside of a target, for example if trying to crop back from the outside of the body, set OperatorParameter2 to “true”

#### Template Example	
* In the example XML protocol below (“ExampleTemplate”), two optimization structures are created, a “PTV_sum” and a “MandibleInPTV”.  
* The “PTV_sum” is created first.  
  * Note that the “copy” operator is applied implicitly by copying the base structure (“PTV_70”) into the “PTV_sum” shell.
  * The first Instruction element is an “or” operator, which joins the structure with the PTV_63. The cumulative result is now the sum of the “PTV_70” and “PTV_63”
  * The second Instruction element is another “or” operator, which joins the result of the first operation with the “PTV_56”. 
* The “MandibleInPTV”, is then created, using the “PTV_sum” generated in the first step as a base structure
* This structure only has on subsequent instruction, which is an “and” to return the intersection of the “PTV_sum” and the “Mandible” structure.

 



