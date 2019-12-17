This TestSuite (TS) validates the integrity of Weapon Fire Interactions published by a System under Test (SuT). The information validated is based on a shared predefined scenario between both the IVCT_TestEngine and the SuT, created through a .csv file. The currently in use scenario describes multiple weapon fires created by random parameters.

These weapon fires are to be created by a SuT and published to a DIS system. The IVCT system needs to be listening when the SuT sends these interactions. 

Since the timing of sending and receiving PDUs is so important, the TestSuite when started will listen for any incoming interaction for a duration of 10 seconds. During this time, the SuT must send its interaction.

To alleviate the additional work of such a workflow, the TestSuite is comprised of a single TestCase rather than three separate ones as is in the HLA's TS_EntityIntegrityCheck (Checking ID, attributes and spatial variables). Three separate testcases would require three different timers with three different button presses so each testcase properly receives a set of weapon fires to check. The WeaponFireIntegrityChecker's BaseModel still contains three different methods to verify the different elements but they are all called by a single testcase.

These testing methods take the interactions gathered through DIS to then be compared with the information present in the selected csv file. If all parameters are the same, then the TestSuite will give a pass rating to the SuT.