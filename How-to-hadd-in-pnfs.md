find cnue_reco/cheatCharacterisation/CCNuSel_tree_highestPandrizzleScore_ana/46589896_*/ccnutree.root >> "pnfsPaths.txt"


pnfsToXRootD < pnfsPaths.txt > xrootPaths.txt


hadd /dune/app/users/imawby/cheatCharacterisationTree/ccnutree_nue.root @xrootPaths.txt