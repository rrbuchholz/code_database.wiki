|Function/Script|Details|Result|
|-------|---|---|
|[**data processing**](https://github.com/rrbuchholz/code_database/tree/master/ncl_programs/data_processing)|   |   |
|calculate_anomalies.ncl| | |
|check_emiss.ncl| | |
|combine_fireinv_finn_ers.ncl| | |
|combine_qfed_finn_ers.ncl|Use QFED CO_2 or CO with FINN emission factors over 4 different land types to create input biomass burning emission files for CAM-chem. Re-grids to 2x2 or 1x1 horizontal resolution. |Files: netCDF format, emissions input for CAM-chem|
|redistribute_emiss.ncl| |
|regrid_gfas.ncl, regrid_qfed.ncl|Re-grids fire emission inventories from native resolution to CAM-chem input resolution, accounting for any unit scaling.| |
|station_anomalies.ncl| |
|sum_CAMchem_emis.ncl|Sums emissions over specified regions for later analysis.|Files: netCDF format, timeseries averaged over defined regions - one file per species.|