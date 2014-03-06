There is a branch for moving from CMSSW_7_0_0_pre12 to CMSSW_7_0_0 that should be used for work on the PFTau sequence. See [[700pre12 to 700]]. Once NtupleMaker runs in CMSSW_7_0_0 we will merge this branch into the 7_0_0_dev branch.

The 7_0_0_dev branch should be used for general development and the HEAD should always run. See the instructions below.


## How to get started

export SCRAM_ARCH=slc5_amd64_gcc481  
cmsrel CMSSW_7_0_0_pre12  
cd CMSSW_7_0_0_pre12/src  
cmsenv  
git clone https://github.com/cmstas/NtupleMaker CMS2/NtupleMaker  
cd CMS2/NtupleMaker  
git checkout 7_0_0_dev  
source setup/patchesToSource.sh  
cd $CMSSW_BASE/src  
scram b -j20  

This will build the latest version of the NtupleMaker development branch.


## Running

I have copied /store/relval/CMSSW_7_0_0_pre12/RelValProdTTbar/GEN-SIM-RECO/START70_V5-v1/00000/6E7DC722-6085-E311-B843-002481E0DB18.root to nfs-3 to use for testing. To run on this sample do:

cmsRun test/Slim_MCProduction2012_NoFilter_cfg.py  

If you get "cmsRun: command not found" you need to "cmsenv" inside the release area and try again.


## Pushing changes

git add filename  
git commit -m "your commit message"  
git push origin 7_0_0_dev  

You can find more info about using git [here](http://www.t2.ucsd.edu/tastwiki/bin/view/CMS/GitHubInstructions).