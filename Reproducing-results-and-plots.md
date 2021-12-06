# Reproducing results and plots

## Figure 2a and supplementary figures S2, S3, S4 and S5
**To reproduce figures**, run `article_pie_plots.py`. 
The results have been read off the plots from the data generation and inserted manually into the script. 
The actual figurework happens in `make_pie_plot.py`. 

**To reproduce data and inference results**, first change the target destination for any "save" statement in `articleplot_2.m` to some place appropriate. 
The folder system required can be made by `prepare_savedir.sh`. 
This structure has 3 folders in the save destination named 1, 2, and 3 for results from cases with 1, 2, and 3 populations, with subfolders named case1, case2, and case3 for different scenarios. 

Then to perform data generation and inference, submit `job_1_2_3.sh` to the queue, e.g. `sbatch job_1_2_3.sh`. 
This calls `run_1_2_3_cluster.m` that calls `articleplot_2.m` for a set of cases. 
For each case, `articleplot_2.m` performs inference for models with `1,2,...,max_no_populations` subpopulations, then saves the inferred parameters and loglikelihood values. 
Plots of the inferred cell lines and loglikelihood values are also saved, where the mixtures and GR50 values can be read off, and model selection can be performed: The negative loglikelihood must decrease by 18 or more for a population to count as "detected".

### Limitations: Small population sizes
The results used in the article have been read off the plots from the data generation and inserted manually into `article_pie_plots_test_cases.py`. 
The actual figurework happens in `make_pie_plot.py`. 

To perform data generation and inference, submit `job_test123_cluster.sh` to the queue, e.g. `sbatch job_test123_cluster.sh`. 
This calls `run_test123_cluster.m` that calls `articleplot_2.m` for different cases. 
For each case, `articleplot_2.m` performs inference for models with `1,2,...,max_no_populations` subpopulations, then saves the inferred parameters and loglikelihood values. 
This also saves plots of the inferred cell lines and loglikelihood values. The negative loglikelihood must decrease by 18 or more for a population to be counted. 

### Limitations: Close GR50 values
Same as above, with: 
`job_limitations.sh`
`run_limitations.m`
`articleplot_2_limitations.m`
Plotting as part of `article_pie_plots.py`

## Corresponding Elbow plots 
Run `plot_elbows.py`. 
In the simulated data, the negative loglikelihood must decrease by 18 or more for a population to be counted. 

# Figure 2b: Multiple myeloma results
**To reproduce figures**, run `article_pie_real_MM.py`. 

**To reproduce data and inference results**, 

## Auxiliary functions:
Moodboard where color palette is defined: `moodboard.py`
Legends for figures: `make_MMlegend.py`, `make_simlegend.py`
