This page describes how to run the generation phase of the project

# Madgraph and Process Setup

[The Following Directory][the following directory] contains the UFO and generation files that specify the process to be run. [Madgraph][madgraph] contains on lines 25 - 33 the following:

```
######
#Chi Only Decay
#mgproc="generate p p > ~chi+ ~chi-"

# Two Body Decay
mgproc="generate p p > ~chi+ ~chi-, (~chi+ > phi1+ ~Psi), (~chi- > phi1- ~Psi~) "#

# Three Body Decay (Muon only)
#mgproc="generate p p > ~chi+ ~chi-, (~chi+ > phi1+ ~Psi , phi1+ > mu+ nn2 , phi1+ > e+ nn1 , phi1+ > ta+ nn3 ), (~chi- > phi1- ~Psi~, phi1- > mu- nn2~ , phi1- > e- nn1~ , phi1- > ta- nn3~ ) "

```

Comment out the line for the desired process for either a single decay into two chi particles, two body decay or three body decay and save.






# Generation Options

Edit the following file [generate.sh] for total number of events and random seed.

```
# Determine run parameters
jo=MC15.999999.MadGraphPythia8EvtGen_NNPDF23LO_DM.py
ecmEnergy=13000. 
maxEvents=1000
skipEvents=0
randomSeed=123456 
outputEVNTFile=EVNT.pool.root
```

Here max events describes the total number of events to be generated and randomSeed is the seed code used to generate random numbers creating the same set of results for each string used.

# Generation Setup

Everytime you start a new generation process you will have to perform the following setup.
Restart the terminal and move to the [following directory] from the directory homepage with

```
cd gen
```
Here setup the required system to generate events with:

```
asetup 19.2.5.33.4,MCProd,64,here --cmtconfig=x86_64-slc6-gcc47-opt
``` 
or 
```
asetup_gen
```
from the user defined functions.

# Run Generation

To run the generate once all options and processes are selected, from the gen directory:

```
source generate.sh
``` 
or 
```
generate
```` 
from user defined functions.

[generate.sh]: https://github.com/joshdijkstra/CMP_model/blob/master/gen/generate.sh
[following directory]: https://github.com/joshdijkstra/CMP_model/tree/master/gen
[The Following Directory]:https://github.com/joshdijkstra/CMP_model/tree/master/gen/genProcess
[Madgraph]:https://github.com/joshdijkstra/CMP_model/blob/master/gen/genProcess/MadGraphControl_DM.py