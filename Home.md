# Package Contents
The different folders contained in this project refer to different capabilities and features. Refer to this section for a description of each.

## WeaponFireAgent
Contains the SiSuT project. The list of published weapon fires comes from a .csv file referred in src/main/resources/config/config.properties. This project contains dependencies to the models-encoders project.

## RuntimeConfig
The folder RuntimeConfig contains the required configuration to run the testcases using the IVCT test runner. "Installing" the capabilities of this TestSuite is done by compiling and building the project and copying the resulting compiled files to the IVCT_Framework RuntimeConfig folder. The copied tests then become available for startup through the TestEngine when the proper configuration files (as .json) are also copied to the RuntimeConfig.
More information on this subject can be found in the wiki (https://github.com/dis-ivct-org/IVCT_Runtime/wiki)

## TS_WeaponFireIntegrityChecker
This project contains the main testing logic. This project contains dependencies to the models-encoders and msg134-ivct-framework projects.