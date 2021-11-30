# Reproducing simulated results

## Figure 2a and supplementary figures S2, S3, S4 and S5

### Data generation and inference
On a computing cluster, submit `job_1_2_3.sh` to the queue, e.g. `sbatch job_1_2_3.sh`
This calls `run_1_2_3_cluster.m` that calls `articleplot_2.m` for different cases. 
For each case, `articleplot_2.m` performs inference for models with `1,2,...,max_no_populations` subpopulations, then saves the inferred parameters and loglikelihood values. 
This also saves plots of the inferred cell lines and loglikelihood values. 

### Plotting 
The results used in the article have been read off the plots from the data generation and inserted manually into `article_pie_plots.py`. 
This means that this script can be run without generating the data above. 
The actual figurework happens in `make_pie_plot.py`. 

## Corresponding Elbow plots 
Run `plot_elbows.py`. 

# Figure 2b: Multiple myeloma results
Run `article_pie_real_MM.py`. 

Other helping functions:
Moodboard where color palette is defined: `moodboard.py`
Legends for figures: `make_MMlegend.py`, `make_simlegend.py`
