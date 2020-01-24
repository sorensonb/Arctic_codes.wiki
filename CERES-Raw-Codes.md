## CERES Data Processing Codes
* ceres_auto_processor.c
  * ceres_auto_processor reads in the raw SSF Terra CERES data files and calculates monthly 1x1 degree gridded averages of SWF and LWF. The executable requires a year and a month as arguments.
  * Is compiled using Make_ceres_all_terra
* ceres_auto_processor_daily.c
  * Generates daily averages of the Terra CERES data.
* ceres_auto_aqua_processor.c
  * The same as ceres_auto_processor, but generates the gridded averages for the Aqua CERES data.
  * Is compiled using Make_ceres_all_aqua
### Makefiles
* Make_ceres_all_terra
  * Compiles ceres_auto_processor.c and ceres_auto_processor_daily.c
* Make_ceres_all_aqua
  * Compiles ceres_auto_aqua_processor.c and ceres_auto_aqua_processor_daily.c

