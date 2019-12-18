# How to Build

First, follow the instructions to install the [IVCT Framework](https://github.com/dis-ivct-org/IVCT_Framework) if it is not already done. Make sure the compiled files are present on the local m2 repository as this project is dependent on them.

gradlew clean  
gradlew build  
gradlew install

The same steps then need to be performed for the Models & Encoders project, available at https://github.com/dis-ivct-org/Models-Encoders

Make sure your gradle files point to the correct path for open-dis libraries.
In TS_WeaponFireIntegrityChecker/TS_DisWeaponFireIntegrityChecker/TS_DisWeaponFireIntegrityChecker.gradle and TS_WeaponFireIntegrityChecker/DisWeaponFireSut/DisWeaponFireSut.gradle :

compile files ("\\YOUR_PATH_HERE\\openDis\\open-dis_4.16.jar")
compile files ("\\YOUR_PATH_HERE\\openDis\\dis-enums_1.1.jar")

 - It is important to copy and paste the TS/IVCT_Runtime contents to the IVCT_Framework/RuntimeConfig folder without overwriting.
 - Copy also the contents of TS\_WeaponFireIntegrityChecker/build/install/TS\_WeaponFireIntegrityChecker/ folder IVCT\_Framework\_RuntimeConfig/TestSuites/
 - Then set the rtiHostName in IVCT’s RuntimeConfig/WeaponFireAgent/TS_WeaponFireIntegrityChecker/TcParam.json
 - If you are using the SiSuT (Agent), then its RuntimeConfig/IVCTsut/WeaponFireAgent/resources/config/config.properties must be set with proper values.

The badge and the SuT information should have been copied from the TestSuite to the IVCT_Framework'S RuntimeConfig.