
# Getting Started

To setup the project you will first need to download the project files, this can be accomplished by logging onto framework with the following command:
***

```
ssh <USERNAME>@lxplus.cern.ch
```

***
 Complete the password and then navigate to the directory for the project to be saved in (Preferably the public directory) using the following command:

***
```
cd public
```
***

Clone the project:

***
```
git clone https://github.com/joshdijkstra/CMP_model.git
```

# Bash Setup

You will need to copy the following lines into your .bashrc file on your homepage of lxplus.

```
########################################################################
###                     NEEDED FOR CMP MODEL SIMULATION              ###
########################################################################
export RUCIO_ACCOUNT=$USER
export ATLAS_LOCAL_ROOT_BASE=/cvmfs/atlas.cern.ch/repo/ATLASLocalRootBase
export ALRB_TutorialData=/afs/cern.ch/atlas/project/PAT/tutorial/cern-jan2018/
alias setupATLAS='source ${ATLAS_LOCAL_ROOT_BASE}/user/atlasLocalSetup.sh'

# User defined bash functions
source ~/.functions.sh

# Run rucio_init to set up rucio
alias rucio_init='lsetup rucio; voms-proxy-init -voms atlas'

# Set up Athena
setupATLAS
```
[Bashrc][bashfile] provides an example file that can be copied into the home directory. Once copied change the name to .bashrc and restart the terminal to make sure it is working properly.

[bashfile]: https://github.com/joshdijkstra/CMP_model/blob/master/sample_files/sample_bashrc


## Project Specific Commands

In bash, user can define and use self-made functions. I have listed the ones I used the most during this project in the functions.sh file in the sample_files directory [here][here].

[here]: https://github.com/joshdijkstra/CMP_model/blob/master/sample_files/functions.sh

Saved the file as .functions.sh in your home directory (you can reach such directory by typing cd ~). The period at the beginning of filename indicated that the file is hidden to the user. To see a list of files in a directory including the hidden files, type ls -a.

```
# Defining shortcut functions
# Used aliases
alias asetup_gen="asetup 19.2.5.33.4,MCProd,64,here --cmtconfig=x86_64-slc6-gcc47-opt"
alias asetup_sim="asetup 21.0.108,Athena,here"
alias asetup_reco=$asetup_sim

export workingDir="/afs/cern.ch/user/<USERNAME_INITIAL>/<USERNAME>/public/CMP_model"


# Shortcut functions
# for generation
alias generate="source $workingDir/gen/generate.sh $*"

# for simulation
alias simulate="source $workingDir/simReco/simulate.sh $*"

# for reconstruction
alias reco="source $workingDir/simReco/reco.sh $*"
```

In this file you will have to edit line 7 to point to the directory where you have save the project. 