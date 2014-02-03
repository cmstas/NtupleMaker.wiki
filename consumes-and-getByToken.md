We currently access the collections in our Makers using edm::getByLabel. This will still be supported in 7_0_0 but will be removed sometime in the 71X cycle in favor of a new API using something called consumes and edm::getByToken. We can use getByLabel for CSA14 but will have to switch to getByToken to prepare for run 2.

This [commit](https://github.com/cmstas/NtupleMaker/commit/e353bb2a6af4ec12083adec396ebb98128843202) shows an example of how to switch from getByLabel to getByToken. 
  
For more information on the new API see these [slides]
(https://indico.cern.ch/getFile.py/access?contribId=4&sessionId=1&resId=0&materialId=slides&confId=254366).  