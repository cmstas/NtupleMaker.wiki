We currently access the collections in our Makers using edm::getByLabel. This will still be supported in 7_0_0 but will be removed sometime in the 71X cycle in favor of a new API using something called consumes and edm::getByToken. We can use getByLabel for CSA14 but will have to switch to getByToken to prepare for run 2.

This [commit](https://github.com/cmstas/NtupleMaker/commit/e353bb2a6af4ec12083adec396ebb98128843202) shows an example of how to switch from getByLabel to getByToken. 
  
For more information on the new API see these [slides]
(https://indico.cern.ch/getFile.py/access?contribId=4&sessionId=1&resId=0&materialId=slides&confId=254366).  

The following packages still need to be done:  
ASkimFilter.cc              
ElectronMissHit39XMaker.cc  
L1Maker.cc                     
PhotonMaker.cc
BCMaker.cc                  
EnergyDensityMaker.cc       
LepGenFilter.cc                
PhotonMaker.cc_momsdiff
BTagMaker.cc                
EventMaker.cc               
LuminosityMaker.cc             
PixelDigiMaker.cc
BeamHaloMaker.cc            EventSelectionMaker.cc      MCUtilities.cc                 RECOErrorLogMaker.cc
BeamSpotMaker.cc            FastJetMaker.cc             METMaker.cc                    RecoConversionMaker.cc
CaloTauMaker.cc             FlavorHistoryMaker.cc       MITConversionMaker.cc          SCMaker.cc
CaloTowerHFMaker.cc         GSFTrackMaker.cc            MT2Utility.cc                  SDFilter.cc
CaloTowerMaker.cc           GenJetMaker.cc              MVAJetIdMaker.cc               SParmMaker.cc
CandToGenAssMaker.cc        GenMaker.cc                 MatchUtilities.cc              SecondaryVertexMaker.cc
ConversionMaker.cc          HLTMaker.cc                 MetFilterMaker.cc              TCMETMaker.cc
DeltaMETMaker.cc            HcalNoiseSummaryMaker.cc    MuToElsAssMaker.cc             TheFilter.cc
DilepGenFilter.cc           HypDilepMaker.cc            MuToJetAssMaker.cc             TrackIsolationMaker.cc
EEBadRecovMaker.cc          HypDilepPruner.cc           MuToPFMuAssMaker.cc            TrackMaker.cc
ESClusterAlgo.cc            HypDilepVertexMaker.cc      MuonIsolationMaker.cc          TrackToElAssMaker.cc
EcalAnomalousEventMaker.cc  HypGenMaker.cc              MuonMaker.cc                   TrackToMuonAssMaker.cc
EcalDeadCellEventFilter.cc  HypIsoMaker.cc              ObjectToTriggerLegAssMaker.cc  TriggerFilter.cc
EcalRecHitMaker.cc          HypQuadlepMaker.cc          PDFInfoMaker.cc                TrkJetMaker.cc
ElCaloIsoMaker.cc           HypTrilepMaker.cc           PFCandidateMaker.cc            TrkMETMaker.cc
ElESIsoMaker.cc             InterestingRecHitMaker.cc   PFClusterMaker.cc              TrkMuonFilter.cc
ElTkJuraIsoMaker.cc         IsolationUtilities.cc       PFElToElAssMaker.cc            TrkToVtxAssMaker.cc
ElToJetAssMaker.cc          JPTMaker.cc                 PFElectronMaker.cc             VertexMaker.cc
ElToMITConvAssMaker.cc      JetCollectionPruner.cc      PFJetMaker.cc                  WWFilter.cc
ElToMuAssMaker.cc           JetFlavorMaker.cc           PFMETMaker.cc                  ZZFilter.cc
ElToPFElAssMaker.cc         JetMaker.cc                 PFMuToMuAssMaker.cc            simpleDRfilter.cc
ElUtilities.cc              JetToElAssMaker.cc          PFMuonMaker.cc
ElectronIsolationMaker.cc   JetToMuAssMaker.cc          PFTauMaker.cc
ElectronMaker.cc            JetUtilities.cc             PUSummaryInfoMaker.cc
