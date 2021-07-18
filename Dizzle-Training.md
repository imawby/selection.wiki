Pandizzle

Edit TMVAClassification.C line 251 (ish) with tree name
root -l TMVAClassification.C

results found in dataset_pandizzle directory

Pandrizzle

Make training tree:

cd /dune/app/users/imawby/selection/trainings/electronSelector/treeMaker/
root -l 
.L makeTrainingTrees.C+
MakeTrainingTrees("TREE NAME")

Edit TMVAClassification.C line 251 (ish) with tree name
root -l TMVAClassification.C

TMVA::TMVAGui(“TMVA.root”)