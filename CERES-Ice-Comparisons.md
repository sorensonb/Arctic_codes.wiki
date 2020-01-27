# CERES/NSIDC Comparisons
These codes are for comparing the CERES SSF_1Deg gridded data with the NSIDC sea ice concentration data.
## CERES SSF_1Deg Data Codes
* gridCERESLib.py
  * Custom library code containing functions for analyzing CERES SSF_1Deg data.
  * Functions:
    * readgridCERES
      * SYNTAX: `readgridCERES(start_date,end_date,param,minlat=70.5,season='all')`
        * start_date: beginning of the desired time window (example: 200101)
        * end_date:   ending of the desired time window (example: 201812)
        * param :     the desired parameter from the data file (examples, toa_alb_clr_mon,toa_sw_all_mon,etc.)
        * minlat:     minimum latitude to read in data for. For example, if the minimum latitude is 70.5, data will be read in for all longitudes for all latitudes between 70.5 and 89.5
        * season:     desired season. Options are 'spring','summer','autumn','winter','all'. 
      * Read in CERES SSF_1Deg data. The data are located on the 'npp' server at the location '/home/shared/CERES/SSF_1Deg/Terra/'. 
    * calc_avgCERES
      * stuff
    * calc_CERES_trend
      * more stuff
* auto_grid_runner.py
  * A script that automates the functions in the gridCERESLib library. 

## NSIDC Ice Data Codes
* ice_trend.py
  * Calculate trends in the ice concentration data.
  * Capable of splitting into seasons (spring, summer, autumn, winter)
  * Also capable of using Thiel-Sen trends to calculate the trends over the time period.
* read_ice_bin.py
* automate_Ice_download.py

_________________________________________________________________
Return [Home](https://github.com/sorensonb/Arctic_codes/wiki)
_________________________________________________________________