Welcome to the trjproc wiki!

The following classes are included: (click on the links to view individual documents)  
1. class [[UtilityPackage(object)|UtilityPackage]]: 
    Utility function package.
2. class [[FileRead(object)|FileRead]]:
    Read Gaussian trajectory log file based on regex patterns and then do proper processing.
3. class [[ArrayTrim(object)|ArrayTrim]]:
    Trim the arrays read by FileRead according to how each type of data was printed out in Gaussian log files. This
    is necessary due to Gaussian trajectory log file routinely print out additional information at the start and/or the
    end of the whole calculation in a similar fashion as it would be for the actual time steps.
4. class [[MassRead(FileRead, ArrayTrim)|MassRead]]:
    Read multiple types of data from multiple log files and store them into numpy npz files after being trimmed
    according to how such type of data is normally printed out in Gaussian log files.
5. class [[TrjScreen(UtilityPackage)|TrjScreen]]:
    This is a bundle of tests: first test on Mulliken charges to detect very sudden fluctuations (mostly unphysical)
    during laser pulse; second test on total energy to detect very sudden jumps during and after laser pulse, such
    occurrence usually signifies an abrupt change of electronic state, which should be excluded from future
    calculations.
6. class [[FragGen(object)|FragGen]]:
    Generate rule string based on fragmentation for dissociation detection.
7. class [[DissociationDetect(UtilityPackage, FragGen)|DissociationDetect]]:
    This is a dissociation detection module based on distance matrix.
8. class [[AnalysisPackage(UtilityPackage)|AnalysisPackage]]:
    This is a package of numerous analysis methods.