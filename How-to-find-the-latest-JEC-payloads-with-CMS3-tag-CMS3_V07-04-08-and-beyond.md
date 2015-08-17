The way JECs are applied when making ntuples currently uses .db files which are included when checking out the MET tools package. After setting up ntuple maker and running patchesToSource.sh, you can find the current payloads in $CMSSW_BASE/src/PhysicsTools/PatAlgos/test/. There are separate payloads for data and MC, and the latest ones are called Summer15_50nsV4_DATA.db, and Summer15_50nsV4_MC.db. There are 2 use cases that will be covered here.

**1. Making CMS3 locally.**

In order to make CMS3 ntuples locally, you need to copy the JEC payloads into the directory you are working out of. For example, if you are currently in $CMSSW_BASE/src/, you need to run the command:

cp $CMSSW_BASE/src/PhysicsTools/PatAlgos/test/Summer15_50nsV4*.db .

before running cmsRun on the pset of your choice.

**2. Running crab jobs.**

In order to run NtupleMaker using crab, copy the JEC payloads into your crab working directory:

cp $CMSSW_BASE/src/PhysicsTools/PatAlgos/test/Summer15_50nsV4*.db .

and the following line needs to be added to your crab cfg file:

for MC:  
config.JobType.inputFiles      = [ 'Summer15_50nsV4_MC.db' ]

for data:  
config.JobType.inputFiles      = [ 'Summer15_50nsV4_DATA.db' ]
