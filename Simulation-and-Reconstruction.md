This page describes how the simulation phase of the project is performed

# Simulation Files and Pathing

Two files need to be edited to run the simulation aspect of the process. The first is the [Simulate][simulate] file, here you need to change the path locations of the files outputted by the generator and username tags to the user running the simulation. Here is an example of the changes required. Simply change the angled brackets for user specific tags:

```
#!/bin/bash

export maxEvents=1000
export skipEvents=0
export conditionsTag="default:OFLCOND-MC16-SDR-14"
export DBRelease="all:current"
export geometryVersion="default:ATLAS-R2-2016-01-00-01_VALIDATION"
export postInclude="default:RecJobTransforms/UseFrontier.py"
export preExec1="'EVNTtoHITS:simFlags.SimBarcodeOffset.set_Value_and_Lock(200000)'"
export preExec2="EVNTtoHITS:simFlags.ExtraParticlesPDGTABLE='extra.mod'"
export preExec3="EVNTtoHITS:simFlags.TRTRangeCut=30.0;simFlags.TightMuonStepping=True"
export preInclude="EVNTtoHITS:SimulationJobOptions/preInclude.BeamPipeKill.py,SimulationJobOptions/preInclude.FrozenShowersFCalOnly.py,SimulationJobOptions/preInclude.ExtraParticles.py"
export INPUT_LOCAL=""
export INPUT=user.<Username>:genProcess.gen.dataset
export OUTPUT_LOCAL="HITS.pool.root"
export OUTPUT=user.<Username>.20200311_1000evt_01

export DATAPATH=/afs/cern.ch/user/<User Initial>/<Username>/public/CMP_model/simReco/data:$DATAPATH



if [ "$1" == '-p' ]
then
	lsetup panda
	pathena --trf "Sim_tf.py \
    --AMITag=s3126 \
    --conditionsTag $conditionsTag\
    --DataRunNumber=284500 \
    --DBRelease $DBRelease \
    --geometryVersion=$geometryVersion \
    --physicsList=FTFP_BERT_ATL_VALIDATION \
    --postInclude $postInclude \
    --preExec $preExec1 \
              $preExec2 \
              $preExec3 \
    --preInclude $preInclude \
    --runNumber=448040 \
    --simulator=FullG4 \
    --truthStrategy=MC15aPlus \
    --inputEVNTFile %IN \
    --outputHITSFile %OUT.HITS.pool.root \
    --maxEvents $maxEvents \
    --skipEvents $skipEvents" \
    --inDS $INPUT --outDS $OUTPUT1
else


    if [[ -z $INPUT_LOCAL ]]; then
        INPUT_LOCAL="EVNT.pool.root"
        cp /afs/cern.ch/user/<User Initial>/<Username>/public/CMP_model/gen/genProcess/EVNT.pool.root ./
    fi

	Sim_tf.py \
    --AMITag=s3126 \
    --conditionsTag $conditionsTag\
    --DataRunNumber=284500 \
    --DBRelease $DBRelease \
    --geometryVersion=$geometryVersion \
    --physicsList=FTFP_BERT_ATL_VALIDATION \
    --postInclude $postInclude \
    --preExec $preExec1 \
              $preExec2 \
              $preExec3 \
    --preInclude $preInclude \
    --runNumber=448040 \
    --simulator=FullG4 \
    --truthStrategy=MC15aPlus \
    --inputEVNTFile $INPUT_LOCAL \
    --outputHITSFile $OUTPUT_LOCAL \
    --maxEvents $maxEvents \
    --skipEvents $skipEvents
```

As mentioned previously in the Particles Wiki page this [extra][extra] file must be edited to match the parameters inputted for the UFO in the correct format.

[Simulate]: https://github.com/joshdijkstra/CMP_model/blob/master/simReco/simulate.sh
[extra]: https://github.com/joshdijkstra/CMP_model/blob/master/simReco/data/extra.mod


# Setup Simulation
After generation phase it is recommended to restart the terminal so that the generate setup does not interfere with the simulation and reconstruction setup. Once restarted setup the simulation with the following command:

```
asetup 21.0.108,Athena,here
``` 
or 
```
asetup_sim
```
from user defined functions

# Run Simulation

To run the simulation after the setup is complete use the following command:

```
source simulate.sh
```

or 

```
simulate
```
From the user defined functions.

# Setup Reconstruction

The reconstruction uses the same setup that is used for the simulate phase so it is not necessary to restart the terminal for this step.

# Run Reconstruction

To run the reconstruction use the command:

```
source reco.sh
```

or 

```
reco
```
From the user defined functions.