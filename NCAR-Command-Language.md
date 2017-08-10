Scripts and functions that I have developed in NCL.

|Function/Script|Details|Image/output|
|-------|---|---|
|[analysis](https://github.com/rrbuchholz/code_database/tree/master/ncl_programs/analysis)|   |   |
|&nbsp;&nbsp; lagged_corr_co_climate.ncl|  |[![Lagged Correlation in Maritime SEA](https://github.com/rrbuchholz/images/blob/master/MaritimeSEA_laggedcorr.png)](https://github.com/rrbuchholz/images/blob/master/MaritimeSEA_laggedcorr.png)|
|[data processing](https://github.com/rrbuchholz/code_database/tree/master/ncl_programs/data_processing)|   |   |
|--> combine_qfed_finn_ers.ncl|  |   |
|--> sum_CAMchem_emis.ncl|  |   |
|[extract data]()|   |   |
|--> subset-mopitt.ncl|Extract data for a certain radius around specific locations from level two (swath) files. Defualt is for daytime-only retrievals and a 1 degree radius. A set of specified locations or a user defined location can be used. Extracts whole dataset (2000-2017), but can be adjusted to extract smaller subsets. |netCDF files of subsets|
|[plot maps]()|   |   |
|--> plot_MOPITT_averages.ncl|   |   |
|[plot timeseries]()|   |   |
|--> bb_emiss_by_region.ncl|   |   |
|--> sh_var_fit_v_meas.ncl|   |   |