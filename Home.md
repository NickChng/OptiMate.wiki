# Optimate 

_Short abstract from COMP 2022 posted below_

_For help using the script, please see Instructions For Use_

**By Nick Chng, Kim Lawyer, Taran Braich and Lindsey Baker**

## Purpose

OptiMate is a Varian Eclipse script that automates the creation of planning and optimization structures like PTVs, PRVs, shells and overlap regions.  The primary goal of this quality improvement project is to improve planning efficiency and quality by reducing clicks and the associated opportunity for random human error. OptiMate is free to use and modify.

## Methods

OptiMate is launched from Eclipse once primary contours (CTVs, OARs) have been completed.  Templates are defined for sites, which list the structures to create, and the operations necessary to derive them from primary contours. Templates are text files and can be easily created or edited by end-users. Once a template is loaded, patient-specific adjustments can be made if needed. Supported instructions include any combination of margin creation, boolean operations, and cropping.  Contour accuracy and timing tests were conducted on a set of anonymized clinical data representing five treatment sites.

## Results
Head & Neck, Prostate, Brain, Lung, and Gyne templates were created for two centres within our institution.  All automatically generated structures were within 1% of the volume of the corresponding structure in the clinical benchmark, differences being primarily associated with differences in the use of low- vs high-resolution segments. The script was measured to take 5-15 seconds, depending on the number of generated structures. Based on a survey of dosimetrists, the script results in a reduction in planning time of approximately 15-30 minutes per case for an experienced planner. 

## Conclusions
Automation of this task represented a significant time-savings in our clinical workflows. Future quality improvement work will look at whether the tool reduces errors in settings like clinical trials in which stringent but unfamiliar contouring requirements may lead to manual errors.
 