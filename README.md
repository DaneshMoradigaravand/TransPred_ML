> ### This project has been merged into PanPred
>
> The models and the input formats described here are now part of
> **[PanPred](https://github.com/DaneshMoradigaravand/PanPred)**, which predicts
> both antibiotic resistance and growth under sub-inhibitory concentrations from
> the same genome, in one application. PanPred ships 33 trained growth models
> covering six antimicrobials at three concentrations each, so nothing here has
> to be run to get a prediction.
>
> - **Use PanPred instead**: [github.com/DaneshMoradigaravand/PanPred](https://github.com/DaneshMoradigaravand/PanPred)
> - **How the growth models work**: [docs/GROWTH.md](https://github.com/DaneshMoradigaravand/PanPred/blob/master/docs/GROWTH.md)
> - **What was merged, and how it compares with the numbers below**:
>   [Projects merged into PanPred](https://github.com/DaneshMoradigaravand/PanPred#projects-merged-into-panpred)
>
> This repository stays up as the record of the paper: the analysis notebook, the
> three predictor matrices and the cross-validation results are all still here,
> and PanPred's growth models were trained from them.

# Machine learning prediction of resistance to sub-inhibitory antimicrobial concentrations from Escherichia coli genomes

Sam Benkwitz-Bedford,
Martin Palm,
Talip Yasir Demirtas,
Ville Mustonen,
Anne Farewell,
Jonas Warringer,
Leopold Parts†,
Danesh Moradigaravand†


†  Corresponding authors 
Danesh Moradigaravand: d.moradigaravand@bhm.ac.uk
Leopold Parts: leopold.parts@sanger.ac.uk 

 
Abstract 
Escherichia coli is an important cause of bacterial infections worldwide, with multidrug resistant strains incurring substantial costs on human lives. Besides therapeutic concentrations of antimicrobials in healthcare settings, the presence of sub-inhibitory antimicrobial residues in the environment and in the clinics selects for antimicrobial resistance (AMR), but the underlying genetic repertoire is less well understood. We used machine-learning to predict the population doubling time and cell growth yield of 1,407 genetically diverse E. coli strains expanding under exposure to three sub-inhibitory concentrations of six classes of antimicrobials from single nucleotide genetic variants, accessory gene variation and the presence of known AMR genes. We predicted cell growth yields in the held-out test data with an average correlation (Spearman's ρ) of 0.63 (0.36 - 0.81 across concentrations) and cell doubling times with an average correlation of 0.59 (0.32 - 0.92 across concentrations), with moderate increases in sample size unlikely to improve predictions further. This finding points to the remaining missing heritability of growth under antimicrobials exposure being explained by effects that are too rare or weak to be captured unless sample size is dramatically increased, or by effects other than those conferred by the presence of individual SNPs and genes. Predictions based on whole genome information were generally superior to those based only on known AMR genes, and accurate for AMR resistance at therapeutic concentrations. We pinpointed genes and SNPs determining the predicted growth and thereby recapitulated many known AMR determinants. Finally, we estimated the effect sizes of resistance genes across the entire collection of strains, disclosing the growth effects for known resistance genes in each individual strain. Our results underscore the potential of predictive modelling of growth patterns from genomic data under sub-inhibitory concentrations of antimicrobials, although the remaining missing heritability poses a challenge for achieving the accuracy and precision required for clinical use. 



# Decription of the files:

## Code11Dec.ipynb
- The jupyter notebook including the codes used to run the scripts in a standalone format. Note the prediction taks were executed on the cluster.

## ModelGB_InputPangenome_CVs.csv
- Results from predictions on cross validations from the gradient boosted regressor model and the pangenome input.

## ModelGB_InputResistome_CVs.csv
- Results from predictions on cross validations from the gradient boosted regressor model and the resistome input.

## ModelGB_InputSNP_CVs.csv
- Results from predictions on cross validations from the gradient boosted regressor model and the SNP input.

## ModelLasso_InputPangenome_CVs.csv
- Results from predictions on cross validations from the lasso model and the pangenome input.

## PanGenomeInput.csv.zip
- The pangenome predictor file fed into the predictor models.

## ResistomeInput.csv
- The resistome predictor file fed into the predictor models.

## SupplementalTableS1.csv
- The outcome features for the predictor models.

## SNP_FeatureImportance_Result.csv
- SNPs that were consistently picked by the model and were found significantly linked with the growth measure

