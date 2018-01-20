## Development goals/Ideas

* Improve input file format
    * Allow reading xyz files with multiple frames containing different particle numbers (experimental data)
    * Read in as many parameters as possible from XYZ files so they do not have to be set in the input parameters file
        * Number of particles, Number of A particles, Total Frames

* Remove dynamic TCC from code
    * It is a very complex system which is not understood or developed
    * Its implementation prevents other things from being developed, e.g variable frame number
    * It is something that can be easily replaced by post processing in Python, this is something that has already been done by James and Francesco because the DTCC is too complex and unmanageable

* Implement some sort of system to turn off the analysis of certain particle types as not all clusters are always needed. This should respect the hierarchy so that if a large cluster is computed the required smaller clusters are automatically selected.