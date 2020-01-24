## CERES Data Processing Codes
* ceres_auto_processor.c
  * ceres_auto_processor reads in the raw SSF Terra CERES data files and calculates 1x1 degree gridded averages of SWF and LWF.
  * Is compiled using Make_ceres_all_terra
* ceres_auto_aqua_processor.c
  * The same as ceres_auto_processor, but generates the gridded averages for the Aqua CERES data.
  * Is compiled using Make_ceres_all_aqua
