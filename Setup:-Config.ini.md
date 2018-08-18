* Locate the configuration file located in "..\sts_run_history_analyzer\config.ini"
* Change the value for the "TargetPath=" variable to the location where the character folders are stored
  * Example: TargetPath = C:\Steam\steamapps\common\SlayTheSpire\runs
* [Optional] Update the "CharactersToInclude=" to include characters you want to see information on
  * Example: CharactersToInclude = DEFECT,THE_SILENT,IRONCLAD
  * Note: Naming of the CharactersToInclude values should match the name of the characters folders specified in the value for the TargetPath
* Set values (True or False) under the [PRINT_ALL_RUNS] or [PRINT_SINGLE_RUN] section that you wish to see information on
  * Example: WinLostRecords = False