The TestSuite performs three different test methods, all called by a single Testcase file. The different methods verify different elements of the Weapon Fires listed in the .csv file.

- EventIdentifier: The testcase verifies that each interaction from the FAD finds a match in ID with the discovered weapon fires.
- Integer and String Parameters: The testcase verifies that each ID-matched interactions present the same information regarding the integer-based and string-based parameters (i.e.: fuseType, munitionObjectIdentifier)
- Spatial Values Parameters: The testcase verifies that each ID-matched weapon fires present the same Spatial information. The spatial parameters are floating point numbers such as fireControlSolutionRange and firingLocation.

NOTE: As a WIP, the initialVelocityVector creation from .csv files is not yet fully ready and verified. Making sure the conversion from heading, elevation angle and speed to an X,Y,Z vector is properly done without introducing noticeable errors is of paramount importance. The result of the integrity check of this parameter is therefore not included in the final verdict.

# Requirement 
The use of weapon fire PDUs described by the GRIM-RPR FOM. 

The SuT and the IVCTtest use the same scenario document and are both connected to the same federation. The SuT has the capability to create the weapon fire interactions as requested in the .csv scenario.

The environment variable IVCT\_CONF must point to the RuntimeConfig folder.

# TestCase

The TestCase flow is as follows: 

## Precondition
The SuT needs to connect to the federation and publish every weapon fire in the scenario document in the period the IVCT Framework is listening. The Simulated System under test does the following steps before the execution of the test: 

## Test Steps

### The Sut steps
The SuT should do the following operation. For development purposes only, a Simulated System Under Test (SiSut) called WeaponFireAgent executes the following steps based on configuration added in the RuntimeConfig/IVCTsut folder.

1. The SuT connects to the DIS federation.
2. The SuT reads the scenario document and when a key is pressed, publishes the generated weapon fire PDUS listed in the .csv file.

### The main test steps
The test flow is  the same for each testCase and is described in the following diagram:

1. Operator starts the TestSuite using the GUI or the UI then the TestEngine executes the testcase.
2. TestEngine starts listening to FirePDUs for 10 seconds. 
3. TestEngine receives the Weapon Fire interactions sent by the SuT.
4. TestEngine reads the scenario document and validates that all the weapon fires received respect the scenario document.
5. Enact judgment.

------

SiSut : Simulated System Under Test provided as WeaponFireAgent in the repository.  
Sut : System Under Test