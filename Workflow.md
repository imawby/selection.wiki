Hey Andy!! Hopefully this makes sense but if not, let me know... 

# Reco Files

Setup a local larsoft build with tags: v09_22_03 -q e19:prof. At this point you want to make sure you're using my dunetpc branch (https://github.com/imawby/dunetpc/tree/feature/imawby_FDSelections). There's a few logic and build bugs hanging around so you'll also need my larana branch (https://github.com/imawby/larana/tree/feature/v09_22_03/larana) and my larreco branch (https://github.com/imawby/larreco-1/tree/feature/v09_22_03).  

You'll want to setup using my setup script (/wikiFiles/setup.sh) - this re-setups mrb to an older version which will avoid you running into some downstream issues. I think I had to mrb g lots of modules and put them all back to the same LARSOFT_SUITE tag but hopefully you won't run into that problem - incase you do this is the list I currently have: larana, larcorealg, larcoreobj, lardata, lardataalg, lardataobj, larpandora, larpandoracontent, larreco and larsim. 

You'll need some nu and both flavour swap reconstructed root files with the algorithm configurations that you're interested in. You may already have some but pandizzle/pandrizzle relies on some products being in the root files which you may not have. I have attached an example fcl to do the reconstruction (wikiFiles/selectionreco.fcl). You'll have to change L124 to reflect the pandora xml file you want to use. I've also attached example xmls to submit the jobs for the three flavours (wikiFiles/submit_nu_reco.xml, wikiFiles/submit_nue_reco.xml, wikiFiles/submit_nutau_reco.xml). I usually run on 500 files of each file type.

# Training

Okay, so now we do the training. I usually run on 200 out of the 500 files I reconstructed. I move these files into a directory I call 'train' that lies within the directory that my reconstruction jobs ran in - I'll attach an example of the job submission scripts I use to do this (wikiFiles/submit_nu_train.xml, wikiFiles/submit_nue_train.xml, wikiFiles/submit_nutau_train.xml). 

Now we have to run the CCNuSelection module which outputs the ccnutree.root file. The module characterises each event and runs the Pandizzle and Pandrizzle algorithms. The CCNuSelection module will fill two types of trees. One is the selection tree, called ccnusel, which holds the characterisation of each event including the all important 'leading lepton pandizzle/pandrizzle scores'. The others will be the training trees which all begin with Dizzle/Drizzle. For the training and selection stage I think the running is the same so both trees are filled. The same fcl file is used for both the training and the following 'tree filling stage' but the Pandizzle/Pandrizzle weight files will be different. For the training stage, use a placeholder weight file (the weight files will are found in dunetpc/dune/FDSelections/weights) but for the analysis tree filling stage we'll be using the weight files that we create in this stage. So in the training stage, we will produce a filled ccnusel tree but this is not accurate as placeholder weights file were used. 

Okay, so hopefully that makes sense. I've attached the fcl needed to do the selection (wikiFiles/selectiontree.fcl). So move those files and run those jobs!

Once the jobs have ran you'll end up with lots of ccnutree.root files. I usually hadd them altogether (in a safe way) so I have one ccnutree.root file. Then I run the training. IIRC I just copied Dom's training directories into my area so you'll have to do the same... The pandrizzle training directory should be found at /dune/app/users/imawby/selection/trainings/electronSelector and the pandizzle directory at /dune/app/users/imawby/selection/trainings/pandizzle. Once you have these you'll need to open the TMVAClassification.C file and change the path stored in the fname parameter to the path where your total hadd file lives. Once you've done this run the TMVAClassification.C file by root -l TMVAClassification.root. The output weight file will live in dataset_electronsel/weights and dataset_pandizzle/weights. I usually use the BDTG one but I think the BDT one will give you the same result. 

Cool, so now we've done the training. Hooray! Now we need to update the selectiontree_BLAH.fcl so that the CCNuSelection module refers to the appropriate weight file. So open the selectiontree_BLAH.fcl fcl and change all the standard MCC11_FHC_Pandizzle_TMVAClassification_BDTG.weights.xml to whatever name you've chosen for your weight file. Then we need to put the weight files in the correct space. They live in dunetpc/dune/FDSelections/weights. Move them both in there and rebuild your larsoft build - re-tar in the localProducts space and replace the old tar file in resilient. 

# Filling the Tree

So now I usually move the rest of the reconstructed files outside the CCNuSel_reco_reco directory into the directory of my job. I'll attach an example of the job submission script I use to run the 'tree filling' jobs. 

Once they're complete hadd them all together as before.

# Adding the POT

So now we need to add the projected POT to the ccnusel tree. For this you'll need the scripts potWeightAppend.C and runPOTWeightAppend.C found in /dune/app/users/imawby/selection/macros. To append the POT weight copy over those files and do 

root -l
.x runPOTWeightAppend.C("PATH_TO_YOUR_HADDED_FILE", 1.82e23)

# Tuning the Nue Selection

Great so now we have our filled 'event characterised tree' we can perform the selection. First we need to find the best cuts on the pandizzle and pandrizzle scores. The pandrizzle cut optimisation is performed wrt to delta CP sensitivity. I've tried to optimise the coverage of values about Nsigma. The N is something you have to give it - I usually start at 5.5sigma and iterate (you'll see what I mean). 

The macro I used to do this is /dune/app/users/imawby/selection/macros/TuneSelectionDeltaCP.C. Take a look if you like - I'm slightly proud of it. In fact at this point the macros start depending on each other so it might be worth copying over the whole macro directory. So, important things to change in this script. First if you're looking at both FHC and RHC you'll have to change 'IS_NEUTRINO = true' to the appropriate thing. Then 'const float SIGMA = 6.30;' is the Nsigma I was talking about beforehand so change that to whatever your heart desires. Then there are the lines 'double pandizzleMin = 0.65, pandizzleMax = 0.85;' and 'double pandrizzleMin = 0.55, pandrizzleMax = 0.65;'. These are the limits for the pandizzle/pandrizzle cut. I usually start at [-1,1] and then narrow down the range. 'How do you do that!? I hear you cry' well.. The TuneSelectionDeltaCP.C creates an output root file called DeltaCPSelectionMetric.root that contains within it a graph showing the coverage over your NSigma for each cut. I narrow down the range using this graph and tune the NSigma based on the coverage on the previously ran NSigma. 

Running the macro requires using an oscillation calculator that lives in Dom's space. To run do.. 

gSystem->AddLinkedLibs("/dune/app/users/dbrailsf/prob3++/Prob3++.20121225/libThreeProb_2.10.a")
gSystem->AddIncludePath("-I/dune/app/users/dbrailsf/prob3++/Prob3++.20121225")
.L /dune/app/users/dbrailsf/oscillation/nu_mu/cutsel/tunings/getOscWeights/getProb3ppWeights.C++
.x TuneSelectionDeltaCP.C("PATH_TO_YOUR_POT_FILE")

So when you're happy with that you've optimised your cut values then you can pat yourself on the back and optimise the numu selection.

# Tuning the Numu Selection

The numu selection is optimised wrt a different metric: the product of the numu selection efficiency and purity.

First, go in Selection.h and create your own block of cuts i.e. 

// Andy's cut values                                                                                                                                                    
double NUE_PANDRIZZLE_CUT = PUT PREVIOUSLY FOUND CUT HERE                                                                                                                                                                       
double NUE_PANDIZZLE_CUT = PUT PREVIOUSLY FOUND CUT HERE                                                                                                                                                                         
double NUMU_PANDIZZLE_CUT = 0.34; // this can be anything at this stage

Make sure to comment out the rest of the blocks.

Now go into TuneNumuSelection.C. Set 'bool IS_NEUTRINO = true;' to the appropriate boolean and optimise the 'double pandizzleMin = -1.0, pandizzleMax = 1.0' range. If I'm honest I normally don't bother so much to iterate on this... We run in a similar manner:

gSystem->AddLinkedLibs("/dune/app/users/dbrailsf/prob3++/Prob3++.20121225/libThreeProb_2.10.a")
gSystem->AddIncludePath("-I/dune/app/users/dbrailsf/prob3++/Prob3++.20121225")
.L /dune/app/users/dbrailsf/oscillation/nu_mu/cutsel/tunings/getOscWeights/getProb3ppWeights.C++
.x TuneNumuSelection.C("PATH_TO_YOUR_POT_FILE") 

Once you're happy with the found pandizzle cut (it's usually around 0.32) then update the block of cuts in Selection.C and save.

# Getting the DeltaCP sensitivity plot

Wooo! So now we are at the final step! We now just run a macro that creates the sensitivity plot. This is the done in the creatively named DeltaCP.C script. IF you are just doing FHC studies you don't have to change anything in this macro but if you're also considering RHC you'll have to remove a lot of comments - let me know and i'll help. To run we do the same thing:

gSystem->AddLinkedLibs("/dune/app/users/dbrailsf/prob3++/Prob3++.20121225/libThreeProb_2.10.a")
gSystem->AddIncludePath("-I/dune/app/users/dbrailsf/prob3++/Prob3++.20121225")
.L /dune/app/users/dbrailsf/oscillation/nu_mu/cutsel/tunings/getOscWeights/getProb3ppWeights.C++
.x DeltaCP.C("PATH_TO_YOUR_POT_FILE", "PICK_A_NAME_FOR_OUTPUT_FILE")

The script will create a file with lots of sensitivity plots in it e.g. the total FHC sensitivity, the individual nue selection sensitivity etc.

You can the use this alongside the DeltaCP plots from other algorithm configs to make your comparisons! Such fun!
