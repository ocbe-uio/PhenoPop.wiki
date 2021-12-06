# Reproducing results and plots

## Figure 2a and supplementary figures S2, S3, S4 and S5

### Data generation and inference
On a computing cluster, first change the target destination names for `articleplot_2.m` to whatever appropriate. 
If going with the default structure, make sure there are 3 folders in the save destination named 1, 2, and 3 for results from cases with 1, 2, and 3 populations. 
Within all of those folders there must be folders named case1, case2, and case3. 
This is to structure the outputted plots because there will be several plots in each folder, and can be done faster with `prepare_savedir.sh`. 

Then submit `job_1_2_3.sh` to the queue, e.g. `sbatch job_1_2_3.sh`. 
This calls `run_1_2_3_cluster.m` that calls `articleplot_2.m` for different cases. 
For each case, `articleplot_2.m` performs inference for models with `1,2,...,max_no_populations` subpopulations, then saves the inferred parameters and loglikelihood values. 
This also saves plots of the inferred cell lines and loglikelihood values. 

The results used in the article have been read off the plots from the data generation and inserted manually into `article_pie_plots.py`. 
This means that this script can be run without generating the data above. 
The actual figurework happens in `make_pie_plot.py`. 

### Limitations: Small population sizes
Submit `job_test123_cluster.sh` to the queue, e.g. `sbatch job_test123_cluster.sh`. 
This calls `run_test123_cluster.m` that calls `articleplot_2.m` for different cases. 
For each case, `articleplot_2.m` performs inference for models with `1,2,...,max_no_populations` subpopulations, then saves the inferred parameters and loglikelihood values. 
This also saves plots of the inferred cell lines and loglikelihood values. 
 
The results used in the article have been read off the plots from the data generation and inserted manually into `article_pie_plots_test_cases.py`. 
This means that this script can be run without generating the data above. 
The actual figurework happens in `make_pie_plot.py`. 

## Limitations: Close GR50 values
`job_limitations.sh`
`run_limitations.m`
`articleplot_2_limitations.m`
Plotting as part of `article_pie_plots.py`

## Corresponding Elbow plots 
Run `plot_elbows.py`. 
In the simulated data, the negative loglikelihood must decrease by 18 or more for a population to be counted. 

# Figure 2b: Multiple myeloma results
Run `article_pie_real_MM.py`. 

Other helping functions:
Moodboard where color palette is defined: `moodboard.py`
Legends for figures: `make_MMlegend.py`, `make_simlegend.py`
