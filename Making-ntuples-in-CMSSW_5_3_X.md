cmsrel CMSSW_5_3_X  
cd CMSSW_5_3_X/src  
cmsenv  
git clone https://github.com/cmstas/NtupleMaker CMS2/NtupleMaker   
cd CMS2/NtupleMaker  
git checkout V05-03-32  
source setup/patchesToSource.532.sh  
cd $CMSSW_BASE/src  
scram b -j20  