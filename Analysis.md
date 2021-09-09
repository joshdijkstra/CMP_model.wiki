This page describes how to use the analysis package for results.

# Setting up the Analysis


From the main directory move into the analysis folder with command
```
cd analysis
```
From here the [following file][following file] will run the analysis program so long as simulation has produced the `DAOD_PASSTHR.DAOD.root` file in the simReco folder and the files have been configured for your own lxplus machine:

```
#!/bin/bash
mkdir -p  build run source
cd build
acmSetup --sourcearea=../source AthAnalysis,21.2.35
acm new_skeleton Analysis
rm ../source/Analysis/share/AnalysisAlgJobOptions.py
rm ../source/Analysis/src/AnalysisAlg.cxx
rm ../source/Analysis/src/AnalysisAlg.h
rm ../source/Analysis/CMakeLists.txt
cp ../../simReco/DAOD_PASSTHR.DAOD.root ../source/DAOD_PASSTHR.DAOD.root
cp ../CMP_Files/AnalysisAlgJobOptions.py ../source/Analysis/share/AnalysisAlgJobOptions.py
cp ../CMP_Files/MyPackageAlg.cxx ../source/Analysis/src/AnalysisAlg.cxx
cp ../CMP_Files/MyPackageAlg.h ../source/Analysis/src/AnalysisAlg.h
cp ../CMP_Files/CMakeLists.txt ../source/Analysis/CMakeLists.txt
acm compile
cd ../run
athena ../source/Analysis/share/AnalysisAlgJobOptions.py
```

[following file]:https://github.com/joshdijkstra/CMP_model/blob/master/analysis/acmAnalysis.sh

## Configuring files

The three files that need to be configured can all be found in the `CMP_Files` directory inside `analysis`.
- [AnalysisAlgJobOptions.py][AnalysisAlgJobOptions.py] -> Requires line 16 to be replaced with the address for your lxplus account.
- [MyPackageAlg.cxx][MyPackageAlg.cxx] -> Contains the script used to run the analysis which describes the data structures found in the final `ntuple.root` file.
- [MyPackageAlg.h][MyPackageAlg.h] -> Contains the header file for `MyPackageAlg.cxx`

[AnalysisAlgJobOptions.py]: https://github.com/joshdijkstra/CMP_model/blob/master/analysis/CMP_Files/AnalysisAlgJobOptions.py
[MyPackageAlg.cxx]:https://github.com/joshdijkstra/CMP_model/blob/master/analysis/CMP_Files/MyPackageAlg.cxx
[MyPackageAlg.h]:https://github.com/joshdijkstra/CMP_model/blob/master/analysis/CMP_Files/MyPackageAlg.h

# Run Analysis

To run the analysis from the analysis directory run the command;
```
source acmAnalysis.sh
```
It is recommended that each time a new analysis is performed the user clears the `run` `source` and `bin` folders and restarts the terminal.

On completion the final results file will appear in the `run` folder, with name `ntuple.root`.