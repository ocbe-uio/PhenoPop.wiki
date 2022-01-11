# Reproducing results and plots

## Figure 2a and supplementary figures S2, S3, S4 and S5
**To reproduce figures**, run `article_pie_plots.py`. 
The results have been read off the plots from the data generation and inserted manually into the script. 
The actual figurework happens in `make_pie_plot.py`, `make_pie_plot_noise500.py`, `make_pie_plot_limitations_small_populations.py` and `make_pie_plot_limitations_close_GR50s.py`. 

**To reproduce data and inference results**, first change the target destination for any "save" statement in `articleplot_2.m` to some place appropriate. 
The folder system required can be made by `prepare_savedir.sh`. 
This structure has 3 folders in the save destination named 1, 2, and 3 for results from cases with 1, 2, and 3 populations, with subfolders named case1, case2, and case3 for different scenarios. 

Then to perform data generation and inference, submit `job_1_2_3.sh` to the queue, e.g. `sbatch job_1_2_3.sh`. 
This calls `run_1_2_3_cluster.m` that calls `articleplot_2.m` for a set of cases. 
If not on a cluster, `run_1_2_3.m`can be called, but takes longer to run.
For each case, `articleplot_2.m` performs inference for models with `1,2,...,max_no_populations` subpopulations, then saves the inferred parameters and loglikelihood values. 
Plots of the inferred cell lines and loglikelihood values are also saved, where the mixtures and GR50 values can be read off, and model selection can be performed: The negative loglikelihood must decrease by 18 or more for a population to count as "detected".

### Limitations: Small population sizes
To perform data generation and inference, submit `job_limitations_close_GR50s.sh` to the queue, e.g. `sbatch job_limitations_close_GR50s.sh`. 
This calls `run_limitations_close_GR50s.m` that calls `articleplot_2.m` for different cases. 
This also saves plots of the inferred cell lines and loglikelihood values. 

### Limitations: Close GR50 values
To perform data generation and inference, submit `job_limitations_small_populations.sh` to the queue, e.g. `sbatch job_limitations_small_populations.sh`. 
This calls `run_limitations_small_populations.m` that calls `articleplot_2_limitations.m` for different cases. 
This also saves plots of the inferred cell lines and loglikelihood values. 

## Corresponding Elbow plots 
Run `plot_elbows.py`. 
In the simulated data, the negative loglikelihood must decrease by 18 or more for a population to be counted. 
The loglikelihood values are stored in `.mat` files and can be opened in Matlab, e.g.: 
`load('./article/CLUSTERPLOTS/3/case2/negative_loglikelihood_values-Noise-50-mix-0.5-0.47-num_optim-1000.mat')`

## Increasing Nc, Nt or R
Bash scripts: `incnc.sh`, `incnt.sh`, `incr.sh`
Calls matlab scripts: `incnc.m`, `incnt.m`, `incr.m`

## Compute negative loglikelihood for real data, fitting 1,2,3,4,5 populations
`loglikelihood_real_data.m`

## Figure 2b: Multiple myeloma results
**To reproduce figures**, run `article_pie_real_MM.py`. 

**To reproduce data and inference results**, 

## Auxiliary functions:
Moodboard where color palette is defined: `moodboard.py`
Legends for figures: `make_MMlegend.py`, `make_simlegend.py`

## Figure 4: Proof-of-concept modeling of Multiple Myeloma disease dynamics under Venetoclax treatment for three patients using DECIPHER deconvolution results.
**To reproduce the figure**, run `simulations_mixtures_venetoclax.m`. 
