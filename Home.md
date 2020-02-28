### Location of the LHE files used for the production of Run2 BcToJpsiTauNu and BcToJpsiMuNu samples:

**for 2018 MC samples**
* 50M events for Tau Channel:  
`/eos/cms/store/user/fiorendi/BcLHE/`

* 2M events for Mu Channel:  
`/eos/cms/store/group/phys_bphys/fiorendi/13TeV/BcLHE/2MLHE_MuChannel_for2018/`

**for 2017 MC samples**
* 50M events for Tau Channel
`/eos/cms/store/group/phys_bphys/fiorendi/13TeV/BcLHE/50MLHE_for2017/`

* 2M events for Mu Channel (*):
`/eos/cms/store/group/phys_bphys/fiorendi/13TeV/BcLHE/2MLHE_MuChannel_for2017`

**for 2016 MC samples**
* 50M events for Tau channel 
`/eos/cms/store/group/phys_bphys/fiorendi/13TeV/BcLHE/50MLHE_for2016`

* 2M events for Mu channel
`/eos/cms/store/group/phys_bphys/fiorendi/13TeV/BcLHE/2MLHE_MuChannel_for2016`


--------------------------------------------
**Links to requests from Jordan**

2018 JPsiMuNu: https://dmytro.web.cern.ch/dmytro/cmsprodmon/workflows.php?prep_id=task_BPH-RunIIFall18pLHE-00010  
2018 JPsiTauNu: https://dmytro.web.cern.ch/dmytro/cmsprodmon/workflows.php?prep_id=task_BPH-RunIIFall18pLHE-00011  
2017 JPsiMuNu: https://dmytro.web.cern.ch/dmytro/cmsprodmon/workflows.php?prep_id=task_BPH-RunIIFall17pLHE-00004  
2017 JPsiTauNu: https://dmytro.web.cern.ch/dmytro/cmsprodmon/workflows.php?prep_id=task_BPH-RunIIFall17pLHE-00005  
2016 JPsiTauNu: https://dmytro.web.cern.ch/dmytro/cmsprodmon/workflows.php?prep_id=task_BPH-RunIIWinter15pLHE-00007  


----------------------------------------------
```
 $bcvegpy_set_par
   ENERGYOFTEVA = 1.96d+3
   ENERGYOFLHC  = 1.30d+4
   pmassb       = 5.0d0
   pmassc       = 1.275d0
   ptcutbc      = 8.0
   ycutbc       = 2.5
   naccel       = 2
   i_mix        = 1
   mix_type     = 1
   igentype     = 2
   NUMOFEVENTS  = 1000000
   NVEGCALL     = 100000
   NVEGITMX     = 32
   ibcrandom    = RAND
 $End
```