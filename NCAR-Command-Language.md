Scripts and functions that I have developed using NCL.

|Function/Script|Details|Result|
|-------|---|---|
|[**analysis**](https://github.com/rrbuchholz/code_database/tree/master/ncl_programs/analysis)|  |  |
|lagged_corr_co_climate.ncl|Calculates lagged correlations between CO anomalies and climate indices, up to a defined maximum lag. Uses both whole datasets and month ranges (currently Aug-Nov).|[![Lagged Correlation in Maritime SEA](https://github.com/rrbuchholz/images/blob/master/MaritimeSEA_laggedcorr.png)](https://github.com/rrbuchholz/images/blob/master/MaritimeSEA_laggedcorr.png)|
|[**data processing**](https://github.com/rrbuchholz/code_database/tree/master/ncl_programs/data_processing)|   |   |
|calculate_anomalies.ncl| | |
|check_emiss.ncl| | |
|combine_fireinv_finn_ers.ncl| | |
|combine_qfed_finn_ers.ncl|Use QFED CO_2 or CO with FINN emission factors over 4 different land types to create input biomass burning emission files for CAM-chem. Re-grids to 2x2 or 1x1 horizontal resolution. |Files: netCDF format, emissions input for CAM-chem|
|redistribute_emiss.ncl| |
|regrid_gfas.ncl, regrid_qfed.ncl|Re-grids fire emission inventories from native resolution to CAM-chem input resolution, accounting for any unit scaling.| |
|station_anomalies.ncl| |
|sum_CAMchem_emis.ncl|Sums emissions over specified regions for later analysis.|Files: netCDF format, timeseries averaged over defined regions - one file per species.|
|[**extract data**](https://github.com/rrbuchholz/code_database/tree/master/ncl_programs/extract_data)|   |   |
|regional-subset-mopitt.ncl| | |
|regroup-subset-mopitt.ncl| | |
|subset-mopitt.ncl|Extract data for a defined radius (default 1 deg) around station locations (specified or user-defined) from level two (swath) files. Default is daytime-only retrievals. Uses whole dataset (2000-2017). |Files: netCDF format, station subsets of satellite data|
|[**plot maps**](https://github.com/rrbuchholz/code_database/tree/master/ncl_programs/plot_maps)|   |   |
|plot_MOPITT_averages.ncl|   |   |
|plot_mopitt_lev2.ncl| | |
|[**plot timeseries**](https://github.com/rrbuchholz/code_database/tree/master/ncl_programs/plot_timeseries)|   |   |
|anomaly_plot.ncl|Plot CO anomalies from a pre-determined file. Overplot as annual anomalies or as timeseries with mean monthly total column and climatological average.|   |
|bb_emiss_by_region.ncl|   |   |
|camchem_anomaly_plot.ncl| | |
|climate_indices_plot.ncl|Plots climate index anomalies between set dates. Can write out as month averages if input data is higher time resolution.|   |
|sh_var_fit_v_meas.ncl|Uses the output from statistical model results (timeseries) with measurement anomalies to create timeseries plots and residuals. Focuses on Aug to Nov. Can use two or three different model files.|![Measured versus modeled timeseries]()|
|two_anomalies_diff.ncl| | |