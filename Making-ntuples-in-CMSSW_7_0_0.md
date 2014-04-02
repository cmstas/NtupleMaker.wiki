cmsrel CMSSW_7_0_0  
cd CMSSW_7_0_0/src  
cmsenv  
git clone https://github.com/cmstas/NtupleMaker CMS2/NtupleMaker  
cd CMS2/NtupleMaker  
git checkout V07-00-00  
source setup/patchesToSource.sh  
cd $CMSSW_BASE/src  
scram b -j20   