## How to get started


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