## Development goals/Ideas

Compile TCC as  a library so it can be called from an MC simulation. This will require:
* Allowing input parameters as function arguments not as file read
* Some way to output key info - either hc or s arrays or even just totals depending on exactly what is desired

Allowing custom bond networks. This will require disentangling the bond and analysis functions slightly. Initially it would be fine to read the bond network from a file. Later it would be good to pass the bonds to a function so it can be run as a library.

Parallel processing of multiple frames using openmp. This requires the global variables to be protected with something like threadprivate and some sort of reduction for collection of the totals at the end.