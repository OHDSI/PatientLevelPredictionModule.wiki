
## Module Overview 

This repository is an OHDSI module to be used within Strategus for studies that include prediction model development. The modules used by Strategus contain R scripts (that wrap around an analysis package such as PatientLevelPrediction) and an renv.  When Strategus calls a module, it activates the renv and then runs the R script using settings that are in a study json file.   

## Creating JSON file for study to develop prediction models using the OMOP CDM

To see instruction for manually creating json files for network studies developing prediction models using Strategus see [here](https://github.com/OHDSI/PatientLevelPredictionModule/wiki/Instructions)

In the future we will have a UI that will create the json specification file.
