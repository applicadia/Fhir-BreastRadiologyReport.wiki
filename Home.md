# Welcome to the Fhir-BreastRadiologyReport

## Purpose
This purpose of this project is to create set of FHIR (https://www.hl7.org/fhir/overview.html) resources and a FHIR implementation guide (IG) to define a FHIR Breast Radiology Report.
These FHIR artifacts will allow medical mammograph reports to be sent, stored and queried in FHIR.

## Tooling
The project is built using the ModelLabs (https://www.modelinglab.org/) graphical modelling UI for capturing user requirements which is then converted to CIMPL (https://github.com/standardhealth/shr-cli/wiki)to generate the FHIR resources and Implementation Guide Artifacts.

## Directory Structure

## Templates
Templates files that are used to control the conversion from Model Labs data to CIMPL are stored here.

### Working
Working data that is checked in during the debug and development process only. This data allows us to check what gets changed as we modify the development process, and will be removed before we go live.

### CIMPL/Generated
CIMPL files generated from Model Lab are stored here. 

### CIMPL/Manual
CIMPL files that are generated manually are stored here.

### CIMPL/Pages
Someday HTML IG pages will be stored here.

### CIMPL/spec
CIMPL Objective FHIR base files are stored here. These files are copied from the CIMPL project (https://github.com/standardhealth/shr_spec) and have not been modified in any substantive way.