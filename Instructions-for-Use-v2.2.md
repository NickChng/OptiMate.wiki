# OptiMate – A derivative structure automation script for planning

Version 2.2  

<i>Instructions for using the script</i>
		
## Table of Contents
1.	Selecting a template
2.	Generating Structures
3.	Modifying structures and operations
4.	Personal templates
5.	Template administration

## Instructions for use
### 1. Selecting a template
* Open the patient, and pull in the structure set you wish to create optimization / derivative structures for.
* Start the script from the script menu, or your key in your selected keyboard shortcut. This will launch the OptiMate interface.  Verify that the current structure set is correct.

![Optimate_interface](https://github.com/user-attachments/assets/c332f364-3c0c-4a9d-87a4-16851b354886)

* Select a template using the pull-down menu, or open a personal template. Once selected, a list of template structures will automatically populate in the main window as shown below: 

![structure_mapping](https://github.com/user-attachments/assets/b231ddb9-3201-4775-9fb4-22ed1df4b2a9)

* The template structures are used to reference contours in Eclipse for operations and are mapped to Eclipse structures 
* The warning icon suggests that the structure is not contoured or does not exist in Eclipse, so it can be deleted or mapped to a different structure by clicking on the dropdown next to that structure. 
* Additional template structures can also be added. To add a new template structure, click on the “+” sign button. A new structure will be added to the list. The name can be edited and the structure can be selected from the drop-down menu. 
* Template structures can also be imported from Eclipse by clicking on the Import button in the Template Structures header. This will open a pop-up that allows the user to select additional contours as needed. Once imported, they will appear below the list of pre-populated structures. 

![templateStructures_import](https://github.com/user-attachments/assets/a8e76fa1-30db-4344-b043-4773e98662cb)

### 2. Generating Structures
*  Next, click on the “Generated Structures” tab to open up the workspace. A list of protocol specific opti-structures will populate based on the template structures shown previously. 

![generate_structures](https://github.com/user-attachments/assets/83e5afbb-6bdb-4e40-a55c-bc95fa0f3f4e)

*  To see how each structure is created, the user can select the pencil icon on each individual structure or in the Generated Structures header to see all the instructions for all of the structures.  

![operator_interface](https://github.com/user-attachments/assets/0e1d0386-40bc-4f15-ae0b-fd01e3667d1d)

* Each structure has a series of operators that are sequentially applied to create the final result. 
* Some operators have an associated Target structure, which is the Eclipse structure that the operator acts on.  
  * The Target structure is automatically set if the template finds a matching structure in the active structure set. If not, the user will need to identify the correct one (or remove the operation) before the script will run. Removing operations is discussed further on. 
  * Note that a “target” in this context does not necessarily mean a clinical target like a PTV or GTV, it can be any structure. 
  * The Target structure is selected from the structures in “Structure Mapping” tab. 
* There are thirteen supported operators, which act cumulatively such that each acts on the result of the previous operation. 
  * **High Res**: This ensures the output is a high resolution structure (This operator must be first if used) 
  * **Low Res**: This ensures the output is a low resolution structure (This operator must be first if used) 
  * **Margin**: This applies a symmetric margin.  The Margin Type drop-down allows the user to specify whether it is an inner or an outer margin.
![margin](https://github.com/user-attachments/assets/e8fd5954-60dc-4a62-a0e8-ebb92708dfc6)

  * **Asym.Margin**: There are six parameters that allow for asymmetric margins.
    * Note: A blank entry defaults to the value of the Uniform/Right margin!
![asym_margin](https://github.com/user-attachments/assets/818338f5-9f47-4e09-92d3-01224060175b)

  * **Or**: This returns the union or sum of that structure with the Target structure. 
  * **And**: This returns the overlap region between the structure with the Target structure. 
  * **Crop**: This symmetrically crops the result back from the Target structure. This operator has two parameters 
    * Iso. Offset (mm) : Used to increase the stand-off from the cropped structure 
    * Internal crop: This crops back into the interior of the Target structure. This is typically used where the Target structure is the external or body structure (e.g. to trim PTV back from the skin).  
![crop](https://github.com/user-attachments/assets/cacd0036-81e1-410b-b053-252c8b9916b7)

  * **Asym.Crop**: This crops the result back from the Target structure with specified directions. This operator has six parameters. There is also the option to perform an internal crop.   
![asymCrop](https://github.com/user-attachments/assets/cf3a6fe4-fe95-4e13-a3cb-f5d24b3f6a52)

  * **Sub**: This subtracts a specified structure from the Target structure. 
  * **Sub From**: This takes the structure created thus far and subtracts it from another structure. It can be thought of removing the overlap region from the structure. An example of this would be creating a skin rind where there is a margin reduction of the body contour and that is subtracted from the body contour, leaving behind the rind.
  * **Convert Dose**: This converts the structure to an isodose contour of the given percentage. There is an option to have this displayed in absolute dose.  
  * **Partition**: This splits the structure into another structure with a sup bound and inf bound.  
![partition](https://github.com/user-attachments/assets/8a30a0b4-2110-4db6-a690-4f33ca8601f7)

  * **Set HU**: This sets the selected contoured areas to specified Hounsfield Units (HU). 
* There is no limit to the number of operations that can be performed, but there must be at least one (the “Or” instruction) 

#### Creating the Structures
* When ready, click the **Generate Structures** button in the bottom right corner to create all structures in the active template. Structures are created from top to bottom. 
* If the button has a flashing green border, you’re ready to go! If the button has a red border, it indicates that there are one or more input errors to correct before the script can run. These are generally shown with a warning symbol.  
![generateStructures_green](https://github.com/user-attachments/assets/9243d432-701d-4055-a766-7d5a77eba4ed)
![generateStructures_orange](https://github.com/user-attachments/assets/ef01e2ef-b829-4e29-8955-b78cd6652e02)

* The script may occasionally produce warnings while it runs, typically when Target structures are found to be empty.  In this case, the script will complete and provide the opportunity to review the warnings by clicking on the status bar. 

![script_warnings](https://github.com/user-attachments/assets/5bf81f31-de5d-4905-8400-b5f00b9e7c5e)

### 3. Modifying Structures and Operations
* It may be necessary or desirable to make ad-hoc changes to the template.  This might be to introduce additional patient-specific structures, or to remove instructions related to structures that are not relevant to a particular patient. 
* Note that any changes made in the OptiMate interface are **not permanent**. If a mistake is made, the original template can be recovered by switching between templates. 
* **Changing an operation**: Operators can be changed using the pull-down menu next to each instruction. 
* **Removing an operation**: To remove an operation, click the “X” to the right of the operator selector as shown on the right.  
![remove_operation](https://github.com/user-attachments/assets/2fb3aae7-bbed-4f86-a8cf-3f10ab2f730b)
  
* **Adding an operation**: If an additional operation needs to be inserted, this can be done by clicking the “…” button in the instruction above where the insertion is desired.  
![adding_structures](https://github.com/user-attachments/assets/4ce465dd-ead6-4455-9685-4cf9bce77e53)

* Each Generated Structure has additional structure options that can be accessed by clicking on the gear icon underneath the Edit Structure (pencil) icon.  
  * _Clearing pre-exisiting contours before the first instruction_ will clear the structure if it already exists. 
  * _Manage clean-up (deletion) after all structures are made_ has the options of _None_, _If Empty_, or _Always_. 
  * The user can _Choose whether the set Colour_ option _overwrites the pre-existing colour_. 
  * _Set Colour_ allows the user to set the colour of the generated structure 
  * _Structure Code_: The user can set the Eclipse structure code from the pull-down menu for the generated structure 

![structure_options](https://github.com/user-attachments/assets/ea125af3-5a30-42d1-a8da-ac9add51cbfc)

### 4. Personal Templates
* Any modifications to an existing template or templates created from a Blank template can be saved as personal templates. 
* To save a personalized template, click on the Save as personal button near the top right of the GUI. A pop-up will open to prompt the user to give the template a name. 
* These personalized templates are saved to user specific directory and kept separate from the protocol library, which lives in a public folder. If the user then selects a personalized template from the Select template drop-down menu, the template will have the ‘(p)’ prefix to indicate a private template. These templates will only be available for the user.  

![personal_templates](https://github.com/user-attachments/assets/221486c4-8e67-42ca-954d-d6e41e2bdede)

* Should a user wish to publish their template, it would need to go through an approval process from the local OptiMate administrator to have it moved to the Public folder. 
* Users can also view their personal templates. Clicking on the View personal templates button will open a window that lists all personalized templates. Clicking on a template will open it in Notepad, so that users can see the xml code. 

### 5. Template Administration
* Templates are stored as XML files in the Protocols folder.  You can access this by clicking the Open template folder button in the GUI.
* XML files can be edited with notepad, but a proper XML editor (such as Notepad++ or Visual Studio Code) is recommended
* An OptimateConfig.xml is needed to point to the directories of the Public access Protocol folders and private user folders. 

#### XML Schema / Description
_Note: An XSD schema file is available in the Schema directory of the repository_
* `OptiMateProtocol`
  * This is the main element.  There is one of these for each template/protocol
  * Editable Attributes
    * `ProtocolDisplayName`: The name of the protocol that will be displayed in the GUI.
* `OptiStructures`
  * This is a child of the `OptiMateProtocol` element
  * This contains an unlimited number of child `OptiStructure` elements
* `OptiStructure`
  * This is a child of the `OptiStructures` element.  There is one of these for each structure created by the script
  * This element contains an unlimited number of child `Instruction` elements
  * Editable Attributes
    * `StructureId`: The name of the structure to be created
    * `isHighResolution`: Whether the final structure should be converted to high resolution.  Note that if any component structure used to create this is high resolution, the final structure will be high resolution as well
    * `Type`: The DICOM type to use if the structure is being created de novo.  Note that if you want the structure to have a particular colour, it’s best to pre-create this in Eclipse using the structure set templates.  Otherwise the colour is defined by the DICOM type.  See Eclipse for available DICOM types.
    * `BaseStructure`: This is the structure from which the script starts creating the opti structure.  The script will copy the base structure into the opti structure before applying any of the subsequent operations.
* `Instruction`
  * This is a child of the OptiStructure element. There can be an unlimited number of Instruction elements. 
  * Editable Attributes
    * `Operator`: This is the operation that is performed on the target structure, options are crop, and, or, margin, and subfrom
    * `DefaultTarget`: This is the target structure of the operation.  The script will attempt to find this structure in the structure set when the script is lauched.  If it is not found, the user will have to find it themselves.
    * `OperatorParameter`:
      * For margin, `OperatorParameter` is the uniform/right  margin in millimeters. Positive values are external margins, negative values are internal margins.  
        * `OperatorParameter2` is the Ant margin
        * `OperatorParameter3` is the Inf margin
        * `OperatorParameter4` is the Left margin
        * `OperatorParameter5` is the Post margin
        *  is the Sup margin
      * For crop, `OperatorParameter` is the distance in millimeters to crop back from the target. For a simple subtraction of the target, use a value of “0”. To step back 5 mm, use “5”. To crop back from the outside of a target, for example if trying to crop back from the outside of the body, set `OperatorParameter2` to “true”

#### Template Example	
* In the example XML protocol below (“ExampleTemplate”), two optimization structures are created, a “PTV_sum” and a “MandibleInPTV”.  
* The “PTV_sum” is created first.  
  * Note that the “copy” operator is applied implicitly by copying the base structure (“PTV_70”) into the “PTV_sum” shell.
  * The first Instruction element is an “or” operator, which joins the structure with the PTV_63. The cumulative result is now the sum of the “PTV_70” and “PTV_63”
  * The second Instruction element is another “or” operator, which joins the result of the first operation with the “PTV_56”. 
* The “MandibleInPTV”, is then created, using the “PTV_sum” generated in the first step as a base structure
* This structure only has on subsequent instruction, which is an “and” to return the intersection of the “PTV_sum” and the “Mandible” structure.
* If a schema is used, the Schema location should be included in the OptiMateProtocol tag as an attribute. 
 
![template_example](https://github.com/user-attachments/assets/5cbf6a67-219e-4d64-b781-8df56d2fb3c5)

