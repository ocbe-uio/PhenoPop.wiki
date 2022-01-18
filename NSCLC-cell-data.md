# NSCLC cell data
## Figure 2b: NSCLC cell results
**To simply reproduce figure**, run `article_pie_plots.py`. 

**To reproduce data and inference results**, do `load('./data/NSCLC-cell_line_data/TREATS.mat')` then run `plotNLL.m` with the desired dataset, e.g. `plotNLL(TREAT_E_827)`. This fits models with 1,2,3,4,5,6 populations and computes negative loglikelihood values for each model. 

TREAT_E_827 (sensitive) and TREAT_E_1975 (resistant) are the monoclonal data.
TREAT_E_11 and TREAT_E_41 are mixtures 50/50 and 80/20 of sensitive to resistant. 
To calculate the GR50 values for models with 1 and 2 subpoipulations, run `CalculateGC50.m`. 

## Corresponding Elbow plots 
Run `plot_elbows.py`. 
